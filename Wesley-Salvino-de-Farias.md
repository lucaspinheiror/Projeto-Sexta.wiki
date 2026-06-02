<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TESTES — API DE CONSULTA</h1>
<hr>
<h1>1. MODELAGEM TESTE API — POST /consulta/criar</h1>

Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | nome_medico inválido (curto) | Nome do médico com menos de 3 caracteres | Nome inválido
P2 | nome_medico inválido (longo) | Nome do médico com mais de 100 caracteres | Nome inválido
P3 | nome_medico nulo | Nome do médico não informado (null) | Registro inválido
P4 | nome_medico válido | Nome do médico entre 3 e 100 caracteres | Registrado com sucesso
P5 | idoso_id inválido | idoso_id menor ou igual a 0 | ID inválido
P6 | idoso_id válido | idoso_id maior que 0 | Registrado com sucesso
P7 | observacao acima do limite | observacao com mais de 500 caracteres | Observação inválida
P8 | observacao nula | observacao não informada (null) | Registrado com sucesso

</body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TESTES DE INTERFACE — AGENDA DO IDOSO</h1>
<hr>
<h2>Telas Identificadas</h2>

Tela | Rota | Componente
-- | -- | --
Cadastro de Idoso | / | CadastroIdoso.jsx
Login | /login | Login.jsx
Cadastro de Familiar | /cadastro-parente | CadastroParente.jsx
Tela Principal (Calendário) | /tela-principal | TelaPrincipal.jsx

</body></html><!--EndFragment-->
</body>
</html>