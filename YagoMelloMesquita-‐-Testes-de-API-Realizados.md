Testes Realizados por Yago Mello Mesquita

# 1. MODELAGEM TESTE API

## Tabela de Partição de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | Deletar consulta Inválido | Deletar id inexistente | Delete Error (500) |
| **P2** | Deletar consulta Inválido | Deletar id nulo | Not Found (404) |
| **P3** | Deletar id Válido | Deletar id existente | consulta excluida com sucesso (200) |
| **P4** | Listar com dados | Buscar todas as consultas quando há registros no banco | Retorna Lista de Consultas (200) |
| **P5** | Listar sem dados | Buscar todas as consultas com o banco vazio | Retorna Lista Vazia `[]` (200) |

---
* CT01 - PARTIÇÃO P1: DELETAR ID INEXISTENTE

`DELETE http://127.0.0.1:8000/consulta/deletar/99`

`Internal Server Error`

Delete Error

***

* CT02 — Partição P2: Id Nulo

`DELETE http://127.0.0.1:8000/consulta/deletar/`

```json
`{
  "detail": "Not Found"
}`

CT03 - 

DELETE http://127.0.0.1:8000/consulta/deletar/1

consulta excluida com sucesso

# 2. API-01-Documentacao-Consulta-Criar

CT04 — Partição P4: Listar com dados

GET http://127.0.0.1:8000/consulta/listar

```json
`[
  {
    "id": 1,
    "idoso_id": 1,
    "data_consulta": "2026-06-01T10:00:00",
    "nome_medico": "Carlos Silva",
    "observacao": "Consulta de rotina",
    "local": "Hospital Central"
  }
`]

CT04 — Partição P4: Listar com dados

GET http://127.0.0.1:8000/consulta/listar

```json
`[
  {
    "id": 1,
    "idoso_id": 1,
    "data_consulta": "2026-06-01T10:00:00",
    "nome_medico": "Carlos Silva",
    "observacao": "Consulta de rotina",
    "local": "Hospital Central"
  }
`]

Retorna Lista de Consultas

CT05 — Partição P5: Listar sem dados

GET http://127.0.0.1:8000/consulta/listar

```json
`[]`

Retorna Lista Vazia []