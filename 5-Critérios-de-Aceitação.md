# Critérios de Aceitação

| Requisito | Critérios de Aceitação |
|-----------|------------------------|
| RF001 | • O usuário deve conseguir cadastrar uma nova tarefa.<br>• A tarefa deve ser associada ao usuário autenticado.<br>• O sistema deve exibir uma mensagem de confirmação após o cadastro.<br>• A tarefa cadastrada deve aparecer na lista de tarefas do usuário. |
| RF002 | • O usuário deve conseguir informar uma data para uma tarefa.<br>• O sistema deve validar o formato da data informada.<br>• A data deve ser vinculada à tarefa selecionada.<br>• A data cadastrada deve ser exibida nos detalhes da tarefa. |
| RF003 | • O sistema deve permitir o cadastro das informações do idoso.<br>• Os campos obrigatórios devem ser preenchidos para concluir o cadastro.<br>• O sistema deve validar os dados informados.<br>• Após o cadastro, o sistema deve exibir uma mensagem de sucesso. |
| RF004 | • O idoso deve conseguir acessar o sistema utilizando suas credenciais.<br>• O sistema deve validar usuário e senha informados.<br>• O acesso deve ser liberado quando as credenciais forem válidas.<br>• O sistema deve exibir uma mensagem de erro quando as credenciais forem inválidas. |
| RF005 | • O sistema deve permitir o cadastro de um familiar associado ao idoso.<br>• Os dados obrigatórios (nome e idade) do familiar devem ser informados.<br>• O sistema deve confirmar o cadastro realizado.<br>• O familiar cadastrado deve aparecer na lista de familiares. |
| RF006 | • O usuário deve conseguir selecionar uma tarefa para exclusão.<br>• O sistema deve solicitar confirmação antes de remover a tarefa.<br>• Após a confirmação, a tarefa deve ser removida do sistema.<br>• O sistema deve exibir uma mensagem de sucesso após a exclusão. |
| RF007 | • O usuário deve conseguir editar os dados de uma tarefa existente.<br>• O sistema deve validar as informações alteradas.<br>• As alterações devem ser salvas corretamente.<br>• O sistema deve exibir uma mensagem de confirmação após a edição. |
| RF008 | • O usuário deve conseguir cadastrar uma tarefa do tipo consulta.<br>• Devem ser informados os dados obrigatórios da consulta.<br>• A consulta deve ser associada ao usuário correspondente.<br>• A consulta cadastrada deve ser exibida na lista de tarefas. |
| RF009 | • O usuário deve conseguir cadastrar uma tarefa do tipo remédio.<br>• Devem ser informados os dados obrigatórios (nome e dosagem) do medicamento.<br>• A tarefa deve ser associada ao usuário correspondente.<br>• A tarefa de remédio deve ser exibida na lista de tarefas. |
| RF010 | • O usuário deve conseguir visualizar todas as suas tarefas cadastradas.<br>• A listagem deve apresentar as informações principais de cada tarefa.<br>• As tarefas devem ser exibidas de forma organizada.<br>• A lista deve refletir inclusões, alterações e exclusões realizadas. |
| RF011 | • O usuário deve conseguir visualizar a lista de familiares cadastrados.<br>• A lista deve exibir as informações dos familiares.<br>• Os dados apresentados devem corresponder aos registros cadastrados.<br>• A listagem deve ser atualizada após inclusões ou alterações. |

# RF001 - Cadastro de Tarefas

```gherkin
Funcionalidade: Cadastro de tarefas

Cenário: Cadastrar uma nova tarefa
Dado que o usuário esteja autenticado no sistema
Quando o usuário cadastrar uma nova tarefa informando os dados obrigatórios
Então a tarefa deve ser associada ao usuário autenticado
E o sistema deve exibir uma mensagem de confirmação
E a tarefa deve aparecer na lista de tarefas do usuário
```

# RF002 - Adicionar Dados a uma Tarefa

```gherkin
Funcionalidade: Adicionar dados a uma tarefa

Cenário: Adicionar dados a uma tarefa existente
Dado que exista uma tarefa cadastrada
Quando o usuário informar dados válidos para a tarefa
Então o sistema deve validar o formato dos dados informados
E os dados devem ser vinculados à tarefa selecionada
E os dados cadastrados devem ser exibidos nos detalhes da tarefa
```

