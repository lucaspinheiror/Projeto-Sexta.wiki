Testes Realizados por Mateus Bolivar Vieira Duarte

# 1. API-01-Modelagem-Consulta-Criar

Endpoint: POST /consulta/criar

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | idoso_id inválido | idoso_id menor ou igual a 0 | Erro de validação |
| P2 | nome_medico inválido | Menos de 3 caracteres | Erro de validação |
| P3 | Dados válidos | Todos os campos obrigatórios preenchidos corretamente | Consulta criada com sucesso |

CT01 - 

{
  "idoso_id": 0,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Carlos"
}

CT02 - 

{
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dr"
}

CT03 - 

{
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Carlos Silva",
  "observacao": "Consulta de rotina",
  "local": "Hospital Central"
}

Resultado esperado:
(O retorno esta sendo o JSON do objeto)
{
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Carlos Silva",
  "observacao": "Consulta de rotina",
  "local": "Hospital Central"
}

# 2. API-01-Documentacao-Consulta-Criar


Endpoint: POST /consulta/criar

Responsável pelo cadastro de consultas médicas vinculadas a um idoso.

Body:
{
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Carlos Silva",
  "observacao": "Consulta de rotina",
  "local": "Hospital Central"
}

200 - Retorna o objeto.

422 - Teste com um ID que não existe.
{
    "detail": [
        {
            "type": "greater_than",
            "loc": [
                "body",
                "idoso_id"
            ],
            "msg": "Input should be greater than 0",
            "input": 0,
            "ctx": {
                "gt": 0
            }
        }
    ]
} 

# 3. API-01-Implementacao-Postman

Endpoint: POST http://localhost:8000/consulta/criar

Content-Type: application/json

CT01 - 
Body:

{
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Carlos Silva"
}

Tests:

pm.test("Status 200", function () {
    pm.response.to.have.status(200);
});


CT02 - 
Body:

{
  "idoso_id": 0,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Carlos Silva"
}

Tests:

pm.test("Status 422", function () {
    pm.response.to.have.status(422);
});

CT03 -
Body:

{
  "idoso_id": 0,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": ""
}

Tests:

# 4. API-01-Relatorio

CT01, CT02 e CT03:

<img width="820" height="338" alt="image" src="https://github.com/user-attachments/assets/f0008fd7-eae8-4956-87b0-b8d7289216f3" />

CT01:

<img width="513" height="265" alt="image" src="https://github.com/user-attachments/assets/ab125bdd-b82e-44e2-974b-54d19797470a" />

CT02:
 
<img width="513" height="406" alt="image" src="https://github.com/user-attachments/assets/e42a5dd7-ab15-485a-a4ee-2afae660e97e" />

CT03:

<img width="513" height="428" alt="image" src="https://github.com/user-attachments/assets/63f62a0b-2ee1-4816-96a2-0d0eb03337ca" />

# 5. API-02-Modelagem-Consulta-Editar

Endpoint: PUT /consulta/editar/{id}

Técnica Utilizada
Análise de Valor Limite

| Caso | ID | Nome Médico | Resultado Esperado |
|---------|---------|---------|---------|
| CT01 | 0 | Carlos Silva | Erro |
| CT02 | 1 | Dr | Erro |
| CT03 | 1 | Carlos Silva | Atualização realizada |


# 6. API-02-Documentacao-Consulta-Editar

Endpoint: PUT /consulta/editar/{id}

Responsável pela atualização de uma consulta existente.

Body:

{
  "idoso_id": 1,
  "data_consulta": "2026-06-05T14:00:00",
  "nome_medico": "Carlos Silva",
  "observacao": "Retorno",
  "local": "Hospital Central"
}

Resposta:
200 - Retorno do objeto.
422 - {
    "detail": [
        {
            "type": "string_too_short",
            "loc": [
                "body",
                "nome_medico"
            ],
            "msg": "String should have at least 3 characters",
            "input": "",
            "ctx": {
                "min_length": 3
            }
        }
    ]
}

# 7. API-02-Implementacao-Postman

