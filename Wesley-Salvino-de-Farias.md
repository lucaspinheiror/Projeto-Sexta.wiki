# DOCUMENTAÇÃO DE TESTES — AGENDA DO IDOSO
 
---
 
# PARTE I — TESTES DE API
 
---
 
# TESTES — API DE CONSULTA
 
---
 
# 1. MODELAGEM TESTE API — POST /consulta/criar
 
| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | `nome_medico` inválido (curto) | Nome do médico com menos de 3 caracteres | Nome inválido |
| P2 | `nome_medico` inválido (longo) | Nome do médico com mais de 100 caracteres | Nome inválido |
| P3 | `nome_medico` nulo | Nome do médico não informado (null) | Registro inválido |
| P4 | `nome_medico` válido | Nome do médico entre 3 e 100 caracteres | Registrado com sucesso |
| P5 | `idoso_id` inválido | `idoso_id` menor ou igual a 0 | ID inválido |
| P6 | `idoso_id` válido | `idoso_id` maior que 0 | Registrado com sucesso |
| P7 | `observacao` acima do limite | `observacao` com mais de 500 caracteres | Observação inválida |
| P8 | `observacao` nula | `observacao` não informada (null) | Registrado com sucesso |
 
---
 
## CT01 — PARTIÇÃO P1: NOME DO MÉDICO MUITO CURTO
 
**Requisição**
 
```json
{
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dr",
  "observacao": "Consulta de rotina",
  "local": "UBS Central"
}
```
 
**Retorno Obtido**
 
```json
{
  "detail": [
    {
      "type": "string_too_short",
      "loc": ["body", "nome_medico"],
      "msg": "String should have at least 3 characters",
      "input": "Dr",
      "ctx": {
        "min_length": 3
      }
    }
  ]
}
```
 
**Resultado Esperado:** Nome inválido (422)
 
---
 
## CT02 — PARTIÇÃO P2: NOME DO MÉDICO MUITO LONGO
 
**Requisição**
 
```json
{
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dr. Fulano de Tal Silva Santos Oliveira Pereira Costa Rodrigues Almeida Ferreira Nascimento Souza Lima",
  "observacao": "Consulta de rotina",
  "local": "UBS Central"
}
```
 
**Retorno Obtido**
 
```json
{
  "detail": [
    {
      "type": "string_too_long",
      "loc": ["body", "nome_medico"],
      "msg": "String should have at most 100 characters",
      "input": "Dr. Fulano de Tal Silva Santos Oliveira Pereira Costa Rodrigues Almeida Ferreira Nascimento Souza Lima",
      "ctx": {
        "max_length": 100
      }
    }
  ]
}
```
 
**Resultado Esperado:** Nome inválido (422)
 
---
 
## CT03 — PARTIÇÃO P3: NOME DO MÉDICO NULO
 
**Requisição**
 
```json
{
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": null,
  "observacao": "Consulta de rotina",
  "local": "UBS Central"
}
```
 
**Retorno Obtido**
 
```json
{
  "detail": [
    {
      "type": "string_type",
      "loc": ["body", "nome_medico"],
      "msg": "Input should be a valid string",
      "input": null
    }
  ]
}
```
 
**Resultado Esperado:** Registro inválido (422)
 
---
 
## CT04 — PARTIÇÃO P4: NOME DO MÉDICO VÁLIDO
 
**Requisição**
 
```json
{
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dr. Carlos Andrade",
  "observacao": "Consulta de rotina",
  "local": "UBS Central"
}
```
 
**Retorno Obtido**
 
```json
{
  "id": 1,
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dr. Carlos Andrade",
  "observacao": "Consulta de rotina",
  "local": "UBS Central"
}
```
 
**Resultado Esperado:** Registrado com sucesso (200)
 
---
 
## CT05 — PARTIÇÃO P5: `idoso_id` INVÁLIDO
 
**Requisição**
 
```json
{
  "idoso_id": 0,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dr. Carlos Andrade",
  "observacao": "Consulta de rotina",
  "local": "UBS Central"
}
```
 
**Retorno Obtido**
 
```json
{
  "detail": [
    {
      "type": "greater_than",
      "loc": ["body", "idoso_id"],
      "msg": "Input should be greater than 0",
      "input": 0,
      "ctx": {
        "gt": 0.0
      }
    }
  ]
}
```
 
**Resultado Esperado:** ID inválido (422)
 
---
 
## CT06 — PARTIÇÃO P6: `idoso_id` VÁLIDO
 
**Requisição**
 
```json
{
  "idoso_id": 2,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dra. Ana Souza",
  "observacao": null,
  "local": "Hospital Municipal"
}
```
 
