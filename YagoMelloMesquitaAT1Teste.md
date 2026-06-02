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

## Casos de Teste (CT)

### CT01 - PARTIÇÃO P1: DELETAR INVÁLIDO (ID INEXISTENTE)
* **URL:** `DELETE http://127.0.0.1:8000/consulta/deletar/99`
* **Response:**
```text
Internal Server Error

    Resultado: Delete Error

CT02 — PARTIÇÃO P2: ID NULO

    URL: DELETE http://127.0.0.1:8000/consulta/deletar/

    Response:

JSON

{
  "detail": "Not Found"
}

    Resultado: Not Found

CT03 — PARTIÇÃO P3: ID VÁLIDO

    URL: DELETE http://127.0.0.1:8000/consulta/deletar/1

    Response:

Plaintext

"consulta 1 excluida com sucesso!"

    Resultado: consulta excluida com sucesso

CT04 — PARTIÇÃO P4: LISTAR CONSULTAS COM REGISTROS

    URL: GET http://127.0.0.1:8000/consulta/listar

    Response:

JSON

[
  {
    "id": 1,
    "idoso_id": 2,
    "data_consulta": "2026-06-01T14:30:00",
    "nome_medico": "Dr. Carlos Silva",
    "observacao": "Retorno de rotina",
    "local": "Consultório 3"
  }
]

    Resultado: Retorna Lista

CT05 — PARTIÇÃO P5: LISTAR CONSULTAS SEM REGISTROS

    URL: GET http://127.0.0.1:8000/consulta/listar

    Response:

JSON

[]

    Resultado: Retorna Lista Vazia []

2. DOCUMENTAÇÃO ENDPOINT
Documentação da API — Deletar Consulta
Endpoint

    Método: DELETE

    Rota: /consulta/deletar/{id}

Descrição

Responsável por remover uma consulta do sistema utilizando o ID informado na URL.
Requisição

    Headers:

        Content-Type: application/json

Respostas

    200 — Ok

Plaintext

  "consulta 1 excluida com sucesso!"

    404 — Not Found

JSON

  {
    "detail": "Not Found"
  }

    500 — Internal Server Error

Plaintext

  Internal Server Error

Documentação da API — Listar Consultas
Endpoint

    Método: GET

    Rota: /consulta/listar

Descrição

Responsável por retornar a lista de todas as consultas agendadas no sistema.
Requisição

    Headers:

        Content-Type: application/json

Respostas

    200 — OK (Com dados)

JSON

  [
    {
      "id": 1,
      "idoso_id": 2,
      "data_consulta": "2026-06-01T14:30:00",
      "nome_medico": "Dr. Carlos Silva",
      "observacao": "Retorno de rotina",
      "local": "Consultório 3"
    }
  ]

    200 — OK (Sem dados)

JSON

  []

3. IMPLEMENTAÇÃO NO POSTMAN

Objetivo

Validar o funcionamento dos endpoints de listagem e exclusão de consultas utilizando o Postman, verificando cenários de sucesso e falha por meio de testes automatizados.
Configuração Global da Requisição

    Headers:

        Content-Type: application/json

    Autenticação: Não aplicável.

Caso de Teste 01 — Deletar consulta com sucesso

    Método: DELETE

    URL: http://localhost:8000/consulta/deletar/1

    Script de Teste

JavaScript

pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Deve conter mensagem de sucesso", function () {
    pm.expect(pm.response.text()).to.include("excluida com sucesso!");
});

Caso de Teste 02 — Deletar id inexistente

    Método: DELETE

    URL: http://localhost:8000/consulta/deletar/99

    Script de Teste

JavaScript

pm.test("Status code deve ser 500", function () {
    pm.response.to.have.status(500);
});

Caso de Teste 03 — Deletar id nulo (Sem ID na rota)

    Método: DELETE

    URL: http://localhost:8000/consulta/deletar/

    Script de Teste

JavaScript

pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Deve retornar detail Not Found", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.detail).to.eql("Not Found");
});

Caso de Teste 04 — Listar todas as consultas

    Método: GET

    URL: http://localhost:8000/consulta/listar

    Script de Teste

JavaScript

pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response deve retornar um Array de dados", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.be.an('array');
});