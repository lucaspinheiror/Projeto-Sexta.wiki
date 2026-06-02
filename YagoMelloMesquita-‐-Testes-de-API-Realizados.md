# Respostas das Questões

# 1. Modelagem do Primeiro Teste de API

**Endpoint testado:** `/consulta/deletar/{id}`

**Técnica aplicada:** Partição de Equivalência

| Partição | Descrição | Resultado Esperado |
|-----------|-----------|-------------------|
| P1 | Deletar ID inexistente | Erro ao excluir |
| P2 | Deletar ID nulo/inválido | Not Found (404) |
| P3 | Deletar ID existente | Consulta excluída com sucesso (200) |

### Casos de Teste

**CT01 – P1**

```http
DELETE /consulta/deletar/999
```

**Resultado Esperado:**

Erro ao excluir consulta.

---

**CT02 – P2**

```http
DELETE /consulta/deletar/
```

**Resultado Esperado:**

```json
{
  "detail": "Not Found"
}
```

Status Code: 404

---

**CT03 – P3**

```http
DELETE /consulta/deletar/1
```

**Resultado Esperado:**

```text
consulta excluida com sucesso
```

Status Code: 200

---

# 2. Documentação do Endpoint Testado

### Endpoint

```http
DELETE /consulta/deletar/{id}
```

### Descrição

Exclui uma consulta cadastrada a partir de seu identificador.

### Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|--------|------|------------|-----------|
| id | Integer | Sim | Identificador da consulta |

### Respostas

| Código | Descrição |
|----------|-----------|
| 200 | Consulta excluída com sucesso |
| 404 | Endpoint não encontrado |
| 422 | Erro de validação |

---

# 3. Implementação do Teste no Postman

### Script para sucesso

```javascript
pm.test("Status code é 200", function () {
    pm.response.to.have.status(200);
});
```

### Script para erro 404

```javascript
pm.test("Status code é 404", function () {
    pm.response.to.have.status(404);
});
```

### Cenários executados

- Exclusão de consulta existente.
- Exclusão de consulta inexistente.
- Chamada para rota inválida.

---

# 4. Relatório do Primeiro Teste

| Caso de Teste | Resultado |
|--------------|------------|
| CT01 | Falha controlada |
| CT02 | Sucesso |
| CT03 | Sucesso |

### Evidência CT02

```json
{
  "detail": "Not Found"
}
```

### Evidência CT03

```text
consulta excluida com sucesso
```

---

# 5. Modelagem do Segundo Teste de API

**Endpoint testado:** `/consulta/listar`

**Técnica aplicada:** Partição de Equivalência

| Partição | Descrição | Resultado Esperado |
|-----------|-----------|-------------------|
| P4 | Banco contendo consultas | Lista de consultas |
| P5 | Banco sem consultas | Lista vazia |

### Casos de Teste

**CT04 – P4**

```http
GET /consulta/listar
```

**Resultado Esperado:**

```json
[
  {
    "id": 1,
    "idoso_id": 1,
    "data_consulta": "2026-06-01T10:00:00",
    "nome_medico": "Carlos Silva",
    "observacao": "Consulta de rotina",
    "local": "Hospital Central"
  }
]
```

Status Code: 200

---

**CT05 – P5**

```http
GET /consulta/listar
```

**Resultado Esperado:**

```json
[]
```

Status Code: 200

---

# 6. Documentação do Endpoint Testado

### Endpoint

```http
GET /consulta/listar
```

### Descrição

Retorna todas as consultas cadastradas.

### Respostas

| Código | Descrição |
|----------|-----------|
| 200 | Lista de consultas retornada com sucesso |

### Exemplo de Retorno

```json
[
  {
    "id": 1,
    "idoso_id": 1,
    "data_consulta": "2026-06-01T10:00:00",
    "nome_medico": "Carlos Silva",
    "observacao": "Consulta de rotina",
    "local": "Hospital Central"
  }
]
```

---

# 7. Modelagem do Teste de Interface

**Funcionalidade:** Tela de listagem de consultas

**Técnica aplicada:** Partição de Equivalência

| Partição | Cenário | Resultado Esperado |
|-----------|----------|-------------------|
| UI1 | Existem consultas cadastradas | Exibir tabela preenchida |
| UI2 | Não existem consultas cadastradas | Exibir lista vazia ou mensagem apropriada |

