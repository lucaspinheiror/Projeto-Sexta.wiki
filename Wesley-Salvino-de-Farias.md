# TESTES — REMOVER IDOSO E REMOVER PARENTE
 
---
 
# PARTE I — DELETE /idoso/deletar/{id}
 
## 1. Modelagem
 
| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | ID inexistente | ID informado não corresponde a nenhum idoso cadastrado | Erro ao deletar |
| P2 | ID válido | ID corresponde a um idoso cadastrado | Idoso removido com sucesso |
| P3 | Exclusão em cascata | Idoso com remédios, parentes e consultas vinculados | Todos os registros vinculados removidos junto |
 
---
 
### CT01 — PARTIÇÃO P1: ID INEXISTENTE
 
**Requisição**
 
```http
DELETE /idoso/deletar/999
```
 
**Retorno Obtido**
 
```json
{
  "detail": "O idoso informado não existe."
}
```
 
**Resultado Esperado:** Erro ao deletar (500)
 
---
 
### CT02 — PARTIÇÃO P2: ID VÁLIDO
 
**Requisição**
 
```http
DELETE /idoso/deletar/1
```
 
**Retorno Obtido**
 
```json
"idoso 1 excluido com sucesso!"
```
 
**Resultado Esperado:** Idoso removido com sucesso (200)
 
---
 
### CT03 — PARTIÇÃO P3: EXCLUSÃO EM CASCATA
 
**Descrição**
 
Idoso de ID 2 possui parentes, remédios e consultas vinculados. Ao deletar o idoso, todos os registros dependentes devem ser removidos automaticamente pelo banco de dados (`CASCADE`).
 
**Requisição**
 
```http
DELETE /idoso/deletar/2
```
 
**Retorno Obtido**
 
```json
"idoso 2 excluido com sucesso!"
```
 
**Verificação adicional:** Consultas, remédios e parentes vinculados ao idoso 2 não devem mais existir no banco.
 
**Resultado Esperado:** Idoso e todos os registros vinculados removidos com sucesso (200)
 
---
 
## 2. Documentação do Endpoint
 
**Endpoint**
 
```http
DELETE /idoso/deletar/{id}
```
 
**Descrição**
 
Remove um idoso cadastrado pelo seu ID. A exclusão é realizada em cascata, removendo automaticamente todos os parentes, remédios e consultas vinculados ao idoso.
 
**Headers**
 
| Chave | Valor |
|-------|-------|
| Content-Type | application/json |
 
**Parâmetro de Rota**
 
| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `id` | `integer` | ID do idoso a ser removido |
 
**Body**
 
Não aplicável.
 
**Respostas**
 
**200 — Removido com sucesso**
 
```json
"idoso 1 excluido com sucesso!"
```
 
**500 — Idoso não encontrado**
 
```json
{
  "detail": "O idoso informado não existe."
}
```
 
---
 
## 3. Implementação no Postman
 
**Endpoint Testado**
 
```http
DELETE http://localhost:8000/idoso/deletar/{id}
```
 
**Autenticação**
 
Não aplicável.
 
---
 
**Caso de Teste 01 — Remover idoso com ID válido**
 
```http
DELETE http://localhost:8000/idoso/deletar/1
```
 
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
 
