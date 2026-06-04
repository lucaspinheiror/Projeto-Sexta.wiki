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

# Rascunho

### Eficiência de desempenho

- **Comportamento de tempo:** Deve-se garantir que o sistema tenha um tempo de resposta curto, pois assim não prejudica a experiência do usuário.
- **Utilização de recursos:** O sistema não deve utilizar recursos de hardware ou software elevados para permitir o uso com configurações mínimas.
- **Capacidade:** N/A

### Compatibilidade

- **Co-existência:** N/A
- **Interoperabilidade :** N/A

### Capacidade de interação

- **Apropriada reconhecimento:** A interface deve ser clara para que o usuário possa identificar se o uso do sistema é adequado às suas necessidades.
- **Learnability:** As funcionalidades devem ser fáceis de manejar para que os usuários aprendam rápido a identificação da sua necessidade atual.
- **Operabilidades:** N/A
- **Proteção contra erros do usuário:** O sistema deve garantir que o usuário não cometa erros com mensagens claras e informações necessárias para um processo, como a inclusão de uma tarefa, pois isso gera desconfiança no uso do produto.
- **Envolvimento do usuário:** A interface deve ser intuitiva e de fácil uso com mensagens e interações claras para haja a maior interação necessária possível no produto.
- **Inclusividade:** O sistema deve ser implementado com inclusividade para permitir que uma gama maior de pessoas com origens e ideias diferentes possam utilizar.
- **Assistência ao usuário:** O produto, se possível, deve ser capaz de se adaptar a diferentes tipos de pessoas com características únicas, para que tenha um alcance maior de usuários.
- **Autodescritividade :** O sistema deve possuir informações o suficiente para permitir os usuários usufruir de seus recursos sem busca de informações externa e interações excessivas.

### Confiabilidade

- **Inutilidade:** Não deve ser apresentados falhas durante a execução de uma funcionalidade para não comprometer a experiência e confiança do usuário.
- **Disponibilidade:** O sistema deve garantir que seus recursos estejam disponíveis sempre que necessário para garantir o uso contínuo sem interrupções.
- **Tolerância a falhas:** N/A
- **Recuperabilidade:** N/A

### Segurança

- **Confidencialidade:** N/A
- **Integridade:** N/A
- **Não-repúdio**: N/A
- **Prestação de Contas:** N/A 
- **Autenticidade:** N/A
- **Resistência:** N/A





  