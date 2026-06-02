<html>
<body>
<!--StartFragment--><html><head></head><body><h1>1. MODELAGEM DE TESTE API 1</h1><h2>Técnica Utilizada</h2><p><strong>Particionamento de Equivalência</strong></p><h2>Partições de Equivalência</h2>
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Altura inválida | Altura menor ou igual a 0 | Altura inválida
P2 | Altura acima do limite | Altura maior que 3 metros | Altura inválida
P3 | Altura nula | Altura não informada (null) | Registrado com sucesso
P4 | Altura válida | Altura maior que 0 e menor ou igual a 3 metros | Registrado com sucesso

<hr><h2>CT01 – Partição P1: Altura inválida</h2><h3>Requisição</h3><pre><code class="language-json">{
  "nome": "Antônio Medeiros",
  "altura": 0,
  "idade": 74,
  "peso": 78.0,
  "senha": "12345678"
}
</code></pre><h3>Resultado Esperado</h3><pre><code class="language-http">422 Unprocessable Entity
</code></pre><h3>Evidência</h3><pre><code class="language-json">{
  "detail": [
    {
      "type": "greater_than",
      "loc": ["body", "altura"],
      "msg": "Input should be greater than 0",
      "input": 0,
      "ctx": {
        "gt": 0.0
      }
    }
  ]
}
</code></pre><hr><h2>CT02 – Partição P2: Altura acima do limite</h2><h3>Requisição</h3><pre><code class="language-json">{
  "nome": "Antônio Medeiros",
  "altura": 3.2,
  "idade": 74,
  "peso": 78.0,
  "senha": "12345678"
}
</code></pre><h3>Resultado Esperado</h3><pre><code class="language-http">422 Unprocessable Entity
</code></pre><h3>Evidência</h3><pre><code class="language-json">{
  "detail": [
    {
      "type": "less_than_equal",
      "loc": ["body", "altura"],
      "msg": "Input should be less than or equal to 3",
      "input": 3.2,
      "ctx": {
        "le": 3.0
      }
    }
  ]
}
</code></pre><hr><h2>CT03 – Partição P3: Altura nula</h2><h3>Requisição</h3><pre><code class="language-json">{
  "nome": "Antônio Medeiros",
  "altura": null,
  "idade": 74,
  "peso": 78.0,
  "senha": "12345678"
}
</code></pre><h3>Resultado Esperado</h3><pre><code class="language-http">200 OK
</code></pre><h3>Evidência</h3><pre><code class="language-json">{
  "nome": "Antônio Medeiros",
  "idade": 74,
  "peso": 78.0,
  "id": 2,
  "altura": null,
  "senha": "12345678"
}
</code></pre><hr><h2>CT04 – Partição P4: Altura válida</h2><h3>Requisição</h3><pre><code class="language-json">{
  "nome": "Antônio Medeiros",
  "altura": 1.68,
  "idade": 74,
  "peso": 78.0,
  "senha": "12345678"
}
</code></pre><h3>Resultado Esperado</h3><pre><code class="language-http">200 OK
</code></pre><h3>Evidência</h3><pre><code class="language-json">{
  "nome": "Antônio Medeiros",
  "idade": 74,
  "peso": 78.0,
  "id": 3,
  "altura": 1.68,
  "senha": "12345678"
}
</code></pre><hr><h1>2. DOCUMENTAÇÃO DA API</h1><h2>Endpoint</h2><pre><code class="language-http">POST /idoso/criar
</code></pre><h2>Descrição</h2><p>Responsável pelo cadastro de idosos no sistema.</p><h3>Headers</h3><pre><code class="language-http">Content-Type: application/json
</code></pre><h3>Corpo da Requisição</h3><pre><code class="language-json">{
  "nome": "Antônio Medeiros",
  "altura": 1.68,
  "idade": 74,
  "peso": 78.0,
  "senha": "12345678"
}
</code></pre><h2>Respostas</h2><h3>200 — Registrado com sucesso</h3><pre><code class="language-json">{
  "id": 1,
  "nome": "Antônio Medeiros",
  "altura": 1.68,
  "idade": 74,
  "peso": 78.0
}
</code></pre><h3>422 — Altura inválida</h3><pre><code class="language-json">{
  "detail": [
    {
      "type": "less_than_equal",
      "loc": ["body", "altura"],
      "msg": "Input should be less than or equal to 3",
      "input": 4,
      "ctx": {
        "le": 3.0
      }
    }
  ]
}
</code></pre><h3>422 — Idade inválida</h3><pre><code class="language-json">{
  "detail": [
    {
      "type": "less_than_equal",
      "loc": ["body", "idade"],
      "msg": "Input should be less than or equal to 130",
      "input": 140,
      "ctx": {
        "le": 130
      }
    }
  ]
}
</code></pre><h3>422 — Peso inválido</h3><pre><code class="language-json">{
  "detail": [
    {
      "type": "less_than_equal",
      "loc": ["body", "peso"],
      "msg": "Input should be less than or equal to 300",
      "input": 600,
      "ctx": {
        "le": 300.0
      }
    }
  ]
}
</code></pre><h3>422 — Senha inválida</h3><pre><code class="language-json">{
  "detail": [
    {
      "type": "string_too_short",
      "loc": ["body", "senha"],
      "msg": "String should have at least 8 characters",
      "input": "2",
      "ctx": {
        "min_length": 8
      }
    }
  ]
}
</code></pre><hr><h1>3. IMPLEMENTAÇÃO NO POSTMAN</h1><h2>Endpoint Testado</h2><pre><code class="language-http">POST http://localhost:8000/idoso/criar
</code></pre><h3>Headers</h3><pre><code class="language-http">Content-Type: application/json
</code></pre><hr><h2>Caso de Teste 01 – Cadastro com sucesso</h2><h3>Body</h3><pre><code class="language-json">{
  "nome": "Antônio Medeiros",
  "altura": 1.68,
  "idade": 74,
  "peso": 78.0,
  "senha": "12345678"
}
</code></pre><h3>Script de Teste</h3><pre><code class="language-javascript">pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
</code></pre><hr><h2>Caso de Teste 02 – Altura inválida</h2><h3>Body</h3><pre><code class="language-json">{
  "nome": "Antônio Medeiros",
  "altura": 0,
  "idade": 74,
  "peso": 78.0,
  "senha": "12345678"
}
</code></pre><h3>Script de Teste</h3><pre><code class="language-javascript">pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
</code></pre><hr><h2>Caso de Teste 03 – Altura acima do limite</h2><h3>Body</h3><pre><code class="language-json">{
  "nome": "Antônio Medeiros",
  "altura": 3.5,
  "idade": 74,
  "peso": 78.0,
  "senha": "12345678"
}
</code></pre><h3>Script de Teste</h3><pre><code class="language-javascript">pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
</code></pre></body></html><!--EndFragment-->
</body>
</html>