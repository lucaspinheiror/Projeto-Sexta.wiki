# 1. MODELAGEM DE TESTE API 1

| índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | Altura inválida | Altura menor ou igual a 0 | Altura inválida |
| **P2** | Altura acima do limite | Altura maior que 3 metros | Altura inválida |
| **P3** | Altura nula | Altura não informada (null) | Registrado com sucesso |
| **P4** | Altura válida | Altura maior que 0 e menor ou igual a 3 metros | Registrado com sucesso |

### CT01 - PARTIÇÃO P1: ALTURA INVÁLIDA
```json
{ "nome": "Antônio Medeiros", "altura": 0, "idade": 74, "peso": 78.0, "senha": "12345678" }

{ "detail": [ { "type": "greater_than", "loc": [ "body", "altura" ], "msg": "Input should be greater than 0", "input": 0, "ctx": { "gt": 0.0 } } ] }

{ "nome": "Antônio Medeiros", "altura": 3.2, "idade": 74, "peso": 78.0, "senha": "12345678" }