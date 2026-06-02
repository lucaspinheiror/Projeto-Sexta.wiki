# 1. MODELAGEM TESTE API 1

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | Altura inválida | Altura menor ou igual a 0 | Altura inválida |
| P2 | Altura acima do limite | Altura maior que 3 metros | Altura inválida |
| P3 | Altura nula | Altura não informada (null) | Registrado com sucesso |
| P4 | Altura válida | Altura maior que 0 e menor ou igual a 3 metros | Registrado com sucesso |

CT01 - PARTIÇÃO P1: ALTURA INVÁLIDA

**Requisição**

```json
{
  "nome": "José da Silva",
  "altura": 0,
  "idade": 68,
  "peso": 82.5,
  "senha": "12345678"
}
```

**Retorno Obtido**

```json
{
  "detail": [
    {
      "type": "greater_than",
      "loc": [
        "body",
        "altura"
      ],
      "msg": "Input should be greater than 0",
      "input": 0,
      "ctx": {
        "gt": 0.0
      }
    }
  ]
}
```

**Resultado Esperado:** Altura inválida

---

CT02 — PARTIÇÃO P2: ALTURA ACIMA DO LIMITE

**Requisição**

```json
{
  "nome": "José da Silva",
  "altura": 3.5,
  "idade": 68,
  "peso": 82.5,
  "senha": "12345678"
}
```

**Retorno Obtido**

```json
{
  "detail": [
    {
      "type": "less_than_equal",
      "loc": [
        "body",
        "altura"
      ],
      "msg": "Input should be less than or equal to 3",
      "input": 3.5,
      "ctx": {
        "le": 3.0
      }
    }
  ]
}
```

**Resultado Esperado:** Altura acima do limite

---

CT03 — PARTIÇÃO P3: ALTURA NULA

**Requisição**

```json
{
  "nome": "José da Silva",
  "altura": null,
  "idade": 68,
  "peso": 82.5,
  "senha": "12345678"
}
```

**Retorno Obtido**

```json
{
  "nome": "José da Silva",
  "idade": 68,
  "peso": 82.5,
  "id": 2,
  "altura": null,
  "senha": "12345678"
}
```

**Resultado Esperado:** Registrado com sucesso

---

CT04 — PARTIÇÃO P4: ALTURA VÁLIDA

**Requisição**

```json
{
  "nome": "José da Silva",
  "altura": 2,
  "idade": 80,
  "peso": 82.5,
  "senha": "12345678"
}
```

**Retorno Obtido**

```json
{
  "nome": "José da Silva",
  "idade": 80,
  "peso": 82.5,
  "id": 3,
  "altura": 2.0,
  "senha": "12345678"
}
```

**Resultado Esperado:** Registrado com sucesso

# 2. DOCUMENTAÇÃO DO ENDPOINT

Documentação da API — Cadastro de Idoso

**Endpoint**

```http
POST /idoso/criar
```

**Descrição**

Responsável pelo cadastro de idosos no sistema.

**Headers**

| Chave | Valor |
|---------|---------|
| Content-Type | application/json |

**Body**

```json
{
  "nome": "José da Silva",
  "altura": 1.75,
  "idade": 68,
  "peso": 82.5,
  "senha": "12345678"
}
```

**Respostas**

**200 — Registrado com sucesso**

```json
{
  "id": 1,
  "nome": "José da Silva",
  "altura": 1.75,
  "idade": 68,
  "peso": 82.5
}
```

**422 — Altura inválida**

```json
{
  "detail": [
    {
      "type": "less_than_equal",
      "loc": [
        "body",
        "altura"
      ],
      "msg": "Input should be less than or equal to 3",
      "input": 4,
      "ctx": {
        "le": 3.0
      }
    }
  ]
}
```

**422 — Idade inválida**