# RF003 - Cadastro de Idoso

```gherkin
Funcionalidade: Cadastro de idoso

Cenário: Cadastrar um idoso
Dado que o usuário esteja na tela de cadastro
Quando preencher todos os campos obrigatórios corretamente
E confirmar o cadastro
Então o sistema deve validar os dados informados
E o cadastro deve ser realizado com sucesso
E o sistema deve exibir uma mensagem de sucesso
```

# RF004 - Autenticação do Idoso

```gherkin
Funcionalidade: Autenticação do idoso

Cenário: Realizar login com credenciais válidas
Dado que o idoso possua um cadastro válido
Quando informar usuário e senha corretos
Então o sistema deve validar as credenciais
E o acesso ao sistema deve ser liberado

Cenário: Realizar login com credenciais inválidas
Dado que o idoso esteja na tela de login
Quando informar usuário ou senha incorretos
Então o sistema deve exibir uma mensagem de erro
E o acesso ao sistema não deve ser liberado
```

# RF005 - Cadastro de Familiar

```gherkin
Funcionalidade: Cadastro de familiar

Cenário: Cadastrar um familiar
Dado que exista um idoso cadastrado
Quando o usuário informar o nome e a idade do familiar
E confirmar o cadastro
Então o sistema deve cadastrar o familiar
E exibir uma mensagem de confirmação
E o familiar deve aparecer na lista de familiares
```

# RF006 - Exclusão de Tarefa

```gherkin
Funcionalidade: Exclusão de tarefa

Cenário: Excluir uma tarefa
Dado que exista uma tarefa cadastrada
Quando o usuário selecionar a opção de excluir tarefa
E confirmar a exclusão
Então a tarefa deve ser removida do sistema
E o sistema deve exibir uma mensagem de sucesso
```

# RF007 - Edição de Tarefa

```gherkin
Funcionalidade: Edição de tarefa

Cenário: Editar uma tarefa existente
Dado que exista uma tarefa cadastrada
Quando o usuário alterar os dados da tarefa
E salvar as alterações
Então o sistema deve validar as informações alteradas
E as alterações devem ser salvas corretamente
E o sistema deve exibir uma mensagem de confirmação
```

# RF008 - Cadastro de Consulta

```gherkin
Funcionalidade: Cadastro de consulta

Cenário: Cadastrar uma tarefa de consulta
Dado que o usuário esteja autenticado
Quando cadastrar uma consulta preenchendo os dados obrigatórios
Então a consulta deve ser associada ao usuário correspondente
E a consulta deve ser exibida na lista de tarefas
E o sistema deve exibir uma mensagem de sucesso
```

# RF009 - Cadastro de Remédio

```gherkin
Funcionalidade: Cadastro de remédio

Cenário: Cadastrar uma tarefa de remédio
Dado que o usuário esteja autenticado
Quando cadastrar um medicamento informando nome e dosagem
Então a tarefa de remédio deve ser associada ao usuário correspondente
E a tarefa deve ser exibida na lista de tarefas
E o sistema deve exibir uma mensagem de sucesso
```

# RF010 - Visualização de Tarefas

```gherkin
Funcionalidade: Visualização de tarefas

Cenário: Visualizar tarefas cadastradas
Dado que existam tarefas cadastradas para o usuário
Quando o usuário acessar a lista de tarefas
Então todas as tarefas cadastradas devem ser exibidas
E as informações principais de cada tarefa devem ser apresentadas
E as tarefas devem estar organizadas corretamente
E a lista deve refletir inclusões, alterações e exclusões realizadas
```

# RF011 - Visualização de Familiares

```gherkin
Funcionalidade: Visualização de familiares

Cenário: Visualizar lista de familiares
Dado que existam familiares cadastrados
Quando o usuário acessar a lista de familiares
Então todos os familiares cadastrados devem ser exibidos
E as informações dos familiares devem corresponder aos registros cadastrados
E a lista deve ser atualizada após inclusões ou alterações
```