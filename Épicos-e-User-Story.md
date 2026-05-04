# ***Épico***

Resumo: Controle de gastos dos veículos da autoescola

Descrição:
Como gestor da autoescola, quero registrar, consultar, atualizar e excluir gastos dos veículos, com acesso autenticado e documentação da API, para acompanhar custos operacionais, apoiar decisões de manutenção e melhorar a previsibilidade financeira.

Critérios de aceite:

Permitir autenticação de usuário
Permitir cadastro, consulta, atualização e exclusão de gastos
Permitir filtros por veículo e tipo de gasto
Disponibilizar documentação Swagger da API

# ***User Stories***

Planos de Teste por User Story

Objetivo Este documento organiza planos de teste funcionais para cada User Story da API de cadastro da autoescola. O foco e validar o comportamento esperado dos endpoints conforme as regras de negocio atualmente implementadas.

Ambiente base API em execução local massa inicial carregada em memoria usuário padrão disponível para autenticação acesso aos endpoints REST e a documentação Swagger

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

## **User Story 2**

Resumo: Realizar login na aplicação

Descrição:
Como gestor, quero realizar login na aplicação para acessar as funcionalidades de controle de gastos com segurança.

Critérios de aceite:

O sistema deve receber username e password
O sistema deve retornar um token quando as credenciais forem válidas
O sistema deve retornar erro 401 quando as credenciais forem inválidas
O sistema deve retornar erro 400 quando username ou password não forem informados

## **User Story 3**

Resumo: Cadastrar gasto de veículo

Descrição:
Como gestor, quero cadastrar um gasto de veículo informando veículo, tipo, valor, data e descrição para manter o histórico financeiro atualizado.

Critérios de aceite:

O sistema deve permitir informar veiculoId, tipo, valor, data e descricao
Os campos veiculoId, tipo, valor e data devem ser obrigatórios
O sistema deve gerar um identificador único para o gasto
O sistema deve retornar o gasto criado com status 201

## **User Story 4**

Resumo: Consultar gasto por identificador

Descrição:
Como gestor, quero consultar um gasto específico por identificador para analisar um registro em detalhe.

Critérios de aceite:

O sistema deve permitir consulta por id
O sistema deve retornar os dados do gasto quando ele existir
O sistema deve retornar erro 404 quando o gasto não for encontrado

## **User Story 5**

Resumo: Atualizar gasto existente

Descrição:
Como gestor, quero atualizar um gasto já cadastrado para corrigir informações quando necessário.

Critérios de aceite:

O sistema deve permitir atualizar veiculoId, tipo, valor, data e descricao
A atualização pode ser parcial ou total
O sistema deve retornar o gasto atualizado com status 200
O sistema deve retornar erro 404 quando o gasto não existir

## **User Story 6**

Resumo: Excluir gasto existente

Descrição:
Como gestor, quero remover um gasto indevido para manter a base consistente.

Critérios de aceite:

O sistema deve permitir excluir um gasto por id
O sistema deve retornar status 204 quando a exclusão for realizada com sucesso
O sistema deve retornar erro 404 quando o gasto não existir

## **User Story 7**

Resumo: Listar gastos cadastrados

Descrição:
Como gestor, quero listar os gastos cadastrados para acompanhar rapidamente os custos registrados.

Critérios de aceite:

O sistema deve retornar a lista de gastos cadastrados
O sistema deve responder com status 200
O sistema deve retornar uma lista vazia quando não houver registros

## **User Story 8**

Resumo: Filtrar gastos por veículo e tipo

Descrição:
Como gestor, quero filtrar gastos por veículo e por tipo para analisar melhor as categorias de custo.

Critérios de aceite:

O sistema deve permitir filtro por veiculoId
O sistema deve permitir filtro por tipo
O sistema deve permitir combinar os dois filtros na mesma consulta
O sistema deve retornar apenas os registros compatíveis com os filtros informados

## **User Story 9**

Resumo: Acessar documentação Swagger da API

Descrição:
Como desenvolvedor ou analista, quero acessar a documentação Swagger da API para facilitar testes, validação e integração.

Critérios de aceite:

O sistema deve disponibilizar a documentação em endpoint acessível
A documentação deve conter os endpoints de login e gastos
A documentação deve apresentar exemplos básicos de requisição e resposta
No próximo passo eu posso transformar isso em um pacote já otimizado para criação no Jira, com nomes mais curtos para Resumo e descrições em markdown limpo para cada issue.