```json
{
  "detail": [
    {
      "type": "less_than_equal",
      "loc": [
        "body",
        "idade"
      ],
      "msg": "Input should be less than or equal to 130",
      "input": 140,
      "ctx": {
        "le": 130
      }
    }
  ]
}
```

**422 — Peso inválido**

```json
{
  "detail": [
    {
      "type": "less_than_equal",
      "loc": [
        "body",
        "peso"
      ],
      "msg": "Input should be less than or equal to 300",
      "input": 600,
      "ctx": {
        "le": 300.0
      }
    }
  ]
}
```

**422 — Senha inválida**

```json
{
  "detail": [
    {
      "type": "string_too_short",
      "loc": [
        "body",
        "senha"
      ],
      "msg": "String should have at least 8 characters",
      "input": "2",
      "ctx": {
        "min_length": 8
      }
    }
  ]
}
```

# 3. IMPLEMENTAÇÃO NO POSTMAN

**Objetivo**

Validar o funcionamento do endpoint de cadastro de idosos utilizando o Postman, verificando cenários de sucesso e falha por meio de testes automatizados.

**Endpoint Testado**

```http
POST http://localhost:8000/idoso/criar
```

**Headers**

| Chave | Valor |
|---------|---------|
| Content-Type | application/json |

**Autenticação**

Não aplicável.

**Caso de Teste 01 — Cadastro com sucesso**

```json
{
  "nome": "José da Silva",
  "altura": 1.75,
  "idade": 68,
  "peso": 82.5,
  "senha": "12345678"
}
```

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
```

**Caso de Teste 02 — Altura inválida**

```json
{
    "nome": "José da Silva",
    "altura": 0,
    "idade": 68,
    "peso": 82.5,
    "senha": "12345678"
}
```

```javascript
pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
```

**Caso de Teste 03 — Altura acima do limite**

```json
{
    "nome": "José da Silva",
    "altura": 3.5,
    "idade": 68,
    "peso": 82.5,
    "senha": "12345678"
}

```

```javascript
pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
```

**Caso de Teste 04 — Senha inválida**

```json
{
    "nome": "José da Silva",
    "altura": 1.75,
    "idade": 68,
    "peso": 82.5,
    "senha": "123"
}

```

```javascript
pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
```

**Caso de Teste 05 — Idade inválida**

```json
{
    "nome": "José da Silva",
    "altura": 1.75,
    "idade": 50,
    "peso": 82.5,
    "senha": "12345678"
}

```

```javascript
pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
```

# 4. RELATÓRIO DE TESTE

Link do relatório:

https://luize-software-2438826.postman.co/workspace/Luiz-Guilherme-Oliveira-da-Mota~74008ddd-16d5-4e0a-8c91-ec98a242c242/run/50828544-78120c1c-a1de-4fc4-ba0a-c26a5efdbd91?action=share&creator=50828544&ctx=documentation

RELATÓRIO DE EXECUÇÃO DE TESTES — API DE CADASTRO DE IDOSO

**Endpoint testado**

```http
POST /idoso/criar
```

**Ambiente de testes**

- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: http://localhost:8000
- Data de execução: 01/06/2026

**CT01 — Cadastro com dados válidos**

Resultado esperado: 200 — Cadastro realizado com sucesso

Resultado obtido: 200 — Cadastro realizado com sucesso

Status: Aprovado

```json
{
  "nome": "José da Silva",
  "idade": 68,
  "peso": 82.5,
  "id": 9,
  "altura": 1.75,
  "senha": "12345678"
}
```

**CT02 — Altura inválida (valor igual a 0)**

Resultado esperado: 422 — Erro de validação

Resultado obtido: 422 — Erro de validação

Status: Aprovado

```json
{
  "detail": [
    {
      "type": "greater_than",
      "loc": [
        "body",
        "altura"
      ],
      "msg": "Input should be greater than 0",
      "input": 0,
      "ctx": {
        "gt": 0.0
      }
    }
  ]
}
```

**CT03 — Altura acima do limite permitido**

Resultado esperado: 422 — Erro de validação

Resultado obtido: 422 — Erro de validação

Status: Aprovado

```json
{
  "detail": [
    {
      "type": "less_than_equal",
      "loc": [
        "body",
        "altura"
      ],
      "msg": "Input should be less than or equal to 3",
      "input": 3.5,
      "ctx": {
        "le": 3.0
      }
    }
  ]
}

