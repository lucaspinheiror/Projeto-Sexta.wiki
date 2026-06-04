# Regras de Negócio

| Código | Regra de Negócio | Classificação |
|---------|------------------|--------------|
| RN01 | O login só deve ser realizado quando o nome e a senha corresponderem a um idoso cadastrado. | Restrição |
| RN02 | Apenas pessoas com idade entre 60 e 130 anos podem ser cadastradas como idosos. | Natural |
| RN03 | Todo parente deve estar associado a um idoso válido. | Natural |
| RN04 | Toda consulta deve estar associada a um idoso válido. | Natural |
| RN05 | Todo medicamento deve estar associado a um idoso válido. | Natural |
| RN06 | O parentesco informado deve pertencer às categorias permitidas pelo sistema (Neto, Neta, Filho, Irmão ou Outro). | Restrição |
| RN07 | Apenas idosos cadastrados podem ser excluídos do sistema. | Restrição |
| RN08 | Apenas parentes cadastrados podem ser excluídos do sistema. | Restrição |
| RN09 | Apenas consultas cadastradas podem ser excluídas do sistema. | Restrição |
| RN10 | Apenas medicamentos cadastrados podem ser excluídos do sistema. | Restrição |
| RN11 | O sistema deve permitir a edição apenas de idosos já cadastrados. | Restrição |
| RN12 | Buscas por nome devem retornar apenas idosos cadastrados no sistema. | Restrição |
| RN13 | Ao excluir um idoso, todos os seus parentes, consultas e medicamentos associados devem ser removidos automaticamente. | Restrição |

## Classificação das Regras de Negócio

### Restrições

- RN01
- RN06
- RN07
- RN08
- RN09
- RN10
- RN11
- RN12
- RN13

### Naturais

- RN02
- RN03
- RN04
- RN05

### Leis

Nenhuma regra identificada no escopo do projeto.

### Cultura

Nenhuma regra identificada no escopo do projeto.

### Premissas

Nenhuma regra identificada no escopo do projeto.

---

# Regras de Validação

| Código | Regra de Validação | Classificação |
|---------|-------------------|--------------|
| RV01 | O nome do idoso deve ser informado e possuir entre 1 e 200 caracteres. | Restrição |
| RV02 | A altura do idoso, quando informada, deve ser maior que 0 e menor ou igual a 3 metros. | Restrição |
| RV03 | O peso do idoso, quando informado, deve ser maior que 0 e menor ou igual a 300 kg. | Restrição |
| RV04 | A senha deve possuir entre 8 e 100 caracteres. | Restrição |
| RV05 | O nome do parente deve possuir entre 1 e 200 caracteres. | Restrição |
| RV06 | A idade do parente, quando informada, deve estar entre 0 e 130 anos. | Restrição |
| RV07 | O telefone do parente, quando informado, deve possuir entre 8 e 50 caracteres. | Restrição |
| RV08 | O nome do médico deve possuir entre 3 e 100 caracteres. | Restrição |
| RV09 | A data e o horário da consulta são obrigatórios. | Restrição |
| RV10 | O campo de observações da consulta é opcional e pode possuir no máximo 500 caracteres. | Restrição |
| RV11 | O local da consulta é opcional e pode possuir no máximo 150 caracteres. | Restrição |
| RV12 | O nome do medicamento deve possuir entre 1 e 250 caracteres. | Restrição |
| RV13 | A dosagem do medicamento é opcional e pode possuir no máximo 100 caracteres. | Restrição |
| RV14 | O horário do medicamento é opcional e pode possuir no máximo 100 caracteres. | Restrição |

## Classificação das Regras de Validação

| Classificação | Descrição |
|--------------|-----------|
| Restrição | Todas as regras de validação identificadas (RV01 a RV14) são classificadas como restrições, pois definem limites, obrigatoriedades ou condições para aceitação dos dados pelo sistema. |