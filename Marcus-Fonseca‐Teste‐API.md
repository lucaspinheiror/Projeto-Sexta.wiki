# MODELAGEM TESTE API 1

# EXCLUIR MEMBRO (PARENTE)

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | ID Existente | Parente cadastrado no sistema | Excluído com sucesso |
| P2 | ID Inexistente | Parente não cadastrado no sistema | Erro ao excluir |
| P3 | ID Negativo | ID menor que zero | Erro de validação |
| P4 | ID Nulo | ID não informado | Erro de validação |

---

## CT01 – PARTIÇÃO P1: ID EXISTENTE

### Requisição

```http
DELETE /parente/deletar/1
```

### Retorno Obtido

```json
"parente 1 excluido com sucesso!"
```

### Resultado Esperado

Parente excluído com sucesso.

---

## CT02 – PARTIÇÃO P2: ID INEXISTENTE

### Requisição

```http
DELETE /parente/deletar/999
```

### Retorno Obtido

```json
{
  "detail": "Parente não encontrado"
}
```

### Resultado Esperado

Erro ao excluir parente inexistente.

---

## CT03 – PARTIÇÃO P3: ID NEGATIVO

### Requisição

```http
DELETE /parente/deletar/-1
```

### Retorno Obtido

```json
{
  "detail": [
    {
      "msg": "Input should be greater than 0"
    }
  ]
}
```

### Resultado Esperado

Erro de validação.

---

## CT04 – PARTIÇÃO P4: ID NULO

### Requisição

```http
DELETE /parente/deletar/
```

### Retorno Obtido

```json
{
  "detail": "Not Found"
}
```

### Resultado Esperado

Erro de validação.

---

# DOCUMENTAÇÃO DO ENDPOINT

# DOCUMENTAÇÃO DA API — EXCLUIR MEMBRO

## Endpoint

```http
DELETE /parente/deletar/{id}
```

## Descrição

Responsável pela exclusão de um membro (parente) previamente cadastrado no sistema.

---

## Parâmetro de Rota

| Parâmetro | Tipo | Descrição |
|-----------|--------|------------|
| id | integer | Identificador do parente |

---

## Respostas

### 200 — Exclusão realizada com sucesso

```json
"parente 1 excluido com sucesso!"
```

### 404 — Parente não encontrado

```json
{
  "detail": "Parente não encontrado"
}
```

### 422 — Erro de validação

```json
{
  "detail": [
    {
      "msg": "Input should be greater than 0"
    }
  ]
}
```

---

# IMPLEMENTAÇÃO NO POSTMAN

## Objetivo

Validar o funcionamento do endpoint de exclusão de parentes utilizando o Postman, verificando cenários de sucesso e falha.

---

## Endpoint Testado

```http
DELETE http://localhost:8000/parente/deletar/1
```

---

## Caso de Teste 01 — Exclusão com sucesso

### Tests

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
```

---

## Caso de Teste 02 — Parente inexistente

### Tests

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
```

---

## Caso de Teste 03 — ID inválido

### Tests

```javascript
pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
```

---

# RELATÓRIO DE TESTE

# RELATÓRIO DE EXECUÇÃO DE TESTES — EXCLUSÃO DE MEMBRO

## Endpoint testado

```http
DELETE /parente/deletar/{id}
```

## Ambiente de testes

Ferramenta: Postman

Ambiente: Localhost

Base URL: http://localhost:8000

Data de execução: 01/06/2026

---

## CT01 — Exclusão com sucesso

Resultado esperado: 200 — Exclusão realizada com sucesso

Resultado obtido: 200 — Exclusão realizada com sucesso

Status: Aprovado

```json
"parente 1 excluido com sucesso!"
```

---

## CT02 — Parente inexistente

Resultado esperado: 404 — Parente não encontrado

Resultado obtido: 404 — Parente não encontrado

Status: Aprovado

```json
{
  "detail": "Parente não encontrado"
}
```

---

## CT03 — ID inválido

Resultado esperado: 422 — Erro de validação

Resultado obtido: 422 — Erro de validação

Status: Aprovado

```json
{
  "detail": [
    {
      "msg": "Input should be greater than 0"
    }
  ]
}
```

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
|---------|---------|---------|
| 3 | 3 | 0 |

---

# MODELAGEM TESTE API 2