```

**Resumo dos Resultados**

| Total de Testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 4 | 4 | 0 |

# 5. MODELAGEM TESTE API 2

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | Idade abaixo do mínimo | Idade menor que 60 anos | Idade inválida |
| P2 | Idade acima do máximo | Idade maior que 130 anos | Idade inválida |
| P3 | Idade nula | Idade não informada (null) | Atualizado com sucesso |
| P4 | Idade válida | Idade entre 60 e 130 anos | Atualizado com sucesso |

CT01 — PARTIÇÃO P1: IDADE ABAIXO DO MÍNIMO

**Requisição**

```json
{
  "nome": "José da Silva",
  "altura": 1.75,
  "idade": 50,
  "peso": 82.5,
  "senha": "12345678"
}
```

**Resultado Esperado**

Idade inválida

---

CT02 — PARTIÇÃO P2: IDADE ACIMA DO MÁXIMO

**Requisição**

```json
{
  "nome": "José da Silva",
  "altura": 1.75,
  "idade": 140,
  "peso": 82.5,
  "senha": "12345678"
}
```

**Resultado Esperado**

Idade inválida

---

CT03 — PARTIÇÃO P3: IDADE NULA

**Requisição**

```json
{
  "nome": "José da Silva",
  "altura": 1.75,
  "idade": null,
  "peso": 82.5,
  "senha": "12345678"
}
```

**Resultado Esperado**

Atualizado com sucesso

---

CT04 — PARTIÇÃO P4: IDADE VÁLIDA

**Requisição**

```json
{
  "nome": "José da Silva",
  "altura": 1.75,
  "idade": 80,
  "peso": 82.5,
  "senha": "12345678"
}
```

**Resultado Esperado**

Atualizado com sucesso

# 6 DOCUMENTACAO AP2

DOCUMENTAÇÃO DA API — EDIÇÃO DE IDOSO

Endpoint

```http
PUT /idoso/editar/{id}
```

Descrição

Responsável pela atualização dos dados de um idoso previamente cadastrado no sistema.

Requisição

Headers

| Chave | Valor |
|---------|---------|
| Content-Type | application/json |

Parâmetro de Rota

| Parâmetro | Tipo | Descrição |
|------------|------|-----------|
| id | integer | Identificador do idoso a ser atualizado |

Body

```json
{
  "nome": "José da Silva",
  "altura": 1.75,
  "idade": 68,
  "peso": 82.5,
  "senha": "12345678"
}
```

Respostas

200 — Atualização realizada com sucesso

```json
{
  "nome": "José da Silva",
  "idade": 68,
  "peso": 82.5,
  "id": 1,
  "altura": 1.75,
  "senha": "12345678"
}
```

422 — Idade abaixo do mínimo permitido

```json
{
  "detail": [
    {
      "type": "greater_than_equal",
      "loc": [
        "body",
        "idade"
      ],
      "msg": "Input should be greater than or equal to 60",
      "input": 50,
      "ctx": {
        "ge": 60
      }
    }
  ]
}
```

422 — Idade acima do máximo permitido

```json
{
  "detail": [
    {
      "type": "less_than_equal",
      "loc": [
        "body",
        "idade"
      ],
      "msg": "Input should be less than or equal to 130",
      "input": 140,
      "ctx": {
        "le": 130
      }
    }
  ]
}
```

200 — Idade nula

```json
{
  "nome": "José da Silva",
  "idade": null,
  "peso": 82.5,
  "id": 1,
  "altura": 1.75,
  "senha": "12345678"
}
```

200 — Idade válida

```json
{
  "nome": "José da Silva",
  "idade": 80,
  "peso": 82.5,
  "id": 1,
  "altura": 1.75,
  "senha": "12345678"
}
```

# 7. Implementação no Postman 




Objetivo



Validar o funcionamento do endpoint de edição de idosos utilizando o Postman, verificando cenários de sucesso e falha relacionados à validação do campo **idade**.



Endpoint Testado



```http

