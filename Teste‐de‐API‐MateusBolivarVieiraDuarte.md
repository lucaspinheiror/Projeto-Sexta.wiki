Testes Realizados por Mateus Bolivar Vieira Duarte

1. API-01-Modelagem-Consulta-Criar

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

