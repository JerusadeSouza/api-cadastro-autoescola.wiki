**Planos de Teste por User Story**

**Objetivo**
Este documento organiza planos de teste funcionais para cada User Story da API de cadastro da autoescola. O foco e validar o comportamento esperado dos endpoints conforme as regras de negocio atualmente implementadas.

**Ambiente base**
API em execucao local
massa inicial carregada em memoria
usuario padrao disponivel para autenticacao
acesso aos endpoints REST e a documentacao Swagger

**US01 - Login do gestor**
Objetivo do teste
Validar que o endpoint de autenticacao aceita credenciais validas e rejeita credenciais invalidas ou incompletas.

Pré-condições:
API iniciada
usuario padrao cadastrado em memoria
Cenarios de teste

CT01.01 - Login com credenciais validas

Passos:
enviar POST /login com username e password validos
Resultado esperado:
resposta 200
retorno com message, token e user

CT01.02 - Login com senha invalida

Passos:
enviar POST /login com username valido e password incorreta
Resultado esperado:
resposta 401
mensagem Credenciais invalidas.

CT01.03 - Login sem username

Passos:
enviar POST /login sem o campo username
Resultado esperado:
resposta 400
mensagem indicando obrigatoriedade dos campos

CT01.04 - Login sem password

Passos:
enviar POST /login sem o campo password
Resultado esperado:
resposta 400
mensagem indicando obrigatoriedade dos campos

**US02 - Cadastro de gasto**
Objetivo do teste
Validar que a API cadastra gastos com dados obrigatorios, gera identificador sequencial e trata corretamente entradas invalidas.

Pre-condicoes

API iniciada
base em memoria com pelo menos um gasto existente
Cenarios de teste

CT02.01 - Cadastro valido de gasto

Passos:
enviar POST /gastos com veiculoId, tipo, valor, data e descricao
Resultado esperado:
resposta 201
retorno do gasto criado com id numerico
dados retornados iguais aos enviados
CT02.02 - Cadastro sem descricao

Passos:
enviar POST /gastos sem descricao
Resultado esperado:
resposta 201
campo descricao retornado como string vazia

CT02.03 - Cadastro sem veiculoId

Passos:
enviar POST /gastos sem veiculoId
Resultado esperado:
resposta 400
mensagem informando campos obrigatorios

CT02.04 - Cadastro sem tipo

Passos:
enviar POST /gastos sem tipo
Resultado esperado:
resposta 400
mensagem informando campos obrigatorios

CT02.05 - Cadastro com valor nao numerico

Passos:
enviar POST /gastos com valor como texto
Resultado esperado:
resposta 400
mensagem informando campos obrigatorios ou tipo invalido

**US03 - Listagem de gastos**
Objetivo do teste
Validar que a API lista os gastos existentes com a estrutura correta.

Pre-condicoes

API iniciada
base com gastos cadastrados
Cenarios de teste

CT03.01 - Listagem de todos os gastos

Passos:
enviar GET /gastos
Resultado esperado:
resposta 200
corpo em formato de lista
cada item contem id, veiculoId, tipo, valor, data e descricao

CT03.02 - Listagem apos novo cadastro

Passos:
cadastrar um novo gasto
enviar GET /gastos
Resultado esperado:
resposta 200
lista contem o novo gasto cadastrado

**US04 - Consulta de gasto por ID**
Objetivo do teste
Validar que a API retorna o gasto correto por identificador e responde adequadamente quando o registro nao existe.

Pre-condicoes

API iniciada
existencia de ao menos um gasto com id conhecido
Cenarios de teste

CT04.01 - Consulta de gasto existente

Passos:
enviar GET /gastos/{id} com um id valido
Resultado esperado:
resposta 200
retorno do gasto correspondente ao identificador solicitado

CT04.02 - Consulta de gasto inexistente

Passos:
enviar GET /gastos/{id} com um id nao cadastrado
Resultado esperado:
resposta 404
mensagem Gasto nao encontrado.

**US05 - Atualizacao de gasto**
Objetivo do teste
Validar que a API atualiza parcialmente um gasto existente e nao altera registros inexistentes.

Pre-condicoes

API iniciada
existencia de gasto previamente cadastrado
Cenarios de teste

CT05.01 - Atualizacao parcial de valor e descricao

