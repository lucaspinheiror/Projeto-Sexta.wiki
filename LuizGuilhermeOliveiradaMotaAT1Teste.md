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


# 2. 

