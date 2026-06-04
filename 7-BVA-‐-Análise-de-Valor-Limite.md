# Modelagem de Testes – Análise de Valor Limite (BVA)

## Caso de Uso: Criar Idoso

### Campo: Nome (1 a 200 caracteres)

| ID | Valor Testado | Resultado Esperado |
|------|------|------|
| BVA01 | 0 caracteres | Erro |
| BVA02 | 1 caractere | Sucesso |
| BVA03 | 2 caracteres | Sucesso |
| BVA04 | 199 caracteres | Sucesso |
| BVA05 | 200 caracteres | Sucesso |
| BVA06 | 201 caracteres | Erro |

### Campo: Idade (60 a 130)

| ID | Valor Testado | Resultado Esperado |
|------|------|------|
| BVA07 | 59 | Erro |
| BVA08 | 60 | Sucesso |
| BVA09 | 61 | Sucesso |
| BVA10 | 129 | Sucesso |
| BVA11 | 130 | Sucesso |
| BVA12 | 131 | Erro |

### Campo: Altura (> 0 e ≤ 3.0)

| ID | Valor Testado | Resultado Esperado |
|------|------|------|
| BVA13 | 0 | Erro |
| BVA14 | 0.01 | Sucesso |
| BVA15 | 2.99 | Sucesso |
| BVA16 | 3.0 | Sucesso |
| BVA17 | 3.01 | Erro |

### Campo: Peso (> 0 e ≤ 300)

| ID | Valor Testado | Resultado Esperado |
|------|------|------|
| BVA18 | 0 | Erro |
| BVA19 | 0.1 | Sucesso |
| BVA20 | 299.9 | Sucesso |
| BVA21 | 300 | Sucesso |
| BVA22 | 300.1 | Erro |

### Campo: Senha (8 a 100 caracteres)

| ID | Valor Testado | Resultado Esperado |
|------|------|------|
| BVA23 | 7 caracteres | Erro |
| BVA24 | 8 caracteres | Sucesso |
| BVA25 | 9 caracteres | Sucesso |
| BVA26 | 99 caracteres | Sucesso |
| BVA27 | 100 caracteres | Sucesso |
| BVA28 | 101 caracteres | Erro |

---

# Caso de Uso: Criar Parente

### Campo: idoso_id (> 0)

| ID | Valor Testado | Resultado Esperado |
|------|------|------|
| BVA29 | 0 | Erro |
| BVA30 | 1 | Sucesso |
| BVA31 | 2 | Sucesso |

### Campo: Nome (1 a 200 caracteres)

| ID | Valor Testado | Resultado Esperado |
|------|------|------|
| BVA32 | 0 caracteres | Erro |
| BVA33 | 1 caractere | Sucesso |
| BVA34 | 200 caracteres | Sucesso |
| BVA35 | 201 caracteres | Erro |

### Campo: Idade (0 a 130)

| ID | Valor Testado | Resultado Esperado |
|------|------|------|
| BVA36 | -1 | Erro |
| BVA37 | 0 | Sucesso |
| BVA38 | 1 | Sucesso |
| BVA39 | 129 | Sucesso |
| BVA40 | 130 | Sucesso |
| BVA41 | 131 | Erro |

### Campo: Telefone (8 a 50 caracteres)

| ID | Valor Testado | Resultado Esperado |
|------|------|------|
| BVA42 | 7 caracteres | Erro |
| BVA43 | 8 caracteres | Sucesso |
| BVA44 | 9 caracteres | Sucesso |
| BVA45 | 49 caracteres | Sucesso |
| BVA46 | 50 caracteres | Sucesso |
| BVA47 | 51 caracteres | Erro |

---

# Caso de Uso: Criar Remédio

### Campo: idoso_id (> 0)

| ID | Valor Testado | Resultado Esperado |
|------|------|------|
| BVA48 | 0 | Erro |
| BVA49 | 1 | Sucesso |

### Campo: Nome do Remédio (1 a 250 caracteres)

| ID | Valor Testado | Resultado Esperado |
|------|------|------|
| BVA50 | 0 caracteres | Erro |
| BVA51 | 1 caractere | Sucesso |
| BVA52 | 249 caracteres | Sucesso |
| BVA53 | 250 caracteres | Sucesso |
| BVA54 | 251 caracteres | Erro |

### Campo: Dosagem (máximo 100 caracteres)

| ID | Valor Testado | Resultado Esperado |
|------|------|------|
| BVA55 | 99 caracteres | Sucesso |
| BVA56 | 100 caracteres | Sucesso |
| BVA57 | 101 caracteres | Erro |

### Campo: Horário (máximo 100 caracteres)

| ID | Valor Testado | Resultado Esperado |
|------|------|------|
| BVA58 | 99 caracteres | Sucesso |
| BVA59 | 100 caracteres | Sucesso |
| BVA60 | 101 caracteres | Erro |

---

# Caso de Uso: Criar Consulta

### Campo: idoso_id (> 0)

| ID | Valor Testado | Resultado Esperado |
|------|------|------|
| BVA61 | 0 | Erro |
| BVA62 | 1 | Sucesso |

### Campo: Nome do Médico (3 a 100 caracteres)

| ID | Valor Testado | Resultado Esperado |
|------|------|------|
| BVA63 | 2 caracteres | Erro |
| BVA64 | 3 caracteres | Sucesso |
| BVA65 | 4 caracteres | Sucesso |
| BVA66 | 99 caracteres | Sucesso |
| BVA67 | 100 caracteres | Sucesso |
| BVA68 | 101 caracteres | Erro |

### Campo: Observação (máximo 500 caracteres)

| ID | Valor Testado | Resultado Esperado |
|------|------|------|
| BVA69 | 499 caracteres | Sucesso |
| BVA70 | 500 caracteres | Sucesso |
| BVA71 | 501 caracteres | Erro |

### Campo: Local (máximo 150 caracteres)

| ID | Valor Testado | Resultado Esperado |
|------|------|------|
| BVA72 | 149 caracteres | Sucesso |
| BVA73 | 150 caracteres | Sucesso |
| BVA74 | 151 caracteres | Erro |

---

# Operações por ID

### Campo: ID (> 0)

| ID | Valor Testado | Resultado Esperado |
|------|------|------|
| BVA75 | 0 | Erro |
| BVA76 | 1 | Sucesso |
| BVA77 | 2 | Sucesso |

Aplicável para:
- Buscar Idoso
- Editar Idoso
- Excluir Idoso
- Buscar Parente
- Editar Parente
- Excluir Parente
- Buscar Remédio
- Editar Remédio
- Excluir Remédio
- Buscar Consulta
- Editar Consulta
- Excluir Consulta