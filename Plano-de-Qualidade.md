# 1 -  Identificação dos atributos 
## Adequação Funcional

#### Justificativa

Esse atributo foi selecionado, pois e de extrema importancia para o projeto garantir toda as funcionalidades que foram definidas em seu processo de levantamento de requisito estejam em pleno funcionamento. Alguns exemplos de funcionalidades que devem estar em pleno funcionamento, seriam cadastro de idosos, registro de consultas, cadastro de parentes, etc. 

#### Meta Quantitativa

* Implementar pelo menos 90% das funcionalidades previstas nos requisitos do sistema.
* Obter aprovação em pelo menos 90% dos testes funcionais executados.

## Usabilidade

Foi escolhido esse atributo, pois o sistema deve ser simples e intuitivo para que os parentes consigam realizar as ações no sistema de maneira fácil, e simples.

#### Meta Quantitativa

As principais funcionalidades do sistema deverão ser concluídas em até 4 cliques ou etapas pelo usuário.
Os campos obrigatórios exibem mensagens de erro compreensíveis.
Todos os formulários utilizam o mesmo padrão de botões, cores e validações.
O usuário deve conseguir corrigir erros de preenchimento em no máximo 2 ações.


## Eficiência de Desempenho

#### Justificativa

Esse atributo foi selecionado pois é importante para o projeto garantir que o sistema tenha um bom desempenho durante seu uso, evitando lentidão e garantindo uma experiência fluida para os usuários. Como o sistema será utilizado para o gerenciamento de informações de idosos, é essencial que as páginas carreguem rapidamente e que as requisições sejam respondidas em um tempo adequado.

#### Meta Quantitativa

* O tempo de resposta das requisições do sistema deve ser de até 2 segundos em condições normais de uso.
* As páginas principais do sistema devem carregar em até 3 segundos.
* O sistema deve manter o consumo de recursos (CPU e memória) em níveis aceitáveis, sem ultrapassar 70% durante o uso normal.



# 2 - VALIDAÇÃO DO INDICIE 
## Adequação Funcional
### Métricas

Será utilizado o percentual de funcionalidades em funcionamento em relação ao total de funcionalidades definidas para o sistema. Como também, será utilizado o percentual de testes executados com sucesso com base nos casos de teste definidos pelo time.

### Ferramentas

As ferramentas utilizadas serão Postman, Robot Framework e Selenium para realizar a validação e os testes das funcionalidades do sistema.

## Usabilidade
### Métricas

####Time on Task
Medir o tempo médio que o usuário leva para completar uma tarefa no sistema.

#### Número de cliques / etapas

Medir a quantidade de cliques ou etapas necessárias para que o usuário consiga completar uma tarefa no sistema.

Exemplo:
Sistema considerado bom permite que o usuário realize ações principais, como cadastro de idoso ou consulta, em aproximadamente 2 a 3 cliques. Já sistemas mais complexos podem exigir entre 6 a 10 cliques para a mesma tarefa, o que reduz a usabilidade.

### Ferramentas

O teste dessas métricas será realizado utilizando o Selenium, simulando a interação de um usuário real com o sistema. A ferramenta será utilizada para automatizar o fluxo das principais funcionalidades, como cadastro de idosos e consultas.

Para medir o Time on Task, será registrado o tempo de início e fim da execução de cada tarefa automatizada no Selenium, permitindo calcular o tempo total gasto pelo usuário para concluir a ação.

Além disso, será contabilizado o número de cliques e interações realizadas durante o fluxo da tarefa, considerando cada ação executada pelo Selenium na interface, como cliques em botões, preenchimento de campos e navegação entre telas.
`int cliques = 0;

driver.findElement(By.id("botaoLogin")).click();
cliques++;

driver.findElement(By.id("menu")).click();
cliques++;

System.out.println("Total de cliques: " + cliques);`

Dessa forma, será possível avaliar a eficiência da usabilidade do sistema com base no tempo necessário e no esforço (número de interações) para concluir as tarefas principais.

`long inicio = System.currentTimeMillis();` -> `long fim = System.currentTimeMillis();`


### Eficiência de desempenho


