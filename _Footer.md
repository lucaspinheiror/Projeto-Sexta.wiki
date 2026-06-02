# Modelagem de Teste de Interface – Projeto OldWay

## Informações Gerais

**Projeto:** OldWay  
**Ferramenta de Automação:** Robot Framework + SeleniumLibrary  
**Técnica de Teste Aplicada:** Particionamento de Equivalência

## Objetivo

Validar o comportamento da interface do usuário das funcionalidades principais do sistema OldWay, garantindo que as telas respondam corretamente a entradas válidas e inválidas.

---

# Tela 1 – Cadastro de Idoso

## Campos da Tela

- Nome
- Idade
- Altura
- Peso
- Senha

## Classes de Equivalência

| Campo | Classe Válida | Classe Inválida |
|---------|---------|---------|
| Nome | Texto preenchido | Campo vazio |
| Idade | Número maior que 0 | Zero ou negativo |
| Altura | Número maior que 0 | Zero ou negativo |
| Peso | Número maior que 0 | Zero ou negativo |
| Senha | Texto preenchido | Campo vazio |

## Casos de Teste

| ID | Cenário | Entrada | Resultado Esperado |
|----|----------|----------|-------------------|
| CT01 | Cadastro válido | Todos os campos válidos | Usuário cadastrado |
| CT02 | Nome vazio | Nome em branco | Mensagem de erro |
| CT03 | Idade inválida | -1 | Mensagem de erro |
| CT04 | Altura inválida | 0 | Mensagem de erro |
| CT05 | Peso inválido | 0 | Mensagem de erro |
| CT06 | Senha vazia | Campo vazio | Mensagem de erro |
| CT07 | Acessar Login | Clique em "Já é cadastrado?" | Redirecionar para Login |

---

# Tela 2 – Login

## Campos da Tela

- Nome
- Senha

## Classes de Equivalência

| Campo | Classe Válida | Classe Inválida |
|---------|---------|---------|
| Nome | Usuário cadastrado | Campo vazio |
| Senha | Senha correta | Campo vazio |

## Casos de Teste

| ID | Cenário | Entrada | Resultado Esperado |
|----|----------|----------|-------------------|
| CT08 | Login válido | Nome e senha corretos | Acesso permitido |
| CT09 | Nome vazio | Campo vazio | Mensagem de erro |
| CT10 | Senha vazia | Campo vazio | Mensagem de erro |
| CT11 | Ambos vazios | Campos vazios | Mensagem de erro |
| CT12 | Voltar ao cadastro | Clique em "Não é cadastrado?" | Redirecionar para Cadastro |

---

# Tela 3 – Cadastro Familiar

## Campos da Tela

- Nome
- Idade
- Parentesco
- Telefone
- Senha

## Classes de Equivalência

| Campo | Classe Válida | Classe Inválida |
|---------|---------|---------|
| Nome | Texto preenchido | Campo vazio |
| Idade | Número positivo | Zero ou negativo |
| Parentesco | Texto preenchido | Campo vazio |
| Telefone | Número válido | Campo vazio |
| Senha | Texto preenchido | Campo vazio |

## Casos de Teste

| ID | Cenário | Entrada | Resultado Esperado |
|----|----------|----------|-------------------|
| CT13 | Cadastro válido | Dados corretos | Familiar cadastrado |
| CT14 | Nome vazio | Campo vazio | Mensagem de erro |
| CT15 | Telefone vazio | Campo vazio | Mensagem de erro |
| CT16 | Parentesco vazio | Campo vazio | Mensagem de erro |
| CT17 | Senha vazia | Campo vazio | Mensagem de erro |

---

# Tela 4 – Tela Principal

## Funcionalidades Testadas

### Calendário

| ID | Cenário | Resultado Esperado |
|----|----------|-------------------|
| CT18 | Selecionar data | Data destacada |
| CT19 | Abrir menu de ações | Menu exibido |
| CT20 | Fechar menu | Menu ocultado |

### Consultas Médicas

| ID | Cenário | Resultado Esperado |
|----|----------|-------------------|
| CT21 | Adicionar consulta | Consulta criada |
| CT22 | Editar consulta | Consulta atualizada |
| CT23 | Excluir consulta | Consulta removida |

### Remédios

| ID | Cenário | Resultado Esperado |
|----|----------|-------------------|
| CT24 | Adicionar remédio | Remédio cadastrado |
| CT25 | Editar remédio | Remédio atualizado |
| CT26 | Excluir remédio | Remédio removido |

### Familiares

| ID | Cenário | Resultado Esperado |
|----|----------|-------------------|
| CT27 | Adicionar familiar | Familiar inserido |
| CT28 | Editar familiar | Familiar atualizado |
| CT29 | Excluir familiar | Familiar removido |
| CT30 | Listar familiares | Lista exibida |

---

# Exemplos de Automação com Robot Framework

## CT01 – Cadastro de Idoso

```robot
*** Settings ***
Library    SeleniumLibrary

*** Test Cases ***
Cadastro De Idoso
    Open Browser    http://localhost:5173    chrome

    Input Text    id=nome-idoso      João Silva
    Input Text    id=idade-idoso     70
    Input Text    id=altura-idoso    170
    Input Text    id=peso-idoso      75
    Input Text    id=senha-idoso     123456

    Click Button    Cadastrar

    Location Should Contain    tela-principal

    Close Browser

---

## CT02 – Login de Idoso

*** Test Cases ***
Ir Para Login
    Open Browser    http://localhost:5173    chrome

    Click Element    xpath=//*[contains(text(),'Já é cadastrado?')]

    Location Should Contain    login

    Close Browser

*** Test Cases ***
Login Usuario
    Open Browser    http://localhost:5173/login    chrome

    Input Text    id=Nome     João
    Input Text    id=Senha    123456

    Click Button    Login

    Location Should Contain    tela-principal

    Close Browser

*** Test Cases ***
Voltar Cadastro
    Open Browser    http://localhost:5173/login    chrome

    Click Element    xpath=//*[contains(text(),'Não é cadastrado?')]

    Location Should Be    http://localhost:5173/

    Close Browser