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
