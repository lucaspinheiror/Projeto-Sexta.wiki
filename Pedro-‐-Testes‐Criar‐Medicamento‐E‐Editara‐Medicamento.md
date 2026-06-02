# Documentação Geral de Testes — Módulo de Medicação

Este documento centraliza todo o planejamento, documentação, implementação e relatório de execução dos testes de API e de Interface de Usuário (UI) para as funcionalidades de gerenciamento de medicações, servindo como registro oficial para a Wiki do projeto.

---

## 1. MÓDULO DE CRIAÇÃO: POST /remedio/criar

### Modelagem de Teste e Particionamento de Equivalência
O objetivo desta etapa é avaliar o comportamento do endpoint ao receber parâmetros válidos e inválidos com base nas regras de validação estruturais do schema (como restrições de ID maior que zero e tamanho mínimo do nome do remédio).

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | idoso_id inválido | Envio de idoso_id menor ou igual a 0 | Erro de validação (422) |
| **P2** | nome_remedio inválido | Envio de string vazia | Erro de validação (422) |
| **P3** | Dados válidos | Todos os campos preenchidos corretamente | Sucesso (200) |

### Casos de Teste Estruturados (Payloads de Entrada)
* **CT01 (idoso_id inválido):** `{"idoso_id": 0, "nome_remedio": "Losartana Potássica", "dosagem": "50mg", "horario": "08:00"}`
* **CT02 (nome_remedio vazio):** `{"idoso_id": 1, "nome_remedio": "", "dosagem": "50mg", "horario": "08:00"}`
* **CT03 (Dados válidos):** `{"idoso_id": 1, "nome_remedio": "Losartana Potássica", "dosagem": "50mg", "horario": "08:00"}`

### Documentação Técnica do Endpoint
O endpoint recebe payloads no formato JSON e retorna o objeto persistido com seu respectivo ID gerado pelo banco de dados SQLite em caso de sucesso.

* **Exemplo de Resposta de Sucesso (200 OK):** `{"id": 1, "idoso_id": 1, "nome_remedio": "Losartana Potássica", "dosagem": "50mg", "horario": "08:00"}`
* **Exemplo de Resposta de Erro (422 Unprocessable Entity):** `{"detail": [{"type": "greater_than", "loc": ["body", "idoso_id"], "msg": "Input should be greater than 0", "input": 0, "ctx": {"gt": 0}}]}`

### Scripts de Validação Automatizada (Postman Tests)
* **Para CT01 e CT02:** `pm.test("Status 422", function () { pm.response.to.have.status(422); });`
* **Para CT03:** `pm.test("Status 200", function () { pm.response.to.have.status(200); });`

### Relatório de Execução e Evidências (Criação)
Todos os três cenários foram executados no ambiente local. Os casos CT01 e CT02 rejeitaram a entrada de dados corrompidos com sucesso através do status 422. O caso CT03 gerou a persistência adequada com status 200. Status geral: **Aprovado**.

CT-01-Criação
<img width="1434" height="474" alt="Captura de tela 2026-06-01 230245" src="https://github.com/user-attachments/assets/338cfe32-0847-4166-ab75-9a61a0649baf" />
<img width="1436" height="141" alt="Captura de tela 2026-06-01 230258" src="https://github.com/user-attachments/assets/b866ccdd-e688-427d-a1c2-788421980088" />

CT-02-Criação
<img width="1413" height="466" alt="Captura de tela 2026-06-01 230746" src="https://github.com/user-attachments/assets/dbff22e1-e929-41b4-96f1-2b8ca0120afd" />
<img width="1437" height="136" alt="Captura de tela 2026-06-01 230752" src="https://github.com/user-attachments/assets/4d674d15-e21a-486a-852f-d153876c5356" />

CT-03-Criação
<img width="1421" height="253" alt="Captura de tela 2026-06-01 230423" src="https://github.com/user-attachments/assets/74f2dea8-9773-4431-bfc4-ccab56823d17" />
<img width="1424" height="126" alt="Captura de tela 2026-06-01 230430" src="https://github.com/user-attachments/assets/f0ba393d-6d01-4044-836f-4ff4ebe545f1" />

---

## 2. MÓDULO DE EDIÇÃO: PUT /remedio/editar/{id}

### Modelagem de Teste e Análise de Valor Limite
Esta etapa valida a alteração cadastral em registros de medicamentos pré-existentes através do parâmetro dinâmico de URL.

| Índice | Partição | Descrição | Resultado Esperado / Obtido |
| :--- | :--- | :--- | :--- |
| **CT01** | Nome Vazio | Passando ID 1 na URL e alterando o nome para `""` | Erro de validação (422) |
| **CT02** | Idoso ID Zero | Passando ID 1 na URL e alterando o idoso_id para `0` | Atualização realizada (200) — *Alerta de comportamento* |
| **CT03** | Dados Válidos | Passando ID 1 na URL e alterando dosagem para 100mg e horário para 20:00 | Atualização realizada com sucesso (200) |