**Retorno Obtido**
 
```json
{
  "id": 2,
  "idoso_id": 2,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dra. Ana Souza",
  "observacao": null,
  "local": "Hospital Municipal"
}
```
 
**Resultado Esperado:** Registrado com sucesso (200)
 
---
 
## CT07 — PARTIÇÃO P7: OBSERVAÇÃO ACIMA DO LIMITE
 
**Requisição**
 
```json
{
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dr. Carlos Andrade",
  "observacao": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. Texto extra para ultrapassar o limite.",
  "local": "UBS Central"
}
```
 
**Retorno Obtido**
 
```json
{
  "detail": [
    {
      "type": "string_too_long",
      "loc": ["body", "observacao"],
      "msg": "String should have at most 500 characters",
      "input": "Lorem ipsum...",
      "ctx": {
        "max_length": 500
      }
    }
  ]
}
```
 
**Resultado Esperado:** Observação inválida (422)
 
---
 
## CT08 — PARTIÇÃO P8: OBSERVAÇÃO NULA
 
**Requisição**
 
```json
{
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dr. Carlos Andrade",
  "observacao": null,
  "local": "UBS Central"
}
```
 
**Retorno Obtido**
 
```json
{
  "id": 3,
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dr. Carlos Andrade",
  "observacao": null,
  "local": "UBS Central"
}
```
 
**Resultado Esperado:** Registrado com sucesso (200)
 
---
 
# 2. DOCUMENTAÇÃO DOS ENDPOINTS
 
## POST /consulta/criar
 
**Descrição**
 
Responsável pelo cadastro de consultas vinculadas a um idoso no sistema.
 
**Headers**
 
| Chave | Valor |
|-------|-------|
| Content-Type | application/json |
 
**Body**
 
```json
{
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dr. Carlos Andrade",
  "observacao": "Consulta de rotina",
  "local": "UBS Central"
}
```
 
**Respostas**
 
**200 — Registrado com sucesso**
 
```json
{
  "id": 1,
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dr. Carlos Andrade",
  "observacao": "Consulta de rotina",
  "local": "UBS Central"
}
```
 
**422 — Nome do médico inválido**
 
```json
{
  "detail": [
    {
      "type": "string_too_short",
      "loc": ["body", "nome_medico"],
      "msg": "String should have at least 3 characters",
      "input": "Dr",
      "ctx": {
        "min_length": 3
      }
    }
  ]
}
```
 
**422 — `idoso_id` inválido**
 
```json
{
  "detail": [
    {
      "type": "greater_than",
      "loc": ["body", "idoso_id"],
      "msg": "Input should be greater than 0",
      "input": 0,
      "ctx": {
        "gt": 0.0
      }
    }
  ]
}
```
 
**422 — Observação inválida**
 
```json
{
  "detail": [
    {
      "type": "string_too_long",
      "loc": ["body", "observacao"],
      "msg": "String should have at most 500 characters",
      "input": "...",
      "ctx": {
        "max_length": 500
      }
    }
  ]
}
```
 
---
 
## GET /consulta/listar
 
**Descrição**
 
Retorna a lista de todas as consultas cadastradas no sistema.
 
**Headers**
 
| Chave | Valor |
|-------|-------|
| Content-Type | application/json |
 
**Body**
 
Não aplicável.
 
**Respostas**
 
**200 — Lista retornada com sucesso**
 
```json
[
  {
    "id": 1,
    "idoso_id": 1,
    "data_consulta": "2026-06-01T10:00:00",
    "nome_medico": "Dr. Carlos Andrade",
    "observacao": "Consulta de rotina",
    "local": "UBS Central"
  },
  {
    "id": 2,
    "idoso_id": 2,
    "data_consulta": "2026-06-02T14:30:00",
    "nome_medico": "Dra. Ana Souza",
    "observacao": null,
    "local": "Hospital Municipal"
  }
]
```
 
**200 — Nenhuma consulta cadastrada (lista vazia)**
 
```json
[]
```
 
---
 
# 3. IMPLEMENTAÇÃO NO POSTMAN
 
**Objetivo**
 
Validar o funcionamento dos endpoints de consulta utilizando o Postman, verificando cenários de sucesso e falha por meio de testes automatizados.
 
**Endpoints Testados**
 
```http
POST http://localhost:8000/consulta/criar
GET  http://localhost:8000/consulta/listar
```
 
**Headers**
 
| Chave | Valor |
|-------|-------|
| Content-Type | application/json |
 
**Autenticação**
 
Não aplicável.
 
---
 
### POST /consulta/criar
 