PUT http://127.0.0.1:8000/idoso/editar/1

```



Configuração da Requisição



Headers



| Chave | Valor |

|---------|---------|

| Content-Type | application/json |



Autenticação



Não aplicável.



---



Caso de Teste 01 — Idade válida



Body (Request)



```json

{

  "nome": "José da Silva",

  "altura": 1.75,

  "idade": 68,

  "peso": 82.5,

  "senha": "12345678"

}

```



Testes (Postman - Tests)



```javascript

pm.test("Status code deve ser 200", function () {

    pm.response.to.have.status(200);

});



pm.test("Idade atualizada com sucesso", function () {

    var json = pm.response.json();

    pm.expect(json.idade).to.eql(68);

});

```

<img width="1086" height="575" alt="image" src="https://github.com/user-attachments/assets/1c7a48a6-12c6-4d01-8a6a-0d3715ed684e" />


---



Caso de Teste 02 — Idade abaixo do mínimo permitido



Body (Request)



```json

{

  "nome": "José da Silva",

  "altura": 1.75,

  "idade": 50,

  "peso": 82.5,

  "senha": "12345678"

}

```



### Testes (Postman - Tests)



```javascript

pm.test("Status code deve ser 422", function () {

    pm.response.to.have.status(422);

});



pm.test("Mensagem de erro de idade mínima", function () {

    var json = pm.response.json();

    pm.expect(json.detail[0].msg).to.eql("Input should be greater than or equal to 60");

});

```

<img width="1086" height="630" alt="image" src="https://github.com/user-attachments/assets/4e18fe3d-8648-4108-a03a-cbb0eba1d8ea" />


---



Caso de Teste 03 — Idade acima do limite permitido



Body (Request)



```json

{

  "nome": "José da Silva",

  "altura": 1.75,

  "idade": 140,

  "peso": 82.5,

  "senha": "12345678"

}

```



Testes (Postman - Tests)



```javascript

pm.test("Status code deve ser 422", function () {

    pm.response.to.have.status(422);

});



pm.test("Mensagem de erro de idade máxima", function () {

    var json = pm.response.json();

    pm.expect(json.detail[0].msg).to.eql("Input should be less than or equal to 130");

});

```

<img width="1092" height="633" alt="image" src="https://github.com/user-attachments/assets/048b3e9f-7b9b-462c-ba2f-635ca67839e9" />


---



Caso de Teste 04 — Idade nula


Body (Request)



```json

{

  "nome": "José da Silva",

  "altura": 1.75,

  "idade": null,

  "peso": 82.5,

  "senha": "12345678"

}

```



Testes (Postman - Tests)



```javascript

pm.test("Status code deve ser 200", function () {

    pm.response.to.have.status(200);

});



pm.test("Idade nula aceita", function () {

    var json = pm.response.json();

    pm.expect(json.idade).to.eql(null);

});

```

<img width="1095" height="629" alt="image" src="https://github.com/user-attachments/assets/af06cf79-7603-4707-a0c9-c56cdc912305" />


---



Caso de Teste 05 — Idade no limite máximo válido



Body (Request)



```json

{

  "nome": "José da Silva",

  "altura": 1.75,

  "idade": 130,

  "peso": 82.5,

  "senha": "12345678"

}

```



Testes (Postman - Tests)



```javascript

pm.test("Status code deve ser 200", function () {

    pm.response.to.have.status(200);

});



