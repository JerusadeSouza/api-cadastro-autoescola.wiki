Welcome to the api-cadastro-autoescola wiki!

<img width="548" height="340" alt="image" src="https://github.com/user-attachments/assets/da896041-2ef0-4316-8a0c-f0a8abf0915e" />


<img width="584" height="419" alt="image" src="https://github.com/user-attachments/assets/99b8b297-9b04-40ac-adbe-4f4c614972f3" />



| Id | Cenário | Prioridade | Resultado esperado |
|---|---|---|---|
| AUT-2 | Login do usuário | Alta | Permitir autenticação segura do usuário, retornando token para credenciais válidas e mensagens de erro para credenciais inválidas ou ausentes. |
| AUT-3 | Cadastro de gasto de veículo | Alta | Permitir registrar um novo gasto com os dados obrigatórios do veículo, gerando identificação única e retornando o registro criado com sucesso. |
| AUT-4 | Consulta de gasto por ID | Média | Permitir localizar um gasto específico pelo identificador, exibindo seus dados quando existir ou erro `404` quando não encontrado. |
| AUT-5 | Atualização de gasto | Média | Permitir alterar informações de um gasto já cadastrado, retornando os dados atualizados após a operação. |
| AUT-6 | Exclusão de gasto | Média | Permitir remover um gasto existente, confirmando a exclusão com status adequado e retornando erro quando o item não existir. |
| AUT-7 | Listagem de gastos | Alta | Permitir visualizar todos os gastos cadastrados, inclusive retornando lista vazia quando não houver registros. |
| AUT-8 | Filtro de gastos | Média | Permitir consultar gastos por veículo, por tipo ou pela combinação dos dois critérios, retornando apenas os registros compatíveis. |
| AUT-9 | Documentação Swagger | Baixa | Disponibilizar documentação da API com endpoints, parâmetros, exemplos de requisição e exemplos de resposta para facilitar testes e integração. |