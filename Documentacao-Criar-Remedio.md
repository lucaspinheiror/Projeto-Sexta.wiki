# Documentação Técnica do Endpoint — Cadastro de Remédio
## `POST /remedio/criar`

**Descrição:** Recebe e processa as especificações estruturadas de um novo medicamento, efetuando a validação de formato e a persistência relacional vinculando-o ao registro de saúde de um idoso na base de dados SQLite.

---

### 📥 Especificação Técnica da Requisição

* **Método HTTP:** `POST`
* **Endereço do Recurso:** `/remedio/criar`
* **Autenticação:** Não aplicável (Acesso público / Camada local)
* **Headers:** - `Content-Type: application/json`

#### Estrutura do Corpo da Requisição (Schema `RemedioCreate`)

| Campo | Tipo | Restrições / Regras de Negócio | Obrigatoriedade |
| :--- | :--- | :--- | :--- |
| `idoso_id` | Inteiro | Deve ser estritamente maior que zero (`gt=0`) | Obrigatório |
| `nome_remedio` | String | Comprimento mínimo de 1 e máximo de 250 caracteres | Obrigatório |
| `dosagem` | String | Comprimento máximo de 100 caracteres | Opcional (Default: `null`) |
| `horario` | String | Comprimento máximo de 100 caracteres | Opcional (Default: `null`) |

#### Exemplo de Payload Válido (JSON)
```json
{
  "idoso_id": 1,
  "nome_remedio": "Losartana Potássica",
  "dosagem": "50mg",
  "horario": "08:00"
}