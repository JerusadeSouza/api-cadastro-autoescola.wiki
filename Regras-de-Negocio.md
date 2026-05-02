**Regras de Negocio da API**

**Visao geral**
Esta API apoia o controle de gastos dos veiculos da autoescola. O objetivo do negocio e permitir que o gestor registre, consulte, altere e exclua despesas operacionais por veiculo, mantendo um historico simples para acompanhamento financeiro.

**Perfil de usuario atendido**
O perfil de usuario atualmente previsto e o gestor.
O login retorna o perfil do usuario autenticado para que a aplicacao cliente saiba quem esta operando a API.

**Regras de autenticacao**
O acesso a funcionalidade de login ocorre pelo endpoint POST /login.
O usuario deve informar username e password.
Quando algum desses campos nao for enviado, a API deve responder 400.
Quando as credenciais nao coincidirem com um usuario cadastrado em memoria, a API deve responder 401.
Quando as credenciais forem validas, a API deve responder 200 e retornar:
mensagem de sucesso;
token simples de acesso;
identificacao do usuario autenticado.
O token retornado possui formato textual simples e serve hoje como confirmacao de autenticacao, sem validacao posterior nos endpoints de gastos.

**Regras de cadastro de gastos**
O cadastro de gasto ocorre pelo endpoint POST /gastos.
Todo gasto deve estar vinculado a um veiculo por meio do campo veiculoId.
Todo gasto deve informar obrigatoriamente:
veiculoId;
tipo;
valor;
data.
O campo valor deve ser enviado como numero.
O campo descricao e opcional.
Quando descricao nao for enviada, a API deve gravar uma string vazia.
Quando algum campo obrigatorio estiver ausente ou valor nao for numerico, a API deve responder 400.
Cada novo gasto recebe um identificador numerico unico e sequencial.

**Regras de consulta de gastos**
Listagem geral
A consulta geral ocorre pelo endpoint GET /gastos.
A API deve retornar 200 com uma lista de gastos, mesmo quando filtros forem utilizados.
A listagem considera todos os registros mantidos em memoria no momento da consulta.

**Filtros**
A listagem aceita o filtro opcional veiculoId.
A listagem aceita o filtro opcional tipo.
Quando os dois filtros forem enviados juntos, a API aplica ambos de forma cumulativa.
O filtro por tipo permite analisar categorias de custo por veiculo ou no conjunto total.

**Consulta por identificador**
A consulta individual ocorre pelo endpoint GET /gastos/{id}.
Quando o gasto existir, a API deve responder 200 com os dados completos do registro.
Quando o gasto nao existir, a API deve responder 404.

**Regras de atualizacao de gastos**
A alteracao ocorre pelo endpoint PUT /gastos/{id}.
A atualizacao e parcial, permitindo enviar somente os campos que precisam ser corrigidos.
Os campos passiveis de alteracao sao:
veiculoId;
tipo;
valor;
data;
descricao.
Quando o gasto informado nao existir, a API deve responder 404.
Quando o gasto existir, a API deve responder 200 com o registro atualizado.

**Regras de exclusao de gastos**
A exclusao ocorre pelo endpoint DELETE /gastos/{id}.
Quando o gasto existir, ele deve ser removido da base em memoria.
Em caso de exclusao bem-sucedida, a API deve responder 204.
Quando o gasto nao existir, a API deve responder 404.

**Estrutura de dados de um gasto**
Cada gasto possui os seguintes atributos de negocio:

id: identificador numerico do gasto.
veiculoId: codigo do veiculo da autoescola.
tipo: categoria da despesa.
valor: valor monetario do gasto.
data: data em que o gasto ocorreu.
descricao: detalhe complementar do gasto.

**Tipos de gasto atualmente previstos**
Segundo a documentacao Swagger, os tipos esperados sao:

oleo
combustivel
lavagem
pastilha_freio
velas

**Premissas atuais da implementacao**
Os dados sao mantidos somente em memoria.
Ao reiniciar a aplicacao, o estado volta para a massa inicial definida no projeto.
Existe um usuario padrao carregado em memoria para autenticacao.
Os testes resetam o estado antes de cada execucao para garantir previsibilidade.
A documentacao interativa da API esta disponivel em /api-docs.

**Limitacoes atuais que valem como observacao de negocio**
Os endpoints de gastos nao exigem token na implementacao atual.
Nao ha validacao de formato de data, faixa de valor ou padronizacao de veiculoId.
Nao ha regra para impedir valores negativos ou tipos fora da lista documentada no Swagger dentro do controller atual.
Nao existe rastreabilidade de quem criou ou alterou um gasto.

**Resumo funcional**
Em termos de negocio, a API permite ao gestor autenticar-se e manter um historico de despesas por veiculo, com operacoes completas de cadastro, consulta, alteracao, exclusao e filtro, apoiadas por testes funcionais e documentacao Swagger.