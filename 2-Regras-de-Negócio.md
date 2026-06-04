<html><body>
<!--StartFragment--><html><head></head><body><h1>Regras de Negócio</h1>
Código | Regra de Negócio | Classificação
-- | -- | --
RN01 | O login só deve ser realizado quando o nome e a senha corresponderem a um idoso cadastrado. | Restrição
RN02 | Apenas pessoas com idade entre 60 e 130 anos podem ser cadastradas como idosos. | Natural
RN03 | Todo parente deve estar associado a um idoso válido. | Natural
RN04 | Toda consulta deve estar associada a um idoso válido. | Natural
RN05 | Todo medicamento deve estar associado a um idoso válido. | Natural
RN06 | O parentesco informado deve pertencer às categorias permitidas pelo sistema (Neto, Neta, Filho, Irmão ou Outro). | Restrição
RN07 | Apenas idosos cadastrados podem ser excluídos do sistema. | Restrição
RN08 | Apenas parentes cadastrados podem ser excluídos do sistema. | Restrição
RN09 | Apenas consultas cadastradas podem ser excluídas do sistema. | Restrição
RN10 | Apenas medicamentos cadastrados podem ser excluídos do sistema. | Restrição
RN11 | O sistema deve permitir a edição apenas de idosos já cadastrados. | Restrição
RN12 | Buscas por nome devem retornar apenas idosos cadastrados no sistema. | Restrição
RN13 | Ao excluir um idoso, todos os seus parentes, consultas e medicamentos associados devem ser removidos automaticamente. | Restrição

<h2>Classificação das Regras de Validação</h2><h3>Restrições</h3><p>Todas as regras de validação identificadas (RV01 a RV14) são classificadas como restrições, pois definem limites, obrigatoriedades ou condições para aceitação dos dados pelo sistema.</p></body></html><!--EndFragment-->
</body>
</html>