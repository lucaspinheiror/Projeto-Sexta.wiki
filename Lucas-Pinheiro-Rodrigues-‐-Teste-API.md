# Modelagem de Teste de API - Particionamento de Equivalência

## Endpoint 
``POST /parente``

## Partições de Equivalência

| Índice | Partição             | Descrição                              | Resultado Esperado     |
|---------|----------------------|----------------------------------------|------------------------|
| P1      | Nome inválido        | Nome vazio ou maior que 200 caracteres | Nome inválido          |
| P2      | Idade inválida       | Idade menor que 0 ou maior que 130     | Idade inválida         |
| P3      | Parentesco inválido  | Valor fora do Parentesco               | Parentesco inválido    |

## CT01 - Partição P1: Nome inválido

**Requisição**

``
{
  "idoso_id": 1,
  "nome": "",
  "idade": 40,
  "parentesco": "FILHO",
  "telefone": "11999999999"
}
``

**Retorno obtido**

``
{
    "detail": [
        {
            "type": "string_too_short",
            "loc": [
                "body",
                "nome"
            ],
            "msg": "String should have at least 1 character",
            "input": "",
            "ctx": {
                "min_length": 1
            }
        },
        {
            "type": "enum",
            "loc": [
                "body",
                "parentesco"
            ],
            "msg": "Input should be 'neto', 'neta', 'filho', 'irmao' or 'outro'",
            "input": "FILHO",
            "ctx": {
                "expected": "'neto', 'neta', 'filho', 'irmao' or 'outro'"
            }
        }
    ]
}
``

**Resultado esperado:** Nome inválido

## CT02 - Partição P2: Idade inválida

**Requisição**

``
{
  "idoso_id": 1,
  "nome": "Maria",
  "idade": 150,
  "parentesco": "FILHO",
  "telefone": "11999999999"
}
``

**Retorno obtido**

``
{
    "detail": [
        {
            "type": "less_than_equal",
            "loc": [
                "body",
                "idade"
            ],
            "msg": "Input should be less than or equal to 130",
            "input": 150,
            "ctx": {
                "le": 130
            }
        },
        {
            "type": "enum",
            "loc": [
                "body",
                "parentesco"
            ],
            "msg": "Input should be 'neto', 'neta', 'filho', 'irmao' or 'outro'",
            "input": "FILHO",
            "ctx": {
                "expected": "'neto', 'neta', 'filho', 'irmao' or 'outro'"
            }
        }
    ]
}
``

**Resultado esperado**: Idade inválida


## CT03 - Partição P3: Parentesco inválido

**Requisição**

``
{
  "idoso_id": 1,
  "nome": "Maria",
  "idade": 40,
  "parentesco": "ALIENIGENA",
  "telefone": "11999999999"
}
``

**Resultado obtido**

``
{
    "detail": [
        {
            "type": "enum",
            "loc": [
                "body",
                "parentesco"
            ],
            "msg": "Input should be 'neto', 'neta', 'filho', 'irmao' or 'outro'",
            "input": "ALIENIGENA",
            "ctx": {
                "expected": "'neto', 'neta', 'filho', 'irmao' or 'outro'"
            }
        }
    ]
}
`` 

**Resultado esperado:** Parentesco inválido

# Documentação de API - Cadastrar Parente

## Endpoint

``## Endpoint 
``POST parente/criar``

