# 1 - Identificação dos Atributos

## Adequação Funcional

### Justificativa
Esse atributo foi selecionado, pois é de extrema importância para o projeto garantir que todas as funcionalidades definidas no processo de levantamento de requisitos estejam em pleno funcionamento. Entre essas funcionalidades estão o cadastro de idosos, registro de consultas e cadastro de parentes, entre outras.

### Meta Quantitativa
- Implementar pelo menos 90% das funcionalidades previstas nos requisitos do sistema.
- Obter aprovação em pelo menos 90% dos testes funcionais executados.

---

## Usabilidade

### Justificativa
Esse atributo foi escolhido porque o sistema deve ser simples e intuitivo, permitindo que os usuários consigam realizar as ações de forma fácil e rápida, sem necessidade de treinamento complexo.

### Meta Quantitativa
- As principais funcionalidades devem ser concluídas em até 4 cliques ou etapas.
- Mensagens de erro devem ser claras e compreensíveis.
- Interface deve manter padrão visual consistente.
- O usuário deve corrigir erros em no máximo 2 ações.

---

## Eficiência de Desempenho

### Justificativa
Esse atributo foi selecionado para garantir que o sistema tenha bom desempenho, evitando lentidão e proporcionando experiência fluida ao usuário.

### Meta Quantitativa
- Tempo de resposta: até 2 segundos.
- Carregamento de páginas principais: até 3 segundos.
- Uso de CPU e memória abaixo de 70%.

---

# 2 - Validação do Índice

## Adequação Funcional

### Métricas
- Percentual de funcionalidades implementadas.
- Percentual de testes funcionais aprovados.

### Ferramentas
- Postman (testes de API)
- Robot Framework (testes automatizados)
- Selenium (testes de interface)

### Exemplo de validação
Caso de teste: Cadastro de idoso  
Resultado esperado: Cadastro realizado com sucesso  
Resultado obtido: Status 200 OK  
Status: APROVADO  

---

## Usabilidade

### Métricas

Time on Task: tempo médio para concluir uma tarefa.  
Número de cliques: quantidade de interações necessárias.

Exemplo: 2 a 4 cliques por tarefa em sistemas eficientes.

### Ferramentas
Selenium com Python.

### Exemplo (Selenium Python)

import time
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()

cliques = 0
inicio = time.time()

driver.find_element(By.ID, "botaoLogin").click()
cliques += 1

driver.find_element(By.ID, "menu").click()
cliques += 1

driver.find_element(By.ID, "cadastroIdoso").click()
cliques += 1

fim = time.time()

print("Total de cliques:", cliques)
print("Tempo total:", fim - inicio)

driver.quit()

---

## Eficiência de Desempenho

### Métricas
- Tempo de resposta
- Tempo de carregamento de página
- Consumo de CPU e memória

### Ferramentas
- JMeter
- Postman
- Chrome DevTools

### Exemplo (Selenium Python)

import time
from selenium import webdriver

driver = webdriver.Chrome()

inicio = time.time()

driver.get("http://sistema/cadastro-idoso")

fim = time.time()

print("Tempo de carregamento:", fim - inicio)

driver.quit()
