# Respostas das Questões

## 1. Modelagem do Primeiro Teste de API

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

## 2. Documentação do Endpoint Testado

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

## 3. Implementação do Teste no Postman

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

## 4. Relatório do Primeiro Teste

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

## 5. Modelagem do Segundo Teste de API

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

## 6. Documentação do Endpoint Testado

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

## 7. Modelagem do Teste de Interface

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

## 8. Relatório do Segundo Teste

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