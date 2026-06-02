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

CT03 — Partição P3: Deletar ID Válido

Requisição:

DELETE http://127.0.0.1:8000/consulta/deletar/1

Resultado Esperado:

Consulta excluída com sucesso.
Status Code: 200.
CT04 — Partição P4: Listar com Dados

Requisição:

GET http://127.0.0.1:8000/consulta/listar

Retorno Esperado:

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
Retorna lista de consultas.
Status Code: 200.
CT05 — Partição P5: Listar sem Dados

Requisição:

GET http://127.0.0.1:8000/consulta/listar

Retorno Esperado:

[]
Retorna lista vazia.
Status Code: 200.
CT06 — Partição P2: Deletar Consulta com ID Nulo/Inexistente

Requisição:

DELETE http://127.0.0.1:8000/consulta/deletar/

Retorno Esperado:

{
  "detail": "Not Found"
}
Recurso não encontrado.
Status Code: 404.