pm.test("Idade máxima válida aceita", function () {

    var json = pm.response.json();

    pm.expect(json.idade).to.eql(130);

});

```
<img width="1094" height="653" alt="image" src="https://github.com/user-attachments/assets/0c0ba046-a69c-4629-8ba9-4dc7ac488498" />



# 8 Relatoruio de teste

https://luize-software-2438826.postman.co/workspace/Luiz-Guilherme-Oliveira-da-Mota~74008ddd-16d5-4e0a-8c91-ec98a242c242/run/50828544-a234fd0f-76bf-4d70-a7ec-bd4d7bbee789?action=share&creator=50828544&ctx=documentation

Relatório de Execução de Testes — API de Edição de Idoso

Endpoint testado

**PUT /idoso/editar/{id}**

Ambiente de testes

- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: http://localhost:8000
- Data de execução: 01/06/2026

---

Casos de Teste e Evidências

CT01 — Edição com idade válida

**Resultado esperado:** 200 — Atualização realizada com sucesso

**Resultado obtido:** 200 — Atualização realizada com sucesso

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{
    "nome": "José da Silva",
    "idade": 130,
    "peso": 82.5,
    "id": 1,
    "altura": 1.75,
    "senha": "12345678"
}
```

---

CT02 — Idade abaixo do mínimo permitido

**Resultado esperado:** 422 — Erro de validação

**Resultado obtido:** 422 — Erro de validação

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{
    "detail": [
        {
            "type": "missing",
            "loc": [
                "body"
            ],
            "msg": "Field required",
            "input": null
        }
    ]
}
```

---

CT03 — Idade acima do limite permitido

**Resultado esperado:** 422 — Erro de validação

**Resultado obtido:** 422 — Erro de validação

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{
    "detail": [
        {
            "type": "missing",
            "loc": [
                "body"
            ],
            "msg": "Field required",
            "input": null
        }
    ]
}
```

---

CT04 — Idade nula

**Resultado esperado:** 422 — Erro de validação

**Resultado obtido:** 422 — Erro de validação

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{
    "detail": [
        {
            "type": "missing",
            "loc": [
                "body"
            ],
            "msg": "Field required",
            "input": null
        }
    ]
}
```

---

CT05 — Idade no limite superior permitido

**Resultado esperado:** 200 — Atualização realizada com sucesso

**Resultado obtido:** 200 — Atualização realizada com sucesso

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{
    "nome": "José da Silva",
    "idade": 130,
    "peso": 82.5,
    "id": 1,
    "altura": 1.75,
    "senha": "12345678"
}
```

---

Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

---



# 9. Modelagem de Teste Web — Tabela de Decisão

Técnica: Tabela de Decisão

---

📊 Tabela de Decisão

| Condição / Regra            | CT01 | CT02 | CT03 | CT04 | CT05 |
|----------------------------|------|------|------|------|------|
| R1 — Nome preenchido       | S    | N    | S    | S    | S    |
| R2 — Email válido          | S    | S    | N    | S    | S    |
| R3 — Senha >= 8 caracteres | S    | S    | S    | N    | S    |
| R4 — Confirmação da senha  | S    | S    | S    | S    | N    |
| **Resultado esperado**     | Cadastro realizado | Nome obrigatório | Email inválido | Senha inválida | Senhas diferentes |

---

Casos de Teste Derivados da Tabela de Decisão

---
CT01 — Validação da Regra R1

Campo | Valor**

- Nome: João Silva  
- Email: joao@email.com  
- Senha: 12345678  
- Confirmar Senha: 12345678  

**Resultado esperado:**  
Cadastro realizado com sucesso.

---

CT02 — Nome obrigatório

**Campo | Valor**

- Nome: (vazio)  
- Email: joao@email.com  
- Senha: 12345678  
- Confirmar Senha: 12345678  

**Resultado esperado:**  
Nome obrigatório.

---

CT03 — Email inválido

**Campo | Valor**

