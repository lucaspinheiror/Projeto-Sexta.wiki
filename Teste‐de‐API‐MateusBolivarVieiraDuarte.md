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