### Casos de Teste

**CT06 – UI1**

Pré-condição: existe ao menos uma consulta cadastrada.

**Resultado Esperado:**

- Consulta exibida na interface.

---

**CT07 – UI2**

Pré-condição: não existem consultas cadastradas.

**Resultado Esperado:**

- Lista vazia exibida na interface.

---

# 8. Relatório do Segundo Teste

| Caso de Teste | Resultado |
|--------------|------------|
| CT04 | Sucesso |
| CT05 | Sucesso |
| CT06 | Sucesso |
| CT07 | Sucesso |

### Evidência CT04

```json
[
  {
    "id": 1,
    "idoso_id": 1,
    "data_consulta": "2026-06-01T10:00:00",
    "nome_medico": "Carlos Silva",
    "observacao": "Consulta de rotina",
    "local": "Hospital Central"
  }
]
```

### Evidência CT05

```json
[]
```

# 9. Modelagem do Primeiro Teste de Interface de Usuário

## Funcionalidade Testada

Cadastro sem preenchimento de dados e exclusão de tarefa.

## Técnica de Teste Aplicada

Partição de Equivalência.

## Casos de Teste

### CT01 - Cadastrar sem preencher campos

Resultado esperado: sistema permite acesso à agenda.

### CT02 - Excluir tarefa existente

Resultado esperado: tarefa removida após confirmação.

---

# 10. Implementação do Primeiro Teste de Interface de Usuário

## Ferramentas Utilizadas

- Robot Framework
- SeleniumLibrary

## Script Implementado

### Fluxo Executado

*** Settings ***
Library    SeleniumLibrary

*** Test Cases ***
Cadastrar Vazio E Excluir Tarefa

    Open Browser    http://localhost:5173    chrome
    Maximize Browser Window

    # Clica em Cadastrar sem preencher nada
    Click Button    xpath=//button[contains(.,'Cadastrar')]

    # Aguarda a tela da agenda carregar
    Wait Until Page Contains    Agenda do Idoso    10s

    # Clica no dia 5
    Click Element    xpath=//div[normalize-space()='5']

    # Aguarda o painel lateral abrir
    Wait Until Element Is Visible    xpath=//button[contains(.,'Excluir')]    10s

    # Clica em Excluir
    Click Button    xpath=//button[contains(.,'Excluir')]

    # Confirma o alerta nativo do navegador
    Handle Alert    ACCEPT
---

# 11. Relatório do Primeiro Teste de Interface de Usuário

## Resultado dos Testes

| Caso | Resultado |
|--------|----------|
| CT01 | Sucesso |
| CT02 | Sucesso |

## Evidências

### Evidência 01

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/aac29264-6cb0-4afc-a901-b2d49b8020b5" />

### Evidência 02

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/be12c713-fbac-4f9d-b68e-d6bfab2d84ea" />

---

# 12. Modelagem do Segundo Teste de Interface de Usuário

## Funcionalidade Testada

Exclusão de tarefa utilizando Selenium WebDriver.

## Técnica de Teste Aplicada

Partição de Equivalência.

## Casos de Teste

### CT03 - Acessar agenda sem preencher formulário

Resultado esperado: agenda exibida.

### CT04 - Excluir tarefa existente

Resultado esperado: exclusão realizada após confirmação do alerta.

---

# 13. Implementação do Segundo Teste de Interface de Usuário

## Ferramentas Utilizadas

- Python
- Selenium WebDriver

## Script Implementado

*** Settings ***
Library    SeleniumLibrary

*** Test Cases ***

    # Clica em Excluir

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/aac29264-6cb0-4afc-a901-b2d49b8020b5" />

    # Confirma o alerta nativo do navegador

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/be12c713-fbac-4f9d-b68e-d6bfab2d84ea" />

# 14. Relatório do Segundo Teste de Interface de Usuário

## Resultado dos Testes

| Caso | Resultado |
|--------|----------|
| CT03 | Sucesso |
| CT04 | Sucesso |

## Evidências

### Evidência 01

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/aac29264-6cb0-4afc-a901-b2d49b8020b5" />

### Evidência 02

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/be12c713-fbac-4f9d-b68e-d6bfab2d84ea" />
