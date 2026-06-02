# ==========================================
# PÁGINA 1: Modelagem Criar Remedio
# (Copie a partir da linha abaixo para a Pergunta 1)
# ==========================================

# Modelagem de Teste de API — Particionamento de Equivalência
## Endpoint: POST /remedio/criar

Esta página apresenta a modelagem técnica de testes para o Schema `RemedioCreate` no framework FastAPI. A técnica utilizada é o **Particionamento de Equivalência**, dividindo os parâmetros em classes válidas e inválidas para verificar a eficiência das validações automáticas do Pydantic.

---

### 📊 Classes e Partições de Equivalência

A análise foi focada nas restrições de dois atributos obrigatórios para a criação do registro:
1. **`idoso_id`**: Identificador numérico com restrição `gt=0` (deve ser estritamente maior que zero).
2. **`nome_remedio`**: String com restrição `min_length=1` (não aceita textos em branco ou vazios).

| Índice | Campo Alvo | Descrição da Partição | Comportamento Esperado | Código HTTP |
| :--- | :--- | :--- | :--- | :--- |
| **P1** | `idoso_id` | Envio de um ID inválido (menor ou igual a zero, ex: `0`) | Rejeição por falha na validação do ID | 422 Unprocessable |
| **P2** | `nome_remedio` | Envio de string vazia ou nula (tamanho igual a `0`) | Rejeição por falha de tamanho mínimo | 422 Unprocessable |
| **P3** | Ambos | Todos os campos preenchidos conforme as regras típicas | Aceitação do payload e criação no banco | 200 OK |

---

### 🧪 Casos de Teste (CT) Estruturados

#### CT01 — Partição P1: ID do Idoso Inválido
* **Descrição:** Verifica se o sistema bloqueia cadastros atrelados a IDs inválidos (ex: zero).
* **Payload Enviado (JSON):**
```json
{
  "idoso_id": 0,
  "nome_remedio": "Losartana",
  "dosagem": "50mg",
  "horario": "08:00"
}