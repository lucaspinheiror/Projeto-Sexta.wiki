# Tabela FMEA

| Funcionalidade | Modo de falha | Efeito de falha | Causa de falha | S | O | D | NPR | Ações recomendadas |
| ---------------- | ------------- | --------------- | -------------- | - | - | - | --- | -------------------|
| Adicionar uma tarefa | O sistema não salva a tarefa adicionada | Usuário perde o prazo do remédio ou da consulta | Falta de visualização | 8 | 4 | 4 | 128 | Ter visualização imediata ou confirmação da tarefa adicionada |
| Excluir uma tarefa | Erro ao excluir uma tarefa | A tarefa antiga continua aparecendo | Falha na atualização pelo id da tarefa | 8 | 2 | 4 | 96 | Criar testes manuais simples para garantir que o id correto está sendo enviado ao back-end | 
| Editar uma tarefa | O sistema permanece com dados inalterados | O idoso toma medicação errada ou é levado a uma consulta desnecessária | Falha na atualização pelo id da tarefa | 6 | 4 | 4 | 48| Criar testes manuais simples para garantir que o id correto está sendo enviado ao back-end | 
| Autenticação | Permitir login com dados inválidos | O usuário não consegue acessar as tarefas | Falta de verificação de dados existentes | 8 | 4 | 4 | 128 | Adicionar verificação de dados já cadastrados |
| Cadastro | Cadastro duplicado do mesmo idoso | Inconsistência nos dados | Falta de checagem de o usuário existe no banco de dados | 6 | 4 | 4 | 96 | Verificar se os dados existem no banco de dados | 
| Visualização de tarefas | Tela de listagem de tarefas ou familiares fica vazia | Familiares não sabem as tarefas existentes | Falha no carregamento dos dados do banco ou erro de sintaxe no front-end | 6 | 4 | 4 | 96 | Tratar o retorno do back-end para exibir uma mensagem amigável | 

# Matriz FMEA

## Ocorrência

| Classificação | Probabilidade | 
| ------------- | ------------- |  
| 10 | Alta |
| 8 | Média |
| 6 | Pequena |
| 4 | Muito pequena | 
| 2 | Improvável |

## Severidade 

| Classificação | Critério | 
| ------------- | ------------- |  
| 10 | Severidade muito alta|
| 8 | Severidade alta |
| 6 | Severidade moderada |
| 4 | Severidade baixa | 
| 2 | Efeito não detectável no sistema |

## Detecção

| Classificação | Probabilidade de detecção | 
| ------------- | ------------- |  
| 8 | Incapaz |
| 6 | Improvável |
| 4 | Provável | 
| 1 | Controlado |