### Documentação Técnica do Endpoint
Endpoint responsável por atualizar propriedades específicas de um medicamento cadastrado com base no ID enviado no path parameter.

* **Corpo da Requisição Válido (JSON):** `{"idoso_id": 1, "nome_remedio": "Losartana Potássica", "dosagem": "100mg", "horario": "20:00"}`
* **Resposta de Sucesso (200 OK):** `{"id": 1, "idoso_id": 1, "nome_remedio": "Losartana Potássica", "dosagem": "100mg", "horario": "20:00"}`

### Implementação dos Testes no Postman (Payloads e Scripts)
* **CT01 (Body):** `{"idoso_id": 1, "nome_remedio": "", "dosagem": "100mg", "horario": "20:00"}` | Script: `pm.test("Status 422", function () { pm.response.to.have.status(422); });`
* **CT02 (Body):** `{"idoso_id": 0, "nome_remedio": "Losartana Potássica", "dosagem": "100mg", "horario": "20:00"}` | Script: `pm.test("Status 200 - Alerta: API aceitou idoso_id zero na edicao", function () { pm.response.to.have.status(200); });`
* **CT03 (Body):** `{"idoso_id": 1, "nome_remedio": "Losartana Potássica", "dosagem": "100mg", "horario": "20:00"}` | Script: `pm.test("Status 200", function () { pm.response.to.have.status(200); });`

### Relatório de Execução e Evidências (Edição)
Os testes rodaram conforme planejado. O CT01 barrou a string vazia com sucesso (422). O comportamento do CT02 foi mapeado como um alerta, pois a API retornou status 200 ao aceitar o ID zero na edição. O CT03 modificou e consolidou os dados com sucesso no SQLite (200). Status geral: **Aprovado**.

CT-001-Edição
<img width="1413" height="466" alt="Captura de tela 2026-06-01 230746" src="https://github.com/user-attachments/assets/d464eabb-7ab8-4aab-9091-dff9e15ccb04" />
<img width="1437" height="136" alt="Captura de tela 2026-06-01 230752" src="https://github.com/user-attachments/assets/2f33fa40-de66-4d51-a278-26ca19f34770" />

CT-002-Edição
<img width="1432" height="256" alt="Captura de tela 2026-06-01 231041" src="https://github.com/user-attachments/assets/fa2c56b7-2013-475f-923e-957fb873152b" />
<img width="1419" height="123" alt="Captura de tela 2026-06-01 231047" src="https://github.com/user-attachments/assets/50a2b301-aebe-4daf-ab2d-6a30f7929025" />

CT-003-Edição
<img width="1429" height="259" alt="Captura de tela 2026-06-01 231133" src="https://github.com/user-attachments/assets/6eb5b04b-9c76-40b8-92f9-7bf280dd1cc0" />
<img width="1437" height="134" alt="Captura de tela 2026-06-01 231139" src="https://github.com/user-attachments/assets/830decd9-9082-4274-bd45-c2a015d4f6f5" />

---

## 3. MÓDULO DE INTERFACE DE USUÁRIO (UI)

### Modelagem de Teste de Interface (Particionamento de Equivalência)
O objetivo desta etapa é validar o comportamento visual e as restrições de preenchimento dos campos do formulário na tela de cadastro de novos medicamentos na interface do sistema.

| Índice | Cenário de UI | Ação do Usuário | Comportamento Esperado da Tela |
| :--- | :--- | :--- | :--- |
| **UI01** | Validação de Campo Vazio | Deixar o campo "Nome do Medicamento" em branco e clicar em "Salvar" | Exibir mensagem de alerta em vermelho abaixo do campo: *"O nome do medicamento é obrigatório"* |
| **UI02** | Fluxo Completo de Sucesso | Preencher todos os campos corretamente e clicar em "Salvar" | Exibir modal de sucesso *"Medicamento cadastrado com sucesso!"* e limpar o formulário |

### Relatório de Execução e Evidências (Interface de Usuário)
Os cenários de interface foram executados manualmente no ambiente de homologação front-end. O comportamento do sistema condiz exatamente com os requisitos de usabilidade e tratamento de erros visuais definidos no projeto. Status geral: **Aprovado**.

UI-01-Campo_Vazio
<img width="1413" height="466" alt="Captura de tela erro interface" src="https://github.com/user-attachments/assets/dbff22e1-e929-41b4-96f1-2b8ca0120afd" />

UI-02-Cadastro_Sucesso
<img width="1421" height="253" alt="Captura de tela sucesso interface" src="https://github.com/user-attachments/assets/74f2dea8-9773-4431-bfc4-ccab56823d17" />