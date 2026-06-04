# Modelagem de Testes – Partição de Equivalência

## Caso de Uso: Criar Idoso

| Campo | Classe Válida | Classe Inválida |
|---------|---------|---------|
| nome | Texto entre 1 e 200 caracteres | Vazio ou acima de 200 caracteres |
| altura | Valor > 0 e ≤ 3,0 | Valor ≤ 0 ou > 3,0 |
| idade | Valor entre 60 e 130 | Valor < 60 ou > 130 |
| peso | Valor > 0 e ≤ 300 | Valor ≤ 0 ou > 300 |
| senha | Texto entre 8 e 100 caracteres | Menos de 8 ou mais de 100 caracteres |

### Casos de Teste

| ID | Entrada | Resultado Esperado |
|------|------|------|
| PE01 | Nome válido, idade 70, altura 1.70, peso 80, senha válida | Cadastro realizado |
| PE02 | Nome vazio | Erro de validação |
| PE03 | Idade 50 | Erro de validação |
| PE04 | Idade 140 | Erro de validação |
| PE05 | Altura 0 | Erro de validação |
| PE06 | Peso 350 | Erro de validação |
| PE07 | Senha com 5 caracteres | Erro de validação |

---

## Caso de Uso: Criar Parente

| Campo | Classe Válida | Classe Inválida |
|---------|---------|---------|
| idoso_id | Inteiro maior que 0 | Inteiro ≤ 0 |
| nome | Texto entre 1 e 200 caracteres | Vazio ou acima de 200 caracteres |
| idade | Entre 0 e 130 | Menor que 0 ou maior que 130 |
| parentesco | neto, neta, filho, irmao, outro | Qualquer outro valor |
| telefone | Entre 8 e 50 caracteres | Menos de 8 ou mais de 50 caracteres |

### Casos de Teste

| ID | Entrada | Resultado Esperado |
|------|------|------|
| PE08 | Dados válidos | Cadastro realizado |
| PE09 | idoso_id = 0 | Erro de validação |
| PE10 | Nome vazio | Erro de validação |
| PE11 | Idade = 150 | Erro de validação |
| PE12 | Parentesco = "pai" | Erro de validação |
| PE13 | Telefone com 5 caracteres | Erro de validação |

---

## Caso de Uso: Criar Remédio

| Campo | Classe Válida | Classe Inválida |
|---------|---------|---------|
| idoso_id | Inteiro maior que 0 | Inteiro ≤ 0 |
| nome_remedio | Texto entre 1 e 250 caracteres | Vazio ou acima de 250 caracteres |
| dosagem | Até 100 caracteres | Acima de 100 caracteres |
| horario | Até 100 caracteres | Acima de 100 caracteres |

### Casos de Teste

| ID | Entrada | Resultado Esperado |
|------|------|------|
| PE14 | Dados válidos | Cadastro realizado |
| PE15 | idoso_id = -1 | Erro de validação |
| PE16 | Nome do remédio vazio | Erro de validação |
| PE17 | Nome acima de 250 caracteres | Erro de validação |
| PE18 | Dosagem acima de 100 caracteres | Erro de validação |

---

## Caso de Uso: Criar Consulta

| Campo | Classe Válida | Classe Inválida |
|---------|---------|---------|
| idoso_id | Inteiro maior que 0 | Inteiro ≤ 0 |
| data_consulta | Data válida | Data inválida |
| nome_medico | Entre 3 e 100 caracteres | Menor que 3 ou maior que 100 |
| observacao | Até 500 caracteres | Acima de 500 caracteres |
| local | Até 150 caracteres | Acima de 150 caracteres |

### Casos de Teste

| ID | Entrada | Resultado Esperado |
|------|------|------|
| PE19 | Dados válidos | Cadastro realizado |
| PE20 | idoso_id = 0 | Erro de validação |
| PE21 | Data inválida | Erro de validação |
| PE22 | Nome médico com 2 caracteres | Erro de validação |
| PE23 | Nome médico acima de 100 caracteres | Erro de validação |
| PE24 | Observação acima de 500 caracteres | Erro de validação |
| PE25 | Local acima de 150 caracteres | Erro de validação |

---

## Caso de Uso: Buscar, Editar e Excluir por ID

### Classes de Equivalência

| Campo | Classe Válida | Classe Inválida |
|---------|---------|---------|
| id | Inteiro maior que 0 | Inteiro ≤ 0, texto ou nulo |

### Casos de Teste

| ID | Entrada | Resultado Esperado |
|------|------|------|
| PE26 | ID válido existente | Operação realizada |
| PE27 | ID = 0 | Erro de validação |
| PE28 | ID = -1 | Erro de validação |
| PE29 | ID = "abc" | Erro de validação |
| PE30 | ID inexistente | Registro não encontrado |