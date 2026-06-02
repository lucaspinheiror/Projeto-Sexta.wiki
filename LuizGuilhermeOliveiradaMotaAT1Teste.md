# 1. MODELAGEM TESTE API 1 

`<html><body>
<!--StartFragment--><html><head></head><body>
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Altura inválida | Altura menor ou igual a 0 | Altura inválida
P2 | Altura acima do limite | Altura maior que 3 metros | Altura inválida
P3 | Altura nula | Altura não informada (null) | Registrado com sucesso
P4 | Altura válida | Altura maior que 0 e menor ou igual a 3 metros | Registrado com sucesso

</body></html><!--EndFragment-->
</body>
</html>`

* CT01 - PARTIÇÃO P1: ALTURA INVÁLIDA

`{
  "nome": "José da Silva",
  "altura": 0,
  "idade": 68,
  "peso": 82.5,
  "senha": "12345678"
}`

`{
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
}`


Altura inválida

***

* CT02 — Partição P2: Altura acima do limite

`{
  "nome": "José da Silva",
  "altura": 3.5,
  "idade": 68,
  "peso": 82.5,
  "senha": "12345678"
}`
`{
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
}`

Altura acima do limite

***

* CT03 — Partição P3: Altura nula

`{
  "nome": "José da Silva",
  "altura": null,
  "idade": 68,
  "peso": 82.5,
  "senha": "12345678"
}`
`{
    "nome": "José da Silva",
    "idade": 68,
    "peso": 82.5,
    "id": 2,
    "altura": null,
    "senha": "12345678"
}`

Altura nula

***

* CT04 — Partição P4: Altura válida

`{
  "nome": "José da Silva",
  "altura": 2,
  "idade": 80,
  "peso": 82.5,
  "senha": "12345678"
}`

`{
    "nome": "José da Silva",
    "idade": 80,
    "peso": 82.5,
    "id": 3,
    "altura": 2.0,
    "senha": "12345678"
}`

Altura válida


# 2. Documentação endpoint

Documentação da API — Cadastro de Idoso

Endpoint

POST /idoso/criar

Descrição

Responsável pelo cadastro de idosos no sistema.

Requisição

Headers

Content-Type: application/json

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

201 — Registrado com sucesso

```json
{
  "id": 1,
  "nome": "José da Silva",
  "altura": 1.75,
  "idade": 68,
  "peso": 82.5
}
```

422 — Altura inválida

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

422 — Idade inválida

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

422 — Peso inválido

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

422 — Senha inválida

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

# 3. Implementação no Postman

<html>
<body>

<p><strong>Implementação dos Testes da API no Postman</strong></p>

<p><strong>Objetivo</strong></p>
<p>Validar o funcionamento do endpoint de cadastro de idosos utilizando o Postman, verificando cenários de sucesso e falha por meio de testes automatizados.</p>

<p><strong>Endpoint Testado</strong></p>

<pre><code>POST http://localhost:8000/idoso/criar
</code></pre>

<p><strong>Configuração da Requisição</strong></p>

<p><strong>Headers</strong></p>

| Chave | Valor |
|--------|--------|
| Content-Type | application/json |

<p><strong>Autenticação</strong></p>

<p>Não aplicável.</p>

<hr>

<p><strong>Caso de Teste 01 — Cadastro com sucesso</strong></p>

<p><strong>Body</strong></p>

<pre><code>{
  "nome": "José da Silva",
  "altura": 1.75,
  "idade": 68,
  "peso": 82.5,
  "senha": "12345678"
}
</code></pre>

<p><strong>Script de Teste</strong></p>

<pre><code>pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
</code></pre>

<hr>

<p><strong>Caso de Teste 02 — Altura inválida</strong></p>

<p><strong>Body</strong></p>

<pre><code>{
  "nome": "José da Silva",
  "altura": 0,
  "idade": 68,
  "peso": 82.5,
  "senha": "12345678"
}
</code></pre>

<p><strong>Script de Teste</strong></p>

<pre><code>pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
</code></pre>

<hr>

<p><strong>Caso de Teste 03 — Altura acima do limite</strong></p>

<p><strong>Body</strong></p>

<pre><code>{
  "nome": "José da Silva",
  "altura": 3.5,
  "idade": 68,
  "peso": 82.5,
  "senha": "12345678"
}
</code></pre>

<p><strong>Script de Teste</strong></p>

<pre><code>pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
</code></pre>

<hr>

<p><strong>Caso de Teste 04 — Senha inválida</strong></p>

<p><strong>Body</strong></p>

<pre><code>{
  "nome": "José da Silva",
  "altura": 1.75,
  "idade": 68,
  "peso": 82.5,
  "senha": "123"
}
</code></pre>

<p><strong>Script de Teste</strong></p>

<pre><code>pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
</code></pre>

<hr>

<p><strong>Caso de Teste 05 — Idade inválida</strong></p>

<p><strong>Body</strong></p>

<pre><code>{
  "nome": "José da Silva",
  "altura": 1.75,
  "idade": 50,
  "peso": 82.5,
  "senha": "12345678"
}
</code></pre>

<p><strong>Script de Teste</strong></p>

<pre><code>pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
</code></pre>

</body>
</html>