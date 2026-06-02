<html>
<body>
<!--StartFragment--><h1 data-section-id="1dw3ruq" data-start="306" data-end="332">1. MODELAGEM TESTE API 1</h1>
<h2 data-section-id="190x0c0" data-start="334" data-end="358">Exclusão de Medicação</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | ID válido | Remédio existente | Remédio excluído com sucesso
P2 | ID inexistente | Remédio não cadastrado | Erro ao excluir
P3 | ID negativo | ID menor que zero | Erro de validação
P4 | ID nulo | ID não informado | Erro de rota

</div></div><!--EndFragment-->
</body>
</html>1. MODELAGEM TESTE API 1
Exclusão de Medicação
Índice	Partição	Descrição	Resultado Esperado
P1	ID válido	Remédio existente	Remédio excluído com sucesso
P2	ID inexistente	Remédio não cadastrado	Erro ao excluir
P3	ID negativo	ID menor que zero	Erro de validação
P4	ID nulo	ID não informado	Erro de rota
CT01 — PARTIÇÃO P1: ID VÁLIDO
Requisição
DELETE /remedio/deletar/1
Retorno Obtido
"remedio 1 excluido com sucesso!"
Resultado Esperado

Remédio excluído com sucesso.

CT02 — PARTIÇÃO P2: ID INEXISTENTE
Requisição
DELETE /remedio/deletar/999
Retorno Obtido
{
  "detail": "Remédio não encontrado"
}
Resultado Esperado

Erro ao excluir.

CT03 — PARTIÇÃO P3: ID NEGATIVO
Requisição
DELETE /remedio/deletar/-1
Retorno Obtido
{
  "detail": "ID inválido"
}
Resultado Esperado

Erro de validação.

CT04 — PARTIÇÃO P4: ID NULO
Requisição
DELETE /remedio/deletar/
Retorno Obtido
{
  "detail": "Not Found"
}
Resultado Esperado

Erro de rota.

2. DOCUMENTAÇÃO DO ENDPOINT
Documentação da API — Remover Medicação
Endpoint
DELETE /remedio/deletar/{id}
Descrição

Responsável pela exclusão de um medicamento cadastrado no sistema.

Parâmetros de Rota
Parâmetro	Tipo	Descrição
id	integer	Identificador do medicamento
Respostas
200 — Exclusão realizada com sucesso
"remedio 1 excluido com sucesso!"
404 — Medicamento não encontrado
{
  "detail": "Remédio não encontrado"
}
422 — Erro de validação
{
  "detail": [
    {
      "loc": [
        "path",
        "id"
      ],
      "msg": "Input should be a valid integer",
      "type": "int_parsing"
    }
  ]
}
3. IMPLEMENTAÇÃO NO POSTMAN
Objetivo

Validar o funcionamento do endpoint de exclusão de medicamentos utilizando o Postman.

Endpoint Testado
DELETE http://127.0.0.1:8000/remedio/deletar/1
Caso de Teste 01 — Exclusão com sucesso
Tests
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
Caso de Teste 02 — Medicamento inexistente
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
Caso de Teste 03 — ID inválido
pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
4. RELATÓRIO DE TESTE
RELATÓRIO DE EXECUÇÃO DE TESTES — API DE REMOÇÃO DE MEDICAMENTO
Endpoint testado
DELETE /remedio/deletar/{id}
Ambiente de testes
Ferramenta: Postman
Ambiente: Localhost
Base URL: http://127.0.0.1:8000/
Data de execução: 02/06/2026
CT01 — Exclusão com ID válido

Resultado esperado:

200 OK

Resultado obtido:

200 OK

Status:

✅ Aprovado

Evidência:

"remedio 1 excluido com sucesso!"
CT02 — Exclusão de ID inexistente

Resultado esperado:

404 Not Found

Resultado obtido:

404 Not Found

Status:

✅ Aprovado

CT03 — Exclusão com ID inválido

Resultado esperado:

422 Validation Error

Resultado obtido:

422 Validation Error

Status:

✅ Aprovado

Resumo dos Resultados
Total de Testes	Aprovados	Reprovados
3	3	0
5. MODELAGEM TESTE API 2
Exclusão de Membro (Parente)
Índice	Partição	Descrição	Resultado Esperado
P1	ID válido	Parente existente	Parente excluído com sucesso
P2	ID inexistente	Parente não cadastrado	Erro ao excluir
P3	ID negativo	ID inválido	Erro de validação
P4	ID nulo	ID não informado	Erro de rota
CT01 — PARTIÇÃO P1: ID VÁLIDO
Requisição
DELETE /parente/deletar/1
Retorno Obtido
"parente 1 excluido com sucesso!"
Resultado Esperado

Parente excluído com sucesso.

CT02 — PARTIÇÃO P2: ID INEXISTENTE
Requisição
DELETE /parente/deletar/999
Resultado Esperado

Erro ao excluir.

CT03 — PARTIÇÃO P3: ID NEGATIVO
Requisição
DELETE /parente/deletar/-1
Resultado Esperado

Erro de validação.

CT04 — PARTIÇÃO P4: ID NULO
Requisição
DELETE /parente/deletar/
Resultado Esperado

Erro de rota.

6. DOCUMENTAÇÃO DA API — EXCLUIR MEMBRO
Endpoint
DELETE /parente/deletar/{id}
Descrição

Responsável pela exclusão de parentes cadastrados no sistema.

Parâmetros
Parâmetro	Tipo	Descrição
id	integer	Identificador do parente
Respostas
200 — Exclusão realizada com sucesso
"parente 1 excluido com sucesso!"
404 — Parente não encontrado
{
  "detail": "Parente não encontrado"
}
422 — Erro de validação
{
  "detail": [
    {
      "loc": [
        "path",
        "id"
      ],
      "msg": "Input should be a valid integer"
    }
  ]
}
7. IMPLEMENTAÇÃO NO POSTMAN
Endpoint Testado
DELETE http://127.0.0.1:8000/parente/deletar/1
Caso de Teste 01 — Exclusão com sucesso
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
Caso de Teste 02 — ID inexistente
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
Caso de Teste 03 — ID inválido
pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
8. RELATÓRIO DE TESTE
RELATÓRIO DE EXECUÇÃO DE TESTES — API DE EXCLUSÃO DE MEMBRO
Endpoint testado
DELETE /parente/deletar/{id}
Ambiente de testes
Ferramenta: Postman
Ambiente: Localhost
Base URL: http://127.0.0.1:8000/
Data de execução: 02/06/2026
CT01 — Exclusão de membro com ID válido

Resultado esperado:

200 OK

Resultado obtido:

200 OK

Status:

✅ Aprovado

Evidência:

"parente 1 excluido com sucesso!"
CT02 — Exclusão de membro inexistente

Resultado esperado:

404 Not Found

Resultado obtido:

404 Not Found

Status:

✅ Aprovado

CT03 — Exclusão com ID inválido

Resultado esperado:

422 Validation Error

Resultado obtido:

422 Validation Error

Status:

✅ Aprovado

Resumo dos Resultados
Total de Testes	Aprovados	Reprovados
3	3	0ttps://github.com/user-attachments/assets/adf69721-8c35-4c2f-b474-062d9b4a4fb6" />