Passos:
enviar PUT /gastos/{id} com novos valores para valor e descricao
Resultado esperado:
resposta 200
campos enviados atualizados
campos nao enviados preservados
CT05.02 - Atualizacao completa do gasto

Passos:
enviar PUT /gastos/{id} com todos os campos editaveis
Resultado esperado:
resposta 200
retorno com todos os campos atualizados

CT05.03 - Atualizacao de gasto inexistente

Passos:
enviar PUT /gastos/{id} com um id nao cadastrado
Resultado esperado:
resposta 404
mensagem Gasto nao encontrado.

**US06 - Exclusao de gasto**
Objetivo do teste
Validar que a API exclui um gasto existente e retorna erro para exclusoes de registros inexistentes.

Pre-condicoes

API iniciada
existencia de gasto previamente cadastrado
Cenarios de teste

CT06.01 - Exclusao de gasto existente

Passos:
enviar DELETE /gastos/{id} para um gasto existente
consultar o mesmo id apos a exclusao
Resultado esperado:
exclusao responde 204
consulta posterior responde 404

CT06.02 - Exclusao de gasto inexistente

Passos:
enviar DELETE /gastos/{id} com identificador nao cadastrado
Resultado esperado:
resposta 404
mensagem Gasto nao encontrado.

**US07 - Filtro de gastos por veiculo e tipo**
Objetivo do teste
Validar que os filtros opcionais da listagem retornam somente os gastos aderentes aos criterios informados.

Pre-condicoes

API iniciada
base com gastos de mais de um veiculo e mais de um tipo
Cenarios de teste

CT07.01 - Filtrar por veiculo

Passos:
enviar GET /gastos?veiculoId=CAR-001
Resultado esperado:
resposta 200
todos os itens retornados possuem veiculoId igual ao filtro
CT07.02 - Filtrar por tipo

Passos:
enviar GET /gastos?tipo=combustivel
Resultado esperado:
resposta 200
todos os itens retornados possuem tipo igual ao filtro

CT07.03 - Filtrar por veiculo e tipo

Passos:
enviar GET /gastos?veiculoId=CAR-001&tipo=combustivel
Resultado esperado:
resposta 200
todos os itens retornados atendem simultaneamente aos dois filtros

**US08 - Acesso a documentacao Swagger**
Objetivo do teste
Validar que a documentacao Swagger esta acessivel e representa os principais endpoints da API.

Pre-condicoes

API iniciada
rota de documentacao habilitada
Cenarios de teste

CT08.01 - Acesso a pagina Swagger

Passos:
abrir /api-docs
Resultado esperado:
documentacao carregada com sucesso

CT08.02 - Validar documentacao do login

Passos:
localizar o endpoint POST /login na documentacao
Resultado esperado:
endpoint presente
exemplo de requisicao disponivel
respostas de sucesso e erro documentadas

CT08.03 - Validar documentacao de gastos

Passos:
localizar os endpoints de /gastos na documentacao
Resultado esperado:
endpoints de listagem, cadastro, consulta, atualizacao e exclusao presentes
exemplos de payload disponiveis ao menos para cadastro

**Observacoes finais**
Os planos de teste acima refletem o comportamento atual da API.
Como os dados estao em memoria, o ambiente deve ser resetado antes de cada execucao de teste para manter previsibilidade.
Hoje nao existem testes de autorizacao nos endpoints de gastos, porque a implementacao atual nao exige token nesses endpoints.

## Caso de Teste

**ID**  
AUT-10

**Título**  
Implementar endpoint `POST /gastos`

**Prioridade**  
Alta

**Rastreabilidade**  
AUT-3 - Cadastrar gasto de veículo

**Pré-Condições**  
- API em execução
- Estrutura de rotas disponível
- Controller de gastos disponível para integração
- Ambiente preparado para envio de requisições HTTP

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar a configuração de rotas da API | A estrutura de rotas deve estar disponível para inclusão do novo endpoint |
| Passo 2 | Implementar a rota `POST /gastos` e direcionar a requisição para o controller responsável | O endpoint deve ser criado corretamente e integrado ao fluxo de cadastro de gastos |
| Passo 3 | Enviar uma requisição válida para o endpoint `POST /gastos` com os dados do gasto | A API deve retornar status `201` e o objeto do gasto criado |

**Pós-Condições**  
- Endpoint `POST /gastos` disponível para uso
- Fluxo de cadastro pronto para integração com validações e persistência
