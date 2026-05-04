# Regras de Negócio da API

## Visão Geral

Esta API apoia o controle de gastos dos veículos da autoescola. Seu objetivo de negócio é permitir que o gestor registre, consulte, altere e exclua despesas operacionais por veículo, mantendo um histórico simples para acompanhamento financeiro.

## Perfil de Usuário

- O perfil de usuário atualmente previsto é `gestor`.
- O login retorna os dados do usuário autenticado para consumo da aplicação cliente.

## Regras de Autenticação

- Endpoint: `POST /login`
- Campos obrigatórios: `username` e `password`
- Se algum campo obrigatório não for enviado, a API responde `400`
- Se as credenciais forem inválidas, a API responde `401`
- Se as credenciais forem válidas, a API responde `200`
- Em caso de sucesso, a resposta contém:
  - `message`
  - `token`
  - `user`
- Observação atual: o token tem formato simples e hoje não é validado nos endpoints de gastos

## Regras de Cadastro de Gastos

- Endpoint: `POST /gastos`
- Todo gasto deve estar associado a um veículo por meio de `veiculoId`
- Campos obrigatórios:
  - `veiculoId`
  - `tipo`
  - `valor`
  - `data`
- O campo `valor` deve ser enviado como número
- O campo `descricao` é opcional
- Quando `descricao` não for enviada, a API grava string vazia
- Quando faltar campo obrigatório ou `valor` não for numérico, a API responde `400`
- Cada novo gasto recebe um `id` numérico único e sequencial

## Regras de Consulta de Gastos

### Listagem Geral

- Endpoint: `GET /gastos`
- A API responde `200` com uma lista de gastos
- A listagem considera os registros mantidos em memória no momento da consulta

### Filtros

- A listagem aceita `veiculoId` como filtro opcional
- A listagem aceita `tipo` como filtro opcional
- Quando os dois filtros são enviados, ambos são aplicados de forma cumulativa
- O filtro por `tipo` permite analisar categorias de custo por veículo ou no conjunto total

### Consulta por Identificador

- Endpoint: `GET /gastos/{id}`
- Quando o gasto existe, a API responde `200` com os dados completos do registro
- Quando o gasto não existe, a API responde `404`

## Regras de Atualização de Gastos

- Endpoint: `PUT /gastos/{id}`
- A atualização é parcial
- Campos permitidos para alteração:
  - `veiculoId`
  - `tipo`
  - `valor`
  - `data`
  - `descricao`
- Quando o gasto informado não existe, a API responde `404`
- Quando o gasto existe, a API responde `200` com o registro atualizado

## Regras de Exclusão de Gastos

- Endpoint: `DELETE /gastos/{id}`
- Quando o gasto existe, ele é removido da base em memória
- Em caso de exclusão bem-sucedida, a API responde `204`
- Quando o gasto não existe, a API responde `404`

## Estrutura de Dados do Gasto

- `id`: identificador numérico do gasto
- `veiculoId`: código do veículo da autoescola
- `tipo`: categoria da despesa
- `valor`: valor monetário do gasto
- `data`: data em que o gasto ocorreu
- `descricao`: detalhe complementar do gasto

## Tipos de Gasto Previstos

Segundo a documentação Swagger, os tipos de gasto esperados são:

- `óleo`
- `combustível`
- `lavagem`
- `pastilha_freio`
- `velas`

## Premissas Atuais da Implementação

- Os dados são mantidos somente em memória
- Ao reiniciar a aplicação, o estado volta para a massa inicial definida no projeto
- Existe um usuário padrão carregado em memória para autenticação
- Os testes resetam o estado antes de cada execução para garantir previsibilidade
- A documentação interativa da API está disponível em `/api-docs`

## Limitações Atuais

- Os endpoints de gastos não exigem token na implementação atual
- Não há validação de formato de data, faixa de valor ou padronização de `veiculoId`
- Não há regra no controller para impedir valores negativos
- Não há validação efetiva no controller para restringir `tipo` à lista documentada no Swagger
- Não existe rastreabilidade de quem criou ou alterou um gasto

## Resumo Funcional

Em termos de negócio, a API permite ao gestor autenticar-se e manter um histórico de despesas por veículo, com operações completas de cadastro, consulta, alteração, exclusão e filtro, apoiadas por testes funcionais e documentação Swagger.