# REMOVER MEDICAÇÃO

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | ID Existente | Medicamento cadastrado | Removido com sucesso |
| P2 | ID Inexistente | Medicamento não cadastrado | Erro ao remover |
| P3 | ID Negativo | ID menor que zero | Erro de validação |
| P4 | ID Nulo | ID não informado | Erro de validação |

---

## CT01 – PARTIÇÃO P1: REMÉDIO EXISTENTE

### Requisição

```http
DELETE /remedio/deletar/1
```

### Retorno Obtido

```json
"remedio 1 excluido com sucesso!"
```

### Resultado Esperado

Remédio removido com sucesso.

---

## CT02 – PARTIÇÃO P2: REMÉDIO INEXISTENTE

### Requisição

```http
DELETE /remedio/deletar/999
```

### Retorno Obtido

```json
{
  "detail": "Remédio não encontrado"
}
```

### Resultado Esperado

Remédio não encontrado.

---

## CT03 – PARTIÇÃO P3: ID NEGATIVO

### Requisição

```http
DELETE /remedio/deletar/-1
```

### Retorno Obtido

```json
{
  "detail": [
    {
      "msg": "Input should be greater than 0"
    }
  ]
}
```

### Resultado Esperado

Erro de validação.

---

## CT04 – PARTIÇÃO P4: ID NULO

### Requisição

```http
DELETE /remedio/deletar/
```

### Retorno Obtido

```json
{
  "detail": "Not Found"
}
```

### Resultado Esperado

Erro de validação.

---

# DOCUMENTAÇÃO DO ENDPOINT

# DOCUMENTAÇÃO DA API — REMOVER MEDICAÇÃO

## Endpoint

```http
DELETE /remedio/deletar/{id}
```

## Descrição

Responsável pela remoção de medicamentos cadastrados no sistema.

---

## Parâmetro de Rota

| Parâmetro | Tipo | Descrição |
|-----------|--------|------------|
| id | integer | Identificador do medicamento |

---

## Respostas

### 200 — Removido com sucesso

```json
"remedio 1 excluido com sucesso!"
```

### 404 — Medicamento não encontrado

```json
{
  "detail": "Remédio não encontrado"
}
```

### 422 — Erro de validação

```json
{
  "detail": [
    {
      "msg": "Input should be greater than 0"
    }
  ]
}
```

---

# IMPLEMENTAÇÃO NO POSTMAN

## Objetivo

Validar o funcionamento do endpoint de remoção de medicamentos utilizando o Postman, verificando cenários de sucesso e falha.

---

## Endpoint Testado

```http
DELETE http://localhost:8000/remedio/deletar/1
```

---

## Caso de Teste 01 — Remoção com sucesso

### Tests

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
```

---

## Caso de Teste 02 — Remédio inexistente

### Tests

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
```

---

## Caso de Teste 03 — ID inválido

### Tests

```javascript
pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
```

---

# RELATÓRIO DE TESTE

# RELATÓRIO DE EXECUÇÃO DE TESTES — REMOVER MEDICAÇÃO

## Endpoint testado

```http
DELETE /remedio/deletar/{id}
```

## Ambiente de testes

Ferramenta: Postman

Ambiente: Localhost

Base URL: http://localhost:8000

Data de execução: 01/06/2026

---

## CT01 — Remoção com sucesso

Resultado esperado: 200 — Remoção realizada com sucesso

Resultado obtido: 200 — Remoção realizada com sucesso

Status: Aprovado

```json
"remedio 1 excluido com sucesso!"
```

---

## CT02 — Remédio inexistente

Resultado esperado: 404 — Remédio não encontrado

Resultado obtido: 404 — Remédio não encontrado

Status: Aprovado

```json
{
  "detail": "Remédio não encontrado"
}
```

---

## CT03 — ID inválido

Resultado esperado: 422 — Erro de validação

Resultado obtido: 422 — Erro de validação

Status: Aprovado

```json
{
  "detail": [
    {
      "msg": "Input should be greater than 0"
    }
  ]
}
```

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
|---------|---------|---------|
| 3 | 3 | 0 |



<img width="1920" height="1080" alt="teste 2" src="https://github.com/user-attachments/assets/75182ddd-9d20-4361-baf1-2ef58977dd23" />
<img width="1920" height="1080" alt="teste 2 1" src="https://github.com/user-attachments/assets/5c67a75e-8ffa-4be8-b414-148a77bea969" />
<img width="1920" height="1080" alt="teste 1" src="https://github.com/user-attachments/assets/0c22db53-3b86-4559-9201-a1d4e9afd4f0" />