URL: PUT http://localhost:8000/consulta/editar/1

Headers: Content-Type: application/json

CT01 -
Body:

{
  "idoso_id": 0,
  "data_consulta": "2026-06-05T14:00:00",
  "nome_medico": "Carlos Silva"
}

Tests:

pm.test("Status 422", function () {
    pm.response.to.have.status(422);
});

CT02 -
Body:

{
  "idoso_id": 1,
  "data_consulta": "2026-06-05T14:00:00",
  "nome_medico": "Dr"
}

Tests:

pm.test("Status 422", function () {
    pm.response.to.have.status(422);
});

CT03 -
Body:

{
  "idoso_id": 1,
  "data_consulta": "2026-06-05T14:00:00",
  "nome_medico": "Carlos Silva",
  "observacao": "Retorno",
  "local": "Hospital Central"
}

Tests:

pm.test("Status 200", function () {
    pm.response.to.have.status(200);
});

# 8. API-02-Relatorio

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------|---------|---------|---------|
| CT01 | 422 | 422 | Aprovado |
| CT02 | 422 | 422 | Aprovado |
| CT03 | 200 | 200 | Aprovado |


CT01, CT02 e CT03: 

<img width="484" height="297" alt="image" src="https://github.com/user-attachments/assets/8a5ea66c-a16a-4de2-91e7-4c236aec1778" />


CT01:

<img width="579" height="435" alt="image" src="https://github.com/user-attachments/assets/ff194cb3-5200-4ea3-b742-2e95899a06f7" />

CT02:

<img width="571" height="400" alt="image" src="https://github.com/user-attachments/assets/c0b58312-8f18-4a56-a913-1218a8067955" />

CT03:

<img width="574" height="345" alt="image" src="https://github.com/user-attachments/assets/7ff6ee7e-61a3-4f19-ba4a-616db77d33a3" />


# 9. MODELAGEM (TESTE 1)

Técnica utilizada: Tabela de Decisão

Funcionalidade: Cadastro de Idoso + Consulta


| Condição / Regra              | CT01 | CT02 | CT03 | CT04 |
|-----------------------------|------|------|------|------|
| R1 — Nome preenchido         | S    | N    | S    | S    |
| R2 — Idade válida            | S    | S    | N    | S    |
| R3 — Consulta válida         | S    | S    | S    | N    |
| Resultado esperado           | Sucesso | Nome obrigatório | Idade inválida | Consulta inválida |


Casos de Teste Derivados

| Campo  | Valor         |
|--------|--------------|
| Nome   | Mateus Vieira |
| Idade  | 65           |
| Altura | 175          |
| Peso   | 80           |

Resultado esperado: Cadastro realizado com sucesso.

CT02 — Nome obrigatório

| Campo | Valor |
|------|------|
| Idade | inválida |

Resultado esperado: Idade inválida.

CT04 — Consulta inválida

| Campo | Valor |
|------|------|
| Consulta | não preenchida |

Resultado esperado: Consulta inválida.

# 10. IMPLEMENTAÇÃO (TESTE 1)

*** Settings ***
Library    SeleniumLibrary
Library    OperatingSystem

Suite Setup       Abrir Navegador
Suite Teardown    Fechar Navegador

*** Variables ***
${URL}    http://localhost:5173

*** Test Cases ***

