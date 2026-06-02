# Modelagem de Teste de API — Exclusão de Remédio

## Endpoint

DELETE /remedio/deletar/{id}

## Técnica Utilizada

Particionamento de Equivalência

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|---------|----------|------------|-------------------|
| P1 | ID inexistente | Remédio não cadastrado | Erro informando que o remédio não existe |
| P2 | ID válido | Remédio cadastrado | Remédio excluído com sucesso |

## Casos de Teste

### CT01 — ID inexistente

Requisição:

DELETE /remedio/deletar/2![alt](url)

Resultado esperado:

Erro informando que o remédio não existe.

### CT02 — ID válido

Requisição:

DELETE /remedio/deletar/1

Resultado esperado:

"remedio 1 excluido com sucesso!"![alt](url)
<img width="1920" height="1080" alt="teste 2 1" src="https://github.com/user-attachments/assets/e35ae276-91a1-4b2e-a6df-354c8e36a52e" />
<img width="1920" height="1080" alt="teste 1" src="https://github.com/user-attachments/assets/c7a53421-663e-4f0d-8c22-64f8ad6d79e6" />
<img width="1920" height="1080" alt="teste 2" src="https://github.com/user-attachments/assets/adf69721-8c35-4c2f-b474-062d9b4a4fb6" />