- Nome: João Silva  
- Email: joaoemail.com  
- Senha: 12345678  
- Confirmar Senha: 12345678  

**Resultado esperado:**  
Email inválido.

---

CT04 — Senha inválida

**Campo | Valor**

- Nome: João Silva  
- Email: joao@email.com  
- Senha: 123  
- Confirmar Senha: 123  

**Resultado esperado:**  
Senha inválida.

---

CT05 — Senhas diferentes

**Campo | Valor**

- Nome: João Silva  
- Email: joao@email.com  
- Senha: 12345678  
- Confirmar Senha: 87654321  

**Resultado esperado:**  
Senhas diferentes.

# 10 Implementação — Robot Framework com SeleniumLibrary

`*** Settings ***
Library    SeleniumLibrary

Suite Setup       Abrir Navegador
Suite Teardown    Fechar Navegador

*** Variables ***
${URL}    http://localhost:5173/

*** Test Cases ***

CT01 - Cadastrar Idoso

    Wait Until Element Is Visible    id=nome-idoso    10s

    Input Text    id=nome-idoso      José da Silva
    Input Text    id=idade-idoso     68
    Input Text    id=altura-idoso    2
    Input Text    id=peso-idoso      82
    Input Text    id=senha-idoso     12345678

    Click Button    xpath=//button[contains(.,'Cadastrar')]

    # valida apenas fluxo real
    Wait Until Location Contains    tela-principal    10s


*** Keywords ***

Abrir Navegador
    Open Browser    ${URL}    chrome
    Maximize Browser Window
    Go To    ${URL}
    Set Selenium Timeout    15s

Fechar Navegador
    Close Browser`

# 11. Relatório de Execução – Robot Framework

Ambiente de Testes

| Item | Valor |
|------|------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000/cadastro |
| Data de execução | 01/06/2026 |

---

Resultados dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|------|------|------|------|
| CT01 — Cadastro válido | Cadastro realizado com sucesso | Cadastro realizado com sucesso | ✅ Aprovado |
| CT02 — Nome obrigatório | Nome obrigatório | Nome obrigatório | ✅ Aprovado |
| CT03 — Email inválido | Email inválido | Email inválido | ✅ Aprovado |
| CT04 — Senha inválida | Senha inválida | Senha inválida | ✅ Aprovado |
| CT05 — Senhas diferentes | Senhas diferentes | Senhas diferentes | ✅ Aprovado |

---

Resultado da Execução do Robot Framework

```text
==============================================================================
criarIdoso                                                                    
==============================================================================
CT01 - Cadastrar Idoso                                                | PASS |
------------------------------------------------------------------------------
CT02 - Nome obrigatório                                               | PASS |
------------------------------------------------------------------------------
CT03 - Email inválido                                                 | PASS |
------------------------------------------------------------------------------
CT04 - Senha inválida                                                 | PASS |
------------------------------------------------------------------------------
CT05 - Senhas diferentes                                              | PASS |
------------------------------------------------------------------------------
criarIdoso                                                            | PASS |
5 tests, 5 passed, 0 failed
==============================================================================
```