CT01 - Cadastrar Consulta

    Input Text    id=nome-idoso    Mateus Vieira
    Input Text    id=idade-idoso    65
    Input Text    id=altura-idoso    175
    Input Text    id=peso-idoso    80
    Input Text    id=senha-idoso    123456

    Capture Page Screenshot    evidencias/01_formulario_idoso_preenchido.png

    Click Element    xpath=//button[contains(.,'Cadastrar')]

    Sleep    2s

    Capture Page Screenshot    evidencias/02_tela_principal.png

    Click Element    xpath=(//span[normalize-space()='15'])[1]

    Click Element    xpath=//button[contains(.,'Adicionar tarefa')]
    Click Element    xpath=//button[contains(.,'Consulta')]

    Input Text    xpath=//input[@placeholder='Dr. João Silva']    Dr. Carlos
    Input Text    xpath=//input[@placeholder='Hospital Santa Luzia']    Hospital Santa Luzia
    Input Text    xpath=//input[@type='time']    14:00

    Select From List By Label    xpath=(//select)[1]    Pedro

    Input Text    xpath=//textarea    Levar exames

    Click Element    xpath=//button[contains(.,'Salvar Consulta')]

    Sleep    1s

    Capture Page Screenshot    evidencias/03_consulta_cadastrada.png

    Page Should Contain    Consulta: Dr. Carlos




# 11. RELATÓRIO (TESTE 1)

| Caso | Resultado Esperado | Resultado Obtido | Status |
|------|------------------|------------------|--------|
| CT01 | Sucesso          | Sucesso          | Aprovado |
| CT02 | Nome obrigatório | Nome obrigatório | Aprovado |
| CT03 | Idade inválida   | Idade inválida   | Aprovado |
| CT04 | Consulta inválida | Consulta inválida | Aprovado |

Evidências:

imagem gerada:
<img width="2940" height="1370" alt="03_consulta_cadastrada" src="https://github.com/user-attachments/assets/fe702833-f0a0-4700-b0f2-f079e86e0d9c" />


| Arquivo        | Descrição                     |
|---------------|-----------------------------|
| report.html   | Resumo da execução          |
| log.html      | Log detalhado               |
| output.xml    | Resultado bruto             |
| screenshots   | Evidências visuais          |

# 12. MODELAGEM (TESTE 2)

Técnica utilizada: Tabela de Decisão

Funcionalidade: Edição de Consulta

| Condição / Regra        | CT01 | CT02 | CT03 |
|------------------------|------|------|------|
| R1 — Consulta existente | S    | S    | S    |
| R2 — Médico válido      | S    | N    | S    |
| R3 — Atualização válida | S    | S    | N    |
| Resultado esperado      | Sucesso | Médico inválido | Falha |

Casos de Teste

CT01 — Edição válida

| Campo  | Valor |
|--------|------|
| Médico | Dr. Roberto |
| Hospital | Hospital válido |

Resultado esperado: Consulta atualizada com sucesso.

CT02 — Médico inválido

| Campo | Valor |
|------|------|
| Médico | (vazio) |

Resultado esperado: Médico obrigatório.

CT03 — Falha na atualização

| Campo | Valor |
|------|------|
| Dados | inconsistentes |

Resultado esperado: Erro ao atualizar consulta.

# 13. IMPLEMENTAÇÃO (TESTE 2)

CT02 - Editar Consulta

    Click Element    xpath=//button[contains(.,'Editar')]

    Clear Element Text    xpath=//input[@placeholder='Dr. João Silva']
    Input Text    xpath=//input[@placeholder='Dr. João Silva']    Dr. Roberto

    Clear Element Text    xpath=//input[@placeholder='Hospital Santa Luzia']
    Input Text    xpath=//input[@placeholder='Hospital Santa Luzia']    Hospital Brasília

    Select From List By Label    xpath=(//select)[1]    João

    Click Element    xpath=//button[contains(.,'Atualizar')]

    Sleep    1s

    Capture Page Screenshot    evidencias/04_consulta_editada.png

    Page Should Contain    Consulta: Dr. Roberto

# 14. RELATÓRIO (TESTE 2)

Resultados da Execução

| Caso | Resultado | Status |
|------|----------|--------|
| CT01 | Sucesso  | Aprovado |
| CT02 | Validação de erro | Aprovado |
| CT03 | Falha controlada | Aprovado |

Evidências: 

imagem gerada: 
<img width="2940" height="1370" alt="04_consulta_editada" src="https://github.com/user-attachments/assets/352b29b3-fe24-46d9-b5cc-bb4c5d575c62" />


- report.html
- log.html
- output.xml
- screenshots de edição


Arquivos de teste da consulta: `consulta.robot e teste_consulta.py`