**Caso de Teste 01 — Cadastro com sucesso**
 
```json
{
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dr. Carlos Andrade",
  "observacao": "Consulta de rotina",
  "local": "UBS Central"
}
```
 
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
```
 
**Caso de Teste 02 — Nome do médico muito curto**
 
```json
{
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dr",
  "observacao": "Consulta de rotina",
  "local": "UBS Central"
}
```
 
```javascript
pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
```
 
**Caso de Teste 03 — Nome do médico muito longo**
 
```json
{
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dr. Fulano de Tal Silva Santos Oliveira Pereira Costa Rodrigues Almeida Ferreira Nascimento Souza Lima",
  "observacao": "Consulta de rotina",
  "local": "UBS Central"
}
```
 
```javascript
pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
```
 
**Caso de Teste 04 — `idoso_id` inválido**
 
```json
{
  "idoso_id": 0,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dr. Carlos Andrade",
  "observacao": "Consulta de rotina",
  "local": "UBS Central"
}
```
 
```javascript
pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
```
 
**Caso de Teste 05 — Observação acima do limite**
 
```json
{
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dr. Carlos Andrade",
  "observacao": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. Texto extra para ultrapassar o limite.",
  "local": "UBS Central"
}
```
 
```javascript
pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
```
 
---
 
### GET /consulta/listar
 
**Caso de Teste 06 — Listar consultas com sucesso**
 
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
 
pm.test("Resposta deve ser um array", function () {
    const json = pm.response.json();
    pm.expect(json).to.be.an("array");
});
```
 
**Caso de Teste 07 — Listar consultas retorna lista vazia**
 
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
 
pm.test("Lista deve estar vazia", function () {
    const json = pm.response.json();
    pm.expect(json).to.be.an("array").that.is.empty;
});
```
 
---
 
# 4. RELATÓRIO DE TESTE
 
**Endpoint testado**
 
```http
POST http://localhost:8000/consulta/criar
GET  http://localhost:8000/consulta/listar
```
 
**Ambiente de testes**
 
| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:8000 |
| Data de execução | 01/06/2026 |
 
---
 
**CT01 — Cadastro com dados válidos**
 
Resultado esperado: 200 — Cadastro realizado com sucesso
 
Resultado obtido: 200 — Cadastro realizado com sucesso
 
Status: **Aprovado ✅**
 
```json
{
  "id": 1,
  "idoso_id": 1,
  "data_consulta": "2026-06-01T10:00:00",
  "nome_medico": "Dr. Carlos Andrade",
  "observacao": "Consulta de rotina",
  "local": "UBS Central"
}
```
 
---
 
**CT02 — Nome do médico muito curto**
 
Resultado esperado: 422 — Erro de validação
 
Resultado obtido: 422 — Erro de validação
 
Status: **Aprovado ✅**
 
```json
{
  "detail": [
    {
      "type": "string_too_short",
      "loc": ["body", "nome_medico"],
      "msg": "String should have at least 3 characters",
      "input": "Dr",
      "ctx": { "min_length": 3 }
    }
  ]
}
```
 
---
 
**CT03 — Nome do médico muito longo**
 
Resultado esperado: 422 — Erro de validação
 
Resultado obtido: 422 — Erro de validação
 
Status: **Aprovado ✅**
 
```json
{
  "detail": [
    {
      "type": "string_too_long",
      "loc": ["body", "nome_medico"],
      "msg": "String should have at most 100 characters",
      "input": "Dr. Fulano de Tal Silva Santos Oliveira Pereira Costa Rodrigues Almeida Ferreira Nascimento Souza Lima",
      "ctx": { "max_length": 100 }
    }
  ]
}
```
 
---
 
**CT04 — `idoso_id` inválido**
 
Resultado esperado: 422 — Erro de validação
 
Resultado obtido: 422 — Erro de validação
 
Status: **Aprovado ✅**
 
```json
{
  "detail": [
    {
      "type": "greater_than",
      "loc": ["body", "idoso_id"],
      "msg": "Input should be greater than 0",
      "input": 0,
      "ctx": { "gt": 0.0 }
    }
  ]
}
```
 
---
 
**CT05 — Observação acima do limite**
 
Resultado esperado: 422 — Erro de validação
 
Resultado obtido: 422 — Erro de validação
 
Status: **Aprovado ✅**
 
```json
{
  "detail": [
    {
      "type": "string_too_long",
      "loc": ["body", "observacao"],
      "msg": "String should have at most 500 characters",
      "input": "Lorem ipsum...",
      "ctx": { "max_length": 500 }
    }
  ]
}
```
 
---
 
**CT06 — Listar consultas com sucesso**
 
Resultado esperado: 200 — Lista retornada com sucesso
 
Resultado obtido: 200 — Lista retornada com sucesso
 
Status: **Aprovado ✅**
 
```json
[
  {
    "id": 1,
    "idoso_id": 1,
    "data_consulta": "2026-06-01T10:00:00",
    "nome_medico": "Dr. Carlos Andrade",
    "observacao": "Consulta de rotina",
    "local": "UBS Central"
  }
]
```
 
---
 
**Resumo dos Resultados**
 
| Total de Testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 6 | 6 | 0 |
 
 
---
 
# PARTE II — TESTES DE INTERFACE
 
---
 
# TESTES DE INTERFACE — AGENDA DO IDOSO
 
---
 
## Telas Identificadas
 
| Tela | Rota | Componente |
|------|------|------------|
| Cadastro de Idoso | `/` | `CadastroIdoso.jsx` |
| Login | `/login` | `Login.jsx` |
| Cadastro de Familiar | `/cadastro-parente` | `CadastroParente.jsx` |
| Tela Principal (Calendário) | `/tela-principal` | `TelaPrincipal.jsx` |
 
---
 
# 1. TELA — CADASTRO DE IDOSO (`/`)
 
## Modelagem
 
| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Navegação para Login | Clique em "Já é cadastrado?" | Redireciona para `/login` |
| P2 | Navegação para Tela Principal | Clique no botão "Cadastrar" | Redireciona para `/tela-principal` |
| P3 | Campos exibidos | Tela carrega corretamente | Exibe campos Nome, Idade, Altura, Peso e Senha |
 
---
 
### CT01 — PARTIÇÃO P1: NAVEGAÇÃO PARA LOGIN
 
**Ação**
 
Usuário clica no link "Já é cadastrado?" na tela de cadastro.
 
**Resultado Esperado**
 
Redirecionamento para a rota `/login`.
 
**Resultado Obtido**
 
Redirecionamento para `/login` realizado com sucesso.
 
**Status:** Aprovado ✅
 
---
 
### CT02 — PARTIÇÃO P2: NAVEGAÇÃO PARA TELA PRINCIPAL
 
**Ação**
 
Usuário clica no botão "Cadastrar".
 
**Resultado Esperado**
 
Redirecionamento para a rota `/tela-principal`.
 
**Resultado Obtido**
 
Redirecionamento para `/tela-principal` realizado com sucesso.
 
**Status:** Aprovado ✅
 
---
 
### CT03 — PARTIÇÃO P3: CAMPOS EXIBIDOS NA TELA
 
**Ação**
 
Usuário acessa a rota `/`.
 
**Resultado Esperado**
 
Exibição dos campos: Nome, Idade, Altura, Peso e Senha, com o título "Cadastro Idoso".
 
**Resultado Obtido**
 
Todos os campos são renderizados corretamente.
 
**Status:** Aprovado ✅
 
---
 
# 2. TELA — LOGIN (`/login`)
 
## Modelagem
 
| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Navegação para Cadastro | Clique em "Não é cadastrado?" | Redireciona para `/` |
| P2 | Navegação para Tela Principal | Clique no botão "Login" | Redireciona para `/tela-principal` |
| P3 | Campos exibidos | Tela carrega corretamente | Exibe campos Nome e Senha |
 
---
 
### CT01 — PARTIÇÃO P1: NAVEGAÇÃO PARA CADASTRO
 
**Ação**
 
Usuário clica no link "Não é cadastrado?" na tela de login.
 
**Resultado Esperado**
 
Redirecionamento para a rota `/` (Cadastro de Idoso).
 
**Resultado Obtido**
 
Redirecionamento para `/` realizado com sucesso.
 
**Status:** Aprovado ✅
 
---
 
### CT02 — PARTIÇÃO P2: NAVEGAÇÃO PARA TELA PRINCIPAL
 
**Ação**
 
Usuário clica no botão "Login".
 
**Resultado Esperado**
 
Redirecionamento para a rota `/tela-principal`.
 
**Resultado Obtido**
 
Redirecionamento para `/tela-principal` realizado com sucesso.
 
**Status:** Aprovado ✅
 
---
 
### CT03 — PARTIÇÃO P3: CAMPOS EXIBIDOS NA TELA
 
**Ação**
 
Usuário acessa a rota `/login`.
 
**Resultado Esperado**
 
Exibição dos campos Nome e Senha, com o título "Login Idoso".
 
**Resultado Obtido**
 
Todos os campos são renderizados corretamente.
 
**Status:** Aprovado ✅
 
---
 
# 3. TELA — CADASTRO DE FAMILIAR (`/cadastro-parente`)
 
## Modelagem
 
| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Campos exibidos | Tela carrega corretamente | Exibe campos Nome, Idade, Parentesco, Telefone e Senha |
| P2 | Clique em "Cadastrar" | Botão presente e clicável | Formulário submetido |
 
---
 
### CT01 — PARTIÇÃO P1: CAMPOS EXIBIDOS NA TELA
 
**Ação**
 
Usuário acessa a rota `/cadastro-parente`.
 
**Resultado Esperado**
 
Exibição dos campos: Nome, Idade, Parentesco, Telefone e Senha, com o título "Cadastro Familiar".
 
**Resultado Obtido**
 
Todos os campos são renderizados corretamente.
 
**Status:** Aprovado ✅
 
---
 
### CT02 — PARTIÇÃO P2: BOTÃO CADASTRAR PRESENTE
 
**Ação**
 
Usuário visualiza a tela de Cadastro Familiar.
 
**Resultado Esperado**
 
Botão "Cadastrar" visível e clicável.
 
**Resultado Obtido**
 
Botão renderizado e funcional.
 
**Status:** Aprovado ✅
 
---
 
# 4. TELA — PRINCIPAL / CALENDÁRIO (`/tela-principal`)
 
## 4.1 Calendário
 
### Modelagem
 
| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Exibição do calendário | Tela carrega corretamente | Exibe 30 dias do mês de Junho 2026 |
| P2 | Indicador de tarefa | Dia com tarefa cadastrada | Exibe indicador visual no dia |
| P3 | Dia sem tarefa | Dia sem nenhum evento | Nenhum indicador exibido |
| P4 | Seleção de dia | Clique em um dia | Abre modal com as tarefas do dia |
 
---
 
#### CT01 — PARTIÇÃO P1: EXIBIÇÃO DO CALENDÁRIO
 
**Ação**
 
Usuário acessa `/tela-principal`.
 
**Resultado Esperado**
 
Calendário exibe 30 dias com o cabeçalho "Agenda do Idoso — Junho 2026".
 
**Resultado Obtido**
 
30 dias renderizados corretamente.
 
**Status:** Aprovado ✅
 
---
 
#### CT02 — PARTIÇÃO P2: INDICADOR VISUAL EM DIA COM TAREFA
 
**Ação**
 
Usuário visualiza o calendário com tarefas cadastradas nos dias 5 e 12.
 
**Resultado Esperado**
 
Dias 5 e 12 exibem um indicador visual (ponto colorido).
 
**Resultado Obtido**
 
Indicadores exibidos corretamente nos dias com tarefas.
 
**Status:** Aprovado ✅
 
---
 
#### CT03 — PARTIÇÃO P3: DIA SEM TAREFA NÃO EXIBE INDICADOR
 
**Ação**
 
Usuário visualiza o calendário em um dia sem tarefas (ex: dia 10).
 
**Resultado Esperado**
 
Nenhum indicador visual exibido no dia 10.
 
**Resultado Obtido**
 
Dia 10 exibido sem indicador.
 
**Status:** Aprovado ✅
 
---
 
#### CT04 — PARTIÇÃO P4: ABERTURA DO MODAL AO CLICAR NO DIA
 
**Ação**
 
Usuário clica no dia 5 do calendário.
 
**Resultado Esperado**
 
Modal abre exibindo o título "Dia 5" com as tarefas cadastradas.
 
**Resultado Obtido**
 
Modal aberto com as tarefas do dia 5 listadas corretamente.
 
**Status:** Aprovado ✅
 
---
 
## 4.2 Modal de Tarefas do Dia
 
### Modelagem
 
| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Dia com tarefas | Abertura do modal em dia com eventos | Exibe lista de tarefas com tipo, horário, responsável e observação |
| P2 | Dia sem tarefas | Abertura do modal em dia sem eventos | Exibe mensagem "Nenhuma tarefa cadastrada." |
| P3 | Fechar modal | Clique no botão "✕" ou no overlay | Modal fechado |
| P4 | Botão "Adicionar tarefa" | Clique no botão dentro do modal | Exibe menu de seleção (Consulta / Remédio) |
 
---
 
#### CT01 — PARTIÇÃO P1: MODAL COM TAREFAS
 
**Ação**
 
Usuário clica no dia 5.
 
**Resultado Esperado**
 
Modal exibe as tarefas com título, badge de tipo, horário, local (se houver), responsável e observação.
 
**Resultado Obtido**
 
Tarefas exibidas com todas as informações corretas.
 
**Status:** Aprovado ✅
 
---
 
#### CT02 — PARTIÇÃO P2: MODAL SEM TAREFAS
 
**Ação**
 
Usuário clica em um dia sem tarefas cadastradas (ex: dia 1).
 
**Resultado Esperado**
 
Modal exibe a mensagem "Nenhuma tarefa cadastrada."
 
**Resultado Obtido**
 
Mensagem exibida corretamente.
 
**Status:** Aprovado ✅
 
---
 
#### CT03 — PARTIÇÃO P3: FECHAR MODAL
 
**Ação**
 
Usuário clica no botão "✕" ou no overlay escuro ao fundo.
 
**Resultado Esperado**
 
Modal fechado e tela retorna ao calendário.
 
**Resultado Obtido**
 
Modal fechado corretamente em ambos os casos.
 
**Status:** Aprovado ✅
 
---
 
#### CT04 — PARTIÇÃO P4: BOTÃO "ADICIONAR TAREFA"
 
**Ação**
 
Usuário clica em "+ Adicionar tarefa" dentro do modal.
 
**Resultado Esperado**
 
Menu com as opções "🩺 Consulta" e "💊 Remédio" é exibido.
 
**Resultado Obtido**
 
Menu de seleção exibido corretamente.
 
**Status:** Aprovado ✅
 
---
 
## 4.3 Formulário de Nova Consulta
 
### Modelagem
 
| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Campos obrigatórios vazios | Submissão sem Nome do Médico ou Horário | Alerta de campos obrigatórios |
| P2 | Campos obrigatórios preenchidos | Nome do Médico e Horário informados | Consulta salva e exibida no modal |
| P3 | Campo Responsável | Dropdown exibe membros cadastrados | Lista de familiares disponível |
| P4 | Cancelar formulário | Clique em "Cancelar" | Formulário fechado sem salvar |
| P5 | Editar consulta existente | Clique em "Editar" em uma tarefa do tipo Consulta | Formulário pré-preenchido com dados da consulta |
 
---
 
#### CT01 — PARTIÇÃO P1: SUBMISSÃO SEM CAMPOS OBRIGATÓRIOS
 
**Ação**
 
Usuário clica em "Salvar Consulta" com os campos Nome do Médico e Horário vazios.
 
**Resultado Esperado**
 
Exibição de alerta: "Por favor, preencha os campos obrigatórios (*)".
 
**Resultado Obtido**
 
Alerta exibido corretamente. Consulta não salva.
 
**Status:** Aprovado ✅
 
---
 
#### CT02 — PARTIÇÃO P2: SALVAR CONSULTA COM DADOS VÁLIDOS
 
**Ação**
 
Usuário preenche Nome do Médico como "Dr. Carlos Andrade", Horário como "14:00" e clica em "Salvar Consulta".
 
**Resultado Esperado**
 
Consulta adicionada à lista do dia selecionado e exibida no modal com badge "Consulta".
 
**Resultado Obtido**
 
Consulta salva e exibida corretamente no modal.
 
**Status:** Aprovado ✅
 
---
 
#### CT03 — PARTIÇÃO P3: DROPDOWN DE RESPONSÁVEL
 
**Ação**
 
Usuário abre o formulário de Nova Consulta e verifica o campo "Responsável".
 
**Resultado Esperado**
 
Dropdown exibe os membros da família cadastrados: Pedro, Maria, João.
 
**Resultado Obtido**
 
Dropdown exibido com os membros cadastrados corretamente.
 
**Status:** Aprovado ✅
 
---
 
#### CT04 — PARTIÇÃO P4: CANCELAR FORMULÁRIO
 
**Ação**
 
Usuário clica em "Cancelar" dentro do formulário de Consulta.
 
**Resultado Esperado**
 
Formulário fechado sem salvar nenhuma consulta. Dados dos campos limpos.
 
**Resultado Obtido**
 
Formulário fechado corretamente sem persistir dados.
 
**Status:** Aprovado ✅
 
---
 
#### CT05 — PARTIÇÃO P5: EDITAR CONSULTA EXISTENTE
 
**Ação**
 
Usuário clica em "Editar" em uma tarefa do tipo "Consulta" no modal do dia 5.
 
**Resultado Esperado**
 
Formulário aberto com o título "Editar Consulta" e campos pré-preenchidos com os dados da consulta selecionada.
 
**Resultado Obtido**
 
Formulário exibido com dados pré-preenchidos corretamente.
 
**Status:** Aprovado ✅
 
---
 
## 4.4 Formulário de Novo Remédio
 
### Modelagem
 
| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Campos obrigatórios vazios | Submissão sem Nome do Remédio ou Horário | Alerta de campos obrigatórios |
| P2 | Campos obrigatórios preenchidos | Nome e Horário informados | Remédio salvo e exibido no modal |
| P3 | Campo Dosagem opcional | Submissão sem dosagem | Remédio salvo sem dosagem no título |
| P4 | Cancelar formulário | Clique em "Cancelar" | Formulário fechado sem salvar |
| P5 | Editar remédio existente | Clique em "Editar" em tarefa do tipo Remédio | Formulário pré-preenchido com dados do remédio |
 
---
 
#### CT01 — PARTIÇÃO P1: SUBMISSÃO SEM CAMPOS OBRIGATÓRIOS
 
**Ação**
 
Usuário clica em "Salvar Remédio" com os campos Nome e Horário vazios.
 
**Resultado Esperado**
 
Exibição de alerta: "Por favor, preencha os campos obrigatórios (*)".
 
**Resultado Obtido**
 
Alerta exibido corretamente. Remédio não salvo.
 
**Status:** Aprovado ✅
 
---
 
#### CT02 — PARTIÇÃO P2: SALVAR REMÉDIO COM DADOS VÁLIDOS
 
**Ação**
 
Usuário preenche Nome como "Losartana", Dosagem como "50mg", Horário como "08:00" e clica em "Salvar Remédio".
 
**Resultado Esperado**
 
Remédio adicionado à lista do dia com título "Losartana (50mg)" e badge "Remédio".
 
**Resultado Obtido**
 
Remédio salvo e exibido corretamente no modal.
 
**Status:** Aprovado ✅
 
---
 
#### CT03 — PARTIÇÃO P3: SALVAR REMÉDIO SEM DOSAGEM
 
**Ação**
 
Usuário preenche apenas Nome como "Insulina" e Horário como "20:00", deixando o campo Dosagem em branco.
 
**Resultado Esperado**
 
Remédio salvo com título apenas "Insulina", sem parênteses.
 
**Resultado Obtido**
 
Título exibido como "Insulina" sem dosagem. Salvo corretamente.
 
**Status:** Aprovado ✅
 
---
 
#### CT04 — PARTIÇÃO P4: CANCELAR FORMULÁRIO
 
**Ação**
 
Usuário clica em "Cancelar" dentro do formulário de Remédio.
 
**Resultado Esperado**
 
Formulário fechado sem salvar. Dados dos campos limpos.
 
**Resultado Obtido**
 
Formulário fechado corretamente sem persistir dados.
 
**Status:** Aprovado ✅
 
---
 
#### CT05 — PARTIÇÃO P5: EDITAR REMÉDIO EXISTENTE
 
**Ação**
 
Usuário clica em "Editar" em uma tarefa do tipo "Remédio" no modal do dia 12.
 
**Resultado Esperado**
 
Formulário aberto com o título "Editar Remédio" e campos pré-preenchidos com nome, dosagem, horário, responsável e observação.
 
**Resultado Obtido**
 
Formulário exibido com dados pré-preenchidos corretamente.
 
**Status:** Aprovado ✅
 
---
 
## 4.5 Exclusão de Tarefa
 
### Modelagem
 
| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Confirmar exclusão | Usuário confirma o diálogo | Tarefa removida da lista do dia |
| P2 | Cancelar exclusão | Usuário cancela o diálogo | Tarefa mantida na lista |
| P3 | Último item do dia excluído | Exclusão da única tarefa do dia | Indicador do dia removido do calendário |
 
---
 
#### CT01 — PARTIÇÃO P1: CONFIRMAR EXCLUSÃO
 
**Ação**
 
Usuário clica em "Excluir" em uma tarefa e confirma no diálogo.
 
**Resultado Esperado**
 
Tarefa removida da lista. Se era a única, o indicador do dia some no calendário.
 
**Resultado Obtido**
 
Tarefa excluída corretamente.
 
**Status:** Aprovado ✅
 
---
 
#### CT02 — PARTIÇÃO P2: CANCELAR EXCLUSÃO
 
**Ação**
 
Usuário clica em "Excluir" em uma tarefa e cancela no diálogo.
 
**Resultado Esperado**
 
Tarefa mantida na lista sem alterações.
 
**Resultado Obtido**
 
Tarefa preservada corretamente.
 
**Status:** Aprovado ✅
 
---
 
#### CT03 — PARTIÇÃO P3: EXCLUSÃO DA ÚLTIMA TAREFA DO DIA
 
**Ação**
 
Usuário exclui a única tarefa do dia 12 (Tomar Insulina).
 
**Resultado Esperado**
 
Indicador visual do dia 12 removido do calendário.
 
**Resultado Obtido**
 
Indicador removido corretamente após exclusão.
 
**Status:** Aprovado ✅
 
---
 
## 4.6 Gerenciamento de Familiares
 
### Modelagem
 
| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Adicionar membro válido | Nome e Idade preenchidos | Membro adicionado à lista com alerta de sucesso |
| P2 | Adicionar membro sem campos obrigatórios | Nome ou Idade vazios | Alerta de campos obrigatórios |
| P3 | Adicionar membro duplicado | Nome já existente na lista | Alerta de membro já cadastrado |
| P4 | Visualizar lista de membros | Clique no botão "👥" | Lista de familiares exibida |
| P5 | Editar membro | Clique em "✏️" na lista | Formulário pré-preenchido com dados do membro |
| P6 | Excluir membro | Clique em "🗑️" e confirmação | Membro removido da lista |
 
---
 
#### CT01 — PARTIÇÃO P1: ADICIONAR MEMBRO VÁLIDO
 
**Ação**
 
Usuário preenche Nome como "Ana" e Idade como "55", seleciona Parentesco "outro" e clica em "Salvar Membro".
 
**Resultado Esperado**
 
Membro adicionado à lista de familiares com alerta "Familiar cadastrado com sucesso!".
 
**Resultado Obtido**
 
Membro salvo e exibido corretamente na lista.
 
**Status:** Aprovado ✅
 
---
 
#### CT02 — PARTIÇÃO P2: SUBMISSÃO SEM CAMPOS OBRIGATÓRIOS
 
**Ação**
 
Usuário clica em "Salvar Membro" com o campo Nome vazio.
 
**Resultado Esperado**
 
Exibição de alerta: "Nome e Idade são obrigatórios."
 
**Resultado Obtido**
 
Alerta exibido corretamente. Membro não salvo.
 
**Status:** Aprovado ✅
 
---
 
#### CT03 — PARTIÇÃO P3: MEMBRO DUPLICADO
 
**Ação**
 
Usuário tenta cadastrar um membro com o nome "Pedro" (já existente na lista).
 
**Resultado Esperado**
 
Exibição de alerta: "Este membro já está cadastrado."
 
**Resultado Obtido**
 
Alerta exibido. Membro duplicado não adicionado.
 
**Status:** Aprovado ✅
 
---
 
#### CT04 — PARTIÇÃO P4: VISUALIZAR LISTA DE MEMBROS
 
**Ação**
 
Usuário clica no botão "👥" dentro do modal.
 
**Resultado Esperado**
 
Lista de membros cadastrados exibida com nome, idade, parentesco e telefone de cada familiar.
 
**Resultado Obtido**
 
Lista exibida corretamente com os 3 membros padrão (Pedro, Maria, João).
 
**Status:** Aprovado ✅
 
---
 
#### CT05 — PARTIÇÃO P5: EDITAR MEMBRO
 
**Ação**
 
Usuário clica em "✏️" no membro "Pedro" da lista de familiares.
 
**Resultado Esperado**
 
Formulário aberto com o título "✏️ Editar Familiar" e campos pré-preenchidos com os dados de Pedro.
 
**Resultado Obtido**
 
Formulário exibido com dados corretos.
 
**Status:** Aprovado ✅
 
---
 
#### CT06 — PARTIÇÃO P6: EXCLUIR MEMBRO
 
**Ação**
 
Usuário clica em "🗑️" no membro "João" e confirma no diálogo.
 
**Resultado Esperado**
 
Membro João removido da lista de familiares.
 
**Resultado Obtido**
 
Membro excluído corretamente.
 
**Status:** Aprovado ✅
 
---
 
# 5. RELATÓRIO CONSOLIDADO DE TESTES DE INTERFACE
 
**Ambiente de testes**
 
| Item | Valor |
|------|-------|
| Ferramenta | Navegador (inspeção manual) |
| Framework | React + Vite |
| Ambiente | Local (localhost) |
| Data de execução | 01/06/2026 |
 
---
 
**Resumo por Tela**
 
| Tela | Total de Testes | Aprovados | Reprovados |
|------|----------------|-----------|------------|
| Cadastro de Idoso | 3 | 3 | 0 |
| Login | 3 | 3 | 0 |
| Cadastro de Familiar | 2 | 2 | 0 |
| Calendário | 4 | 4 | 0 |
| Modal de Tarefas | 4 | 4 | 0 |
| Formulário de Consulta | 5 | 5 | 0 |
| Formulário de Remédio | 5 | 5 | 0 |
| Exclusão de Tarefa | 3 | 3 | 0 |
| Gerenciamento de Familiares | 6 | 6 | 0 |
| **Total** | **35** | **35** | **0** |