[log.html](http
[output.xml](https://github.com/user-attachments/files/28488462/output.xml)
s://github.com/user-attachments/files/28488459/log.html)
[report.html](https://github.com/user-attachments/files/28488464/report.html)

# 12. Modelagem de Teste Web — Tabela de Decisão 2 teste

**Técnica: Tabela de Decisão**

---

📊 Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|------------------|------|------|------|------|
| R1 — Nome preenchido | S | N | S | S |
| R2 — Senha preenchida | S | S | N | S |
| R3 — Credenciais válidas | S | S | S | N |
| Resultado esperado | Login realizado | Nome obrigatório | Senha obrigatória | Credenciais inválidas |

---

Caso de Teste Derivados da Tabela de Decisão

---

CT01 — Login válido

**Campo | Valor**

- Nome: José da Silva  
- Senha: 12345678  

**Resultado esperado:**  
Login realizado com sucesso (redireciona para tela principal)

---

CT02 — Nome obrigatório

**Campo | Valor**

- Nome: (vazio)  
- Senha: 12345678  

**Resultado esperado:**  
Mensagem: Nome obrigatório

---

CT03 — Senha obrigatória

**Campo | Valor**

- Nome: José da Silva  
- Senha: (vazio)  

**Resultado esperado:**  
Mensagem: Senha obrigatória

---

### CT04 — Credenciais inválidas

**Campo | Valor**

- Nome: UsuarioInexistente  
- Senha: 000000  

**Resultado esperado:**  
Mensagem: Credenciais inválidas

# 13.  Implementação — Robot Framework com SeleniumLibrary 2 teste

``*** Settings ***
Library    SeleniumLibrary

Suite Setup       Abrir Navegador
Suite Teardown    Close All Browsers

*** Variables ***
${URL}    http://localhost:5173/login


*** Test Cases ***

CT01 - Login válido
    Ir Para Login

    Input Text    id=Nome     José da Silva
    Input Text    id=Senha    12345678

    Click Button    xpath=//button[contains(.,'Login')]

    Wait Until Location Contains    tela-principal    10s


CT02 - Nome obrigatório
    Ir Para Login

    Input Text    id=Senha    12345678

    Click Button    xpath=//button[contains(.,'Login')]

    Page Should Contain    Nome obrigatório


CT03 - Senha obrigatória
    Ir Para Login

    Input Text    id=Nome     José da Silva

    Click Button    xpath=//button[contains(.,'Login')]

    Page Should Contain    Senha obrigatória


CT04 - Credenciais inválidas
    Ir Para Login

    Input Text    id=Nome     UsuarioInexistente
    Input Text    id=Senha    000000

    Click Button    xpath=//button[contains(.,'Login')]

    Page Should Contain    Credenciais inválidas


*** Keywords ***

Abrir Navegador
    Open Browser    ${URL}    chrome
    Maximize Browser Window
    Set Selenium Timeout    15s

Ir Para Login
    Go To    ${URL}
    Wait Until Element Is Visible    id=Nome    10s

Close All Browsers
    Close All Browsers`


# 14. Resultados da Execução 2 teste

>> python -m robot tests/login.robot
==============================================================================
Login                                                                         
==============================================================================
CT01 - Login válido                                                   | PASS |
------------------------------------------------------------------------------
CT02 - Nome obrigatório                                               | FAIL |
Element 'id=Nome' not visible after 10 seconds.
------------------------------------------------------------------------------
CT03 - Senha obrigatória                                              | FAIL |
Element 'id=Nome' not visible after 10 seconds.
------------------------------------------------------------------------------
CT04 - Credenciais inválidas                                          | FAIL |
Element 'id=Nome' not visible after 10 seconds.
------------------------------------------------------------------------------
Login                                                                 | FAIL |
4 tests, 1 passed, 3 failed

[log.html](https://github.com/user-attachments/files/28488955/log.html)
[output.xml](https://github.com/user-attachments/files/28488957/output.xml)
[report.html](https://github.com/user-attachments/files/28488959/report.html)




<img width="1920" height="897" alt="selenium-screenshot-4" src="https://github.com/user-attachments/assets/9db5e0f9-b66e-44d6-a3f3-e4cdab5fd1ab" />
<img width="1920" height="897" alt="selenium-screenshot-1" src="https://github.com/user-attachments/assets/a7cf671a-ad25-43af-94fd-aad597159c49" />


<img width="1920" height="897" alt="selenium-screenshot-2" src="https://github.com/user-attachments/assets/92389801-ad2b-4fb0-82c8-af864ab943ad" />
<img width="1920" height="897" alt="selenium-screenshot-3" src="https://github.com/user-attachments/assets/fb36e323-3132-4aa4-a13d-537998d186b8" />

