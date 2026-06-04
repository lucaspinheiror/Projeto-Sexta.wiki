# Modelagem de Testes – Tabela de Decisão (TD)

### Legendas

- S = Sim
- N = Não
- NA = Não se aplica
- X = Ação executada
- NE = Não executada

## Caso de Uso: Criar Idoso

### Condições

| Condição | Descrição |
|-----------|-----------|
| C1 | Nome válido |
| C2 | Senha válida |
| C3 | Idade válida (quando informada) |
| C4 | Altura válida (quando informada) |
| C5 | Peso válido (quando informado) |

### Ação

| Ação | Descrição |
|--------|--------|
| A1 | Cadastro realizado |
| A2 | Retornar erro de validação |

### Tabela de Decisão

| Condições | R1 | R2 | R3 | R4 | R5 |
|------------|----|----|----|----|----|
| C1 | S | N | S | S | S |
| C2 | S | S | N | S | S |
| C3 | S | S | S | N | S |
| C4 | S | S | S | S | N |
| C5 | S | S | S | S | S |
| **A1** | X | NE | NE | NE | NE |
| **A2** | NE | X | X | X | X |

---

# Caso de Uso: Criar Parente

### Condições

| Condição | Descrição |
|-----------|-----------|
| C1 | idoso_id válido |
| C2 | Nome válido |
| C3 | Parentesco válido |
| C4 | Idade válida |
| C5 | Telefone válido |

### Ação

| Ação | Descrição |
|--------|--------|
| A1 | Cadastro realizado |
| A2 | Erro de validação |

### Tabela de Decisão

| Condições | R1 | R2 | R3 | R4 | R5 |
|------------|----|----|----|----|----|
| C1 | S | N | S | S | S |
| C2 | S | S | N | S | S |
| C3 | S | S | S | N | S |
| C4 | S | S | S | S | N |
| C5 | S | S | S | S | S |
| **A1** | X | NE | NE | NE | NE |
| **A2** | NE | X | X | X | X |

---

# Caso de Uso: Criar Remédio

### Condições

| Condição | Descrição |
|-----------|-----------|
| C1 | idoso_id válido |
| C2 | Nome do remédio válido |
| C3 | Dosagem válida |
| C4 | Horário válido |

### Ação

| Ação | Descrição |
|--------|--------|
| A1 | Cadastro realizado |
| A2 | Erro de validação |

### Tabela de Decisão

| Condições | R1 | R2 | R3 | R4 |
|------------|----|----|----|----|
| C1 | S | N | S | S |
| C2 | S | S | N | S |
| C3 | S | S | S | N |
| C4 | S | S | S | S |
| **A1** | X | NE | NE | NE |
| **A2** | NE | X | X | X |

---

# Caso de Uso: Criar Consulta

### Condições

| Condição | Descrição |
|-----------|-----------|
| C1 | idoso_id válido |
| C2 | Data válida |
| C3 | Nome do médico válido |
| C4 | Observação válida |
| C5 | Local válido |

### Ação

| Ação | Descrição |
|--------|--------|
| A1 | Cadastro realizado |
| A2 | Erro de validação |

### Tabela de Decisão

| Condições | R1 | R2 | R3 | R4 | R5 |
|------------|----|----|----|----|----|
| C1 | S | N | S | S | S |
| C2 | S | S | N | S | S |
| C3 | S | S | S | N | S |
| C4 | S | S | S | S | N |
| C5 | S | S | S | S | S |
| **A1** | X | NE | NE | NE | NE |
| **A2** | NE | X | X | X | X |

---

# Caso de Uso: Buscar, Editar e Excluir Registros

### Condições

| Condição | Descrição |
|-----------|-----------|
| C1 | ID válido |
| C2 | Registro existente |

### Ação

| Ação | Descrição |
|--------|--------|
| A1 | Operação realizada |
| A2 | Erro de validação |
| A3 | Registro não encontrado |

### Tabela de Decisão

| Condições | R1 | R2 | R3 |
|------------|----|----|----|
| C1 | S | S | N |
| C2 | S | N | NA |
| **A1** | X | NE | NE |
| **A2** | NE | NE | X |
| **A3** | NE | X | NE |