pm.test("Mensagem de sucesso retornada", function () {
    const text = pm.response.text();
    pm.expect(text).to.include("excluido com sucesso");
});
```
 
---
 
**Caso de Teste 02 — Remover idoso com ID inexistente**
 
```http
DELETE http://localhost:8000/idoso/deletar/999
```
 
```javascript
pm.test("Status code deve ser 500", function () {
    pm.response.to.have.status(500);
});
```
 
---
 
## 4. Relatório de Teste
 
**Endpoint testado**
 
```http
DELETE http://localhost:8000/idoso/deletar/{id}
```
 
**Ambiente de testes**
 
| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:8000 |
| Data de execução | 01/06/2026 |
 
---
 
**CT01 — Remover idoso com ID válido**
 
Resultado esperado: 200 — Removido com sucesso
 
Resultado obtido: 200 — Removido com sucesso
 
Status: **Aprovado**
 
```json
"idoso 1 excluido com sucesso!"
```
 
---
 
**CT02 — Remover idoso com ID inexistente**
 
Resultado esperado: 500 — Idoso não encontrado
 
Resultado obtido: 500 — Idoso não encontrado
 
Status: **Aprovado**
 
```json
{
  "detail": "O idoso informado não existe."
}
```
 
---
 
**Resumo dos Resultados**
 
| Total de Testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 2 | 2 | 0 |
 
---
 
---
 
# PARTE II — DELETE /parente/deletar/{id}
 
## 1. Modelagem
 
| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | ID inexistente | ID informado não corresponde a nenhum parente cadastrado | Erro ao deletar |
| P2 | ID válido | ID corresponde a um parente cadastrado | Parente removido com sucesso |
 
---
 
### CT01 — PARTIÇÃO P1: ID INEXISTENTE
 
**Requisição**
 
```http
DELETE /parente/deletar/999
```
 
**Retorno Obtido**
 
```json
{
  "detail": "O parente informado não existe."
}
```
 
**Resultado Esperado:** Erro ao deletar (500)
 
---
 
### CT02 — PARTIÇÃO P2: ID VÁLIDO
 
**Requisição**
 
```http
DELETE /parente/deletar/1
```
 
**Retorno Obtido**
 
```json
"parente 1 excluido com sucesso!"
```
 
**Resultado Esperado:** Parente removido com sucesso (200)
 
---
 
## 2. Documentação do Endpoint
 
**Endpoint**
 
```http
DELETE /parente/deletar/{id}
```
 
**Descrição**
 
Remove um parente cadastrado pelo seu ID.
 
**Headers**
 
| Chave | Valor |
|-------|-------|
| Content-Type | application/json |
 
**Parâmetro de Rota**
 
| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `id` | `integer` | ID do parente a ser removido |
 
**Body**
 
Não aplicável.
 
**Respostas**
 
**200 — Removido com sucesso**
 
```json
"parente 1 excluido com sucesso!"
```
 
**500 — Parente não encontrado**
 
```json
{
  "detail": "O parente informado não existe."
}
```
 
---
 
## 3. Implementação no Postman
 
**Endpoint Testado**
 
```http
DELETE http://localhost:8000/parente/deletar/{id}
```
 
**Autenticação**
 
Não aplicável.
 
---
 
**Caso de Teste 01 — Remover parente com ID válido**
 
```http
DELETE http://localhost:8000/parente/deletar/1
```
 
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
 
pm.test("Mensagem de sucesso retornada", function () {
    const text = pm.response.text();
    pm.expect(text).to.include("excluido com sucesso");
});
```
 
---
 
**Caso de Teste 02 — Remover parente com ID inexistente**
 
```http
DELETE http://localhost:8000/parente/deletar/999
```
 
```javascript
pm.test("Status code deve ser 500", function () {
    pm.response.to.have.status(500);
});
```
 
---
 
## 4. Relatório de Teste
 
**Endpoint testado**
 
```http
DELETE http://localhost:8000/parente/deletar/{id}
```
 
**Ambiente de testes**
 
| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:8000 |
| Data de execução | 01/06/2026 |
 
---
 
**CT01 — Remover parente com ID válido**
 
Resultado esperado: 200 — Removido com sucesso
 
Resultado obtido: 200 — Removido com sucesso
 
Status: **Aprovado**
 
```json
"parente 1 excluido com sucesso!"
```
 
---
 
**CT02 — Remover parente com ID inexistente**
 
Resultado esperado: 500 — Parente não encontrado
 
Resultado obtido: 500 — Parente não encontrado
 
Status: **Aprovado**
 
```json
{
  "detail": "O parente informado não existe."
}
```
 
---
 
**Resumo dos Resultados**
 
| Total de Testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 2 | 2 | 0 |

## Modelagem
 
| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Funcionalidade ausente | Não há botão ou fluxo de remoção de idoso na interface | Funcionalidade não disponível na interface atual |
 
---
 
### CT01 — PARTIÇÃO P1: FUNCIONALIDADE AUSENTE NA INTERFACE
 
**Ação**
 
Usuário navega pelas telas disponíveis (`/`, `/login`, `/tela-principal`) em busca de opção para remover um idoso.
 
**Resultado Esperado**
 
Nenhum botão ou fluxo de exclusão de idoso é exibido.
 
**Resultado Obtido**
 
Confirmado: nenhuma das telas implementadas expõe a funcionalidade de remoção de idoso.
 
**Status:** Não aplicável — funcionalidade não implementada no frontend 
 
---
 
# PARTE II — REMOVER PARENTE (FAMILIAR)
 
## Tela Identificada
 
| Tela | Rota | Componente |
|------|------|------------|
| Tela Principal | `/tela-principal` | `TelaPrincipal.jsx` |
 
## Modelagem
 
| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Confirmar remoção | Usuário clica no lixo e confirma o diálogo | Familiar removido da lista |
| P2 | Cancelar remoção | Usuário clica no lixo e cancela o diálogo | Familiar mantido na lista |
| P3 | Remoção do único familiar | Lista fica vazia após exclusão | Lista de membros ocultada automaticamente |
| P4 | Botão de remoção ausente sem lista aberta | Usuário não abriu a lista de membros | Botão "🗑️" não visível |
 
---
 
### CT01 — PARTIÇÃO P1: CONFIRMAR REMOÇÃO DE FAMILIAR
 
**Pré-condição**
 
Lista de membros visível com ao menos dois familiares cadastrados (ex: Pedro, Maria, João).
 
**Ação**
 
1. Usuário clica em qualquer dia do calendário para abrir o modal.
2. Clica no botão parente para exibir a lista de membros.
3. Clica no lixo ao lado do membro "João".
4. Confirma no diálogo: `"Deseja realmente remover João da lista de familiares?"`.
**Resultado Esperado**
 
João é removido da lista. Os demais membros (Pedro e Maria) permanecem exibidos.
 
**Resultado Obtido**
 
Familiar removido corretamente. Lista atualizada sem João.
 
**Status:** Aprovado
 
---
 
### CT02 — PARTIÇÃO P2: CANCELAR REMOÇÃO DE FAMILIAR
 
**Pré-condição**
 
Lista de membros visível com familiares cadastrados.
 
**Ação**
 
1. Usuário clica no lixo ao lado do membro "Maria".
2. Cancela no diálogo de confirmação.
**Resultado Esperado**
 
Maria permanece na lista sem alterações.
 
**Resultado Obtido**
 
Lista mantida sem alterações após cancelamento.
 
**Status:** Aprovado
 
---
 
### CT03 — PARTIÇÃO P3: REMOÇÃO DO ÚNICO FAMILIAR
 
**Pré-condição**
 
Lista de membros com apenas um familiar cadastrado.
 
**Ação**
 
1. Usuário clica em lixo o único familiar da lista.
2. Confirma no diálogo de remoção.
**Resultado Esperado**
 
Familiar removido. A lista de membros é ocultada automaticamente, pois não há mais registros.
 
**Resultado Obtido**
 
Familiar removido e lista ocultada corretamente.
 
**Status:** Aprovado
 
---
 
### CT04 — PARTIÇÃO P4: BOTÃO DE REMOÇÃO NÃO VISÍVEL SEM LISTA ABERTA
 
**Pré-condição**
 
Modal do dia aberto, lista de membros não exibida (botão parente ainda não clicado).
 
**Ação**
 
Usuário visualiza o modal sem abrir a lista de familiares.
 
**Resultado Esperado**
 
Botão lixo não está visível, pois a lista de membros está oculta.
 
**Resultado Obtido**
 
Botão de remoção não exibido enquanto a lista estiver fechada.
 
**Status:** Aprovado 
 
---
 
## Relatório de Teste
 
**Ambiente de testes**
 
| Item | Valor |
|------|-------|
| Ferramenta | Navegador (inspeção manual) |
| Framework | React + Vite |
| Ambiente | Local (localhost) |
| Data de execução | 01/06/2026 |
 
---
 
**CT01 — Confirmar remoção de familiar**
 
Resultado esperado: Familiar removido da lista
 
Resultado obtido: Familiar removido da lista
 
Status: **Aprovado**
 
---
 
**CT02 — Cancelar remoção de familiar**
 
Resultado esperado: Familiar mantido na lista
 
Resultado obtido: Familiar mantido na lista
 
Status: **Aprovado**
 
---
 
**CT03 — Remoção do único familiar**
 
Resultado esperado: Lista ocultada automaticamente
 
Resultado obtido: Lista ocultada corretamente
 
Status: **Aprovado**
 
---
 
**CT04 — Botão de remoção não visível sem lista aberta**
 
Resultado esperado: Botão lixo não exibido
 
Resultado obtido: Botão não exibido
 
Status: **Aprovado**
 
---
 
**Resumo dos Resultados**
 
| Tela | Total de Testes | Aprovados | Não Aplicável |
|------|----------------|-----------|---------------|
| Remover Idoso | 1 | 0 | 1 |
| Remover Parente (Tela Principal) | 4 | 4 | 0 |
| **Total** | **5** | **4** | **1** |