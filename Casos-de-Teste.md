## Apresentação das Subtarefas Técnicas

As subtarefas técnicas `AUT-10` até `AUT-37` foram definidas com o objetivo de detalhar a implementação das user stories do projeto de forma clara, organizada e rastreável. Essa decomposição permite transformar requisitos funcionais em entregas menores, mais objetivas e mais fáceis de planejar, executar, validar e acompanhar ao longo do desenvolvimento.

O principal objetivo dessas subtarefas é apoiar a construção da API de controle de gastos da autoescola com maior previsibilidade técnica, cobrindo desde a implementação dos endpoints até validações de negócio, persistência em memória, testes funcionais e documentação Swagger. Dessa forma, cada etapa do desenvolvimento passa a ter um escopo bem definido, facilitando tanto a execução pela equipe quanto o monitoramento da evolução no Jira.

Além disso, essa estrutura contribui para garantir maior qualidade do produto final, pois organiza o trabalho em frentes complementares:
- Implementação das rotas e regras de negócio
- Tratamento de cenários de erro
- Validação por testes automatizados
- Documentação para uso e integração da API

Com isso, as subtarefas não apenas orientam a execução técnica, mas também funcionam como base de rastreabilidade entre as necessidades do negócio, as User Stories cadastradas e as entregas realizadas durante o desenvolvimento.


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

## Caso de Teste

**ID**  
AUT-11

**Título**  
Validar campos obrigatórios do gasto

**Prioridade**  
Alta

**Rastreabilidade**  
AUT-3 - Cadastrar gasto de veículo

**Pré-Condições**  
- Endpoint `POST /gastos` implementado
- Ambiente preparado para envio de requisições HTTP

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar requisição sem o campo `veiculoId` | A API deve retornar status `400` |
| Passo 2 | Enviar requisição sem um dos campos obrigatórios `tipo`, `valor` ou `data` | A API deve retornar status `400` |
| Passo 3 | Validar a resposta de erro | A resposta deve informar de forma clara quais campos são obrigatórios |

**Pós-Condições**  
- Cadastro protegido contra payload inválido ou incompleto

---

## Caso de Teste

**ID**  
AUT-12

**Título**  
Persistir novo gasto na base em memória

**Prioridade**  
Alta

**Rastreabilidade**  
AUT-3 - Cadastrar gasto de veículo

**Pré-Condições**  
- Endpoint `POST /gastos` implementado
- Validações de entrada disponíveis

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar payload válido para cadastro de gasto | O sistema deve aceitar a requisição |
| Passo 2 | Persistir o registro na base em memória | O gasto deve ser salvo na coleção atual |
| Passo 3 | Validar a resposta da criação | A API deve retornar o objeto criado com identificador único |

**Pós-Condições**  
- Novo gasto disponível para consulta e listagem

---

## Caso de Teste

**ID**  
AUT-13

**Título**  
Criar testes funcionais do cadastro de gasto

**Prioridade**  
Média

**Rastreabilidade**  
AUT-3 - Cadastrar gasto de veículo

**Pré-Condições**  
- Fluxo de cadastro implementado
- Ambiente de testes configurado

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Criar teste para cadastro com payload válido | O teste deve validar retorno `201` |
| Passo 2 | Criar teste para cadastro com payload inválido | O teste deve validar retorno `400` |
| Passo 3 | Executar a suíte de testes | Os testes devem passar com reset correto do estado |

**Pós-Condições**  
- Cobertura funcional do cadastro disponível

---

## Caso de Teste

**ID**  
AUT-14

**Título**  
Documentar cadastro de gasto no Swagger

**Prioridade**  
Média

**Rastreabilidade**  
AUT-3, AUT-9

**Pré-Condições**  
- Endpoint `POST /gastos` implementado
- Swagger configurado no projeto

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Documentar o payload de entrada do endpoint `POST /gastos` | Os campos do cadastro devem aparecer no Swagger |
| Passo 2 | Documentar a resposta de sucesso | A resposta `201` deve estar descrita corretamente |
| Passo 3 | Documentar cenários de erro | A documentação deve exibir o retorno `400` com exemplo |

**Pós-Condições**  
- Cadastro de gasto documentado para uso e integração

---

## Caso de Teste

**ID**  
AUT-15

**Título**  
Implementar endpoint `POST /login`

**Prioridade**  
Alta

**Rastreabilidade**  
AUT-2 - Realizar login na aplicação

**Pré-Condições**  
- API em execução
- Estrutura de rotas disponível
- Controller de autenticação disponível

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Criar a rota `POST /login` | O endpoint deve ser configurado corretamente |
| Passo 2 | Direcionar a requisição para o controller de autenticação | O fluxo de login deve estar conectado |
| Passo 3 | Enviar requisição válida com credenciais | A API deve retornar status `200` |

**Pós-Condições**  
- Endpoint de login disponível para uso

---

## Caso de Teste

**ID**  
AUT-16

**Título**  
Validar credenciais obrigatórias no login

**Prioridade**  
Alta

**Rastreabilidade**  
AUT-2 - Realizar login na aplicação

**Pré-Condições**  
- Endpoint `POST /login` implementado

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar login sem `username` | A API deve retornar status `400` |
| Passo 2 | Enviar login sem `password` | A API deve retornar status `400` |
| Passo 3 | Validar a resposta de erro | A mensagem deve indicar ausência de campos obrigatórios |

**Pós-Condições**  
- Login protegido contra payload incompleto

---

## Caso de Teste

**ID**  
AUT-17

**Título**  
Validar autenticação e gerar token

**Prioridade**  
Alta

**Rastreabilidade**  
AUT-2 - Realizar login na aplicação

**Pré-Condições**  
- Endpoint de login implementado
- Base de usuários disponível

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar credenciais válidas | A API deve retornar status `200` e um token |
| Passo 2 | Enviar credenciais inválidas | A API deve retornar status `401` |
| Passo 3 | Validar os dados retornados do usuário | A resposta deve conter os dados esperados do usuário autenticado |

**Pós-Condições**  
- Fluxo de autenticação funcional

---

## Caso de Teste

**ID**  
AUT-18

**Título**  
Criar testes funcionais do login

**Prioridade**  
Média

**Rastreabilidade**  
AUT-2 - Realizar login na aplicação

**Pré-Condições**  
- Fluxo de login implementado
- Ambiente de testes configurado

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Criar teste para login com sucesso | O teste deve validar retorno `200` e token |
| Passo 2 | Criar teste para credenciais inválidas | O teste deve validar retorno `401` |
| Passo 3 | Criar teste para payload incompleto | O teste deve validar retorno `400` |

**Pós-Condições**  
- Cobertura funcional do login disponível

---

## Caso de Teste

**ID**  
AUT-19

**Título**  
Implementar filtro por `veiculoId` em `GET /gastos`

**Prioridade**  
Média

**Rastreabilidade**  
AUT-8 - Filtrar gastos por veículo e tipo

**Pré-Condições**  
- Endpoint `GET /gastos` implementado

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar consulta com parâmetro `veiculoId` | A API deve receber corretamente o parâmetro |
| Passo 2 | Aplicar o filtro na listagem | A resposta deve conter apenas gastos do veículo informado |
| Passo 3 | Executar consulta sem filtro | A listagem original deve continuar funcionando |

**Pós-Condições**  
- Filtro por veículo disponível para consulta

---

## Caso de Teste

**ID**  
AUT-20

**Título**  
Implementar filtro por `tipo` em `GET /gastos`

**Prioridade**  
Média

**Rastreabilidade**  
AUT-8 - Filtrar gastos por veículo e tipo

**Pré-Condições**  
- Endpoint `GET /gastos` implementado

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar consulta com parâmetro `tipo` | A API deve receber corretamente o parâmetro |
| Passo 2 | Aplicar o filtro na listagem | A resposta deve conter apenas gastos do tipo informado |
| Passo 3 | Executar consulta sem filtro | A listagem original deve continuar funcionando |

**Pós-Condições**  
- Filtro por tipo disponível para consulta

---

## Caso de Teste

**ID**  
AUT-21

**Título**  
Permitir combinação de filtros na listagem

**Prioridade**  
Média

**Rastreabilidade**  
AUT-8 - Filtrar gastos por veículo e tipo

**Pré-Condições**  
- Filtros por `veiculoId` e `tipo` implementados

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar consulta com `veiculoId` e `tipo` | A API deve receber ambos os parâmetros |
| Passo 2 | Aplicar os dois filtros ao mesmo tempo | A resposta deve conter apenas registros compatíveis com ambos |
| Passo 3 | Validar comportamento com apenas um filtro | A API deve continuar retornando resultados corretos |

**Pós-Condições**  
- Filtros compostos disponíveis na listagem

---

## Caso de Teste

**ID**  
AUT-22

**Título**  
Criar testes funcionais dos filtros de gastos

**Prioridade**  
Média

**Rastreabilidade**  
AUT-8 - Filtrar gastos por veículo e tipo

**Pré-Condições**  
- Filtros implementados
- Ambiente de testes configurado

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Criar teste para filtro por `veiculoId` | O teste deve validar o retorno correto da lista |
| Passo 2 | Criar teste para filtro por `tipo` | O teste deve validar o retorno correto da lista |
| Passo 3 | Criar teste para combinação de filtros | O teste deve validar a interseção correta dos resultados |

**Pós-Condições**  
- Cobertura funcional dos filtros disponível

---

## Caso de Teste

**ID**  
AUT-23

**Título**  
Documentar filtros de gastos no Swagger

**Prioridade**  
Baixa

**Rastreabilidade**  
AUT-8, AUT-9

**Pré-Condições**  
- Filtros implementados
- Swagger configurado

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Documentar o parâmetro `veiculoId` | O Swagger deve exibir o parâmetro na consulta |
| Passo 2 | Documentar o parâmetro `tipo` | O Swagger deve exibir o parâmetro na consulta |
| Passo 3 | Incluir exemplos com e sem filtros | A documentação deve mostrar o uso esperado da funcionalidade |

**Pós-Condições**  
- Consumidores da API conseguem usar os filtros com apoio da documentação

---

## Caso de Teste

**ID**  
AUT-24

**Título**  
Implementar endpoint `GET /gastos/{id}`

**Prioridade**  
Média

**Rastreabilidade**  
AUT-4 - Consultar gasto por identificador

**Pré-Condições**  
- API em execução
- Estrutura de rotas disponível

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Criar a rota `GET /gastos/{id}` | O endpoint deve ser configurado corretamente |
| Passo 2 | Encaminhar a consulta ao controller responsável | A busca do gasto por identificador deve ser realizada |
| Passo 3 | Consultar um gasto existente | A API deve retornar status `200` com os dados do gasto |

**Pós-Condições**  
- Consulta individual por ID disponível

---

## Caso de Teste

**ID**  
AUT-25

**Título**  
Validar busca de gasto inexistente por id

**Prioridade**  
Média

**Rastreabilidade**  
AUT-4 - Consultar gasto por identificador

**Pré-Condições**  
- Endpoint `GET /gastos/{id}` implementado

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Consultar um ID inexistente | O sistema não deve localizar o registro |
| Passo 2 | Validar o status HTTP retornado | A API deve retornar `404` |
| Passo 3 | Validar a mensagem de erro | A resposta deve indicar claramente que o gasto não foi encontrado |

**Pós-Condições**  
- Regra de erro consistente para consulta inexistente

---

## Caso de Teste

**ID**  
AUT-26

**Título**  
Criar testes funcionais da consulta de gasto por id

**Prioridade**  
Média

**Rastreabilidade**  
AUT-4 - Consultar gasto por identificador

**Pré-Condições**  
- Consulta por ID implementada
- Ambiente de testes configurado

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Criar teste para ID existente | O teste deve validar retorno `200` |
| Passo 2 | Criar teste para ID inexistente | O teste deve validar retorno `404` |
| Passo 3 | Executar a suíte de testes | Os testes devem passar com isolamento do estado |

**Pós-Condições**  
- Cobertura funcional da consulta por ID disponível

---

## Caso de Teste

**ID**  
AUT-27

**Título**  
Implementar endpoint `PUT /gastos/{id}`

**Prioridade**  
Alta

**Rastreabilidade**  
AUT-5 - Atualizar gasto existente

**Pré-Condições**  
- API em execução
- Estrutura de rotas disponível

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Criar a rota `PUT /gastos/{id}` | O endpoint deve ser configurado corretamente |
| Passo 2 | Encaminhar a requisição ao controller responsável | O fluxo de atualização deve estar integrado |
| Passo 3 | Enviar payload válido para atualização | A API deve retornar status `200` |

**Pós-Condições**  
- Endpoint de atualização disponível

---

## Caso de Teste

**ID**  
AUT-28

**Título**  
Atualizar dados de gasto existente

**Prioridade**  
Alta

**Rastreabilidade**  
AUT-5 - Atualizar gasto existente

**Pré-Condições**  
- Endpoint `PUT /gastos/{id}` implementado
- Registro existente na base

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar alteração parcial ou total de um gasto existente | O sistema deve aceitar os campos enviados |
| Passo 2 | Persistir as alterações na base | Os novos valores devem ser salvos corretamente |
| Passo 3 | Validar a resposta | A API deve retornar o objeto atualizado |

**Pós-Condições**  
- Gasto atualizado disponível para nova consulta

---

## Caso de Teste

**ID**  
AUT-29

**Título**  
Validar atualização de gasto inexistente

**Prioridade**  
Média

**Rastreabilidade**  
AUT-5 - Atualizar gasto existente

**Pré-Condições**  
- Fluxo de atualização implementado

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar atualização para ID inexistente | O sistema não deve localizar o registro |
| Passo 2 | Validar o status HTTP retornado | A API deve retornar `404` |
| Passo 3 | Confirmar integridade da base | Nenhum dado existente deve ser alterado |

**Pós-Condições**  
- Regra de erro consistente para atualização inexistente

---

## Caso de Teste

**ID**  
AUT-30

**Título**  
Criar testes funcionais da atualização de gasto

**Prioridade**  
Média

**Rastreabilidade**  
AUT-5 - Atualizar gasto existente

**Pré-Condições**  
- Atualização implementada
- Ambiente de testes configurado

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Criar teste de atualização com sucesso | O teste deve validar retorno `200` |
| Passo 2 | Criar teste para atualização de item inexistente | O teste deve validar retorno `404` |
| Passo 3 | Validar os campos atualizados | O teste deve confirmar os novos valores retornados |

**Pós-Condições**  
- Cobertura funcional da atualização disponível

---

## Caso de Teste

**ID**  
AUT-31

**Título**  
Implementar endpoint `DELETE /gastos/{id}`

**Prioridade**  
Alta

**Rastreabilidade**  
AUT-6 - Excluir gasto existente

**Pré-Condições**  
- API em execução
- Estrutura de rotas disponível

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Criar a rota `DELETE /gastos/{id}` | O endpoint deve ser configurado corretamente |
| Passo 2 | Encaminhar a requisição ao controller responsável | O fluxo de exclusão deve estar integrado |
| Passo 3 | Excluir um registro existente | A API deve retornar status `204` |

**Pós-Condições**  
- Endpoint de exclusão disponível

---

## Caso de Teste

**ID**  
AUT-32

**Título**  
Remover gasto existente da base

**Prioridade**  
Alta

**Rastreabilidade**  
AUT-6 - Excluir gasto existente

**Pré-Condições**  
- Endpoint `DELETE /gastos/{id}` implementado
- Registro existente na base

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Identificar um gasto existente para exclusão | O registro deve estar disponível na base |
| Passo 2 | Executar a exclusão do registro | O item deve ser removido da coleção |
| Passo 3 | Tentar consultar o item excluído | O sistema não deve mais encontrar o registro |

**Pós-Condições**  
- Base atualizada sem o registro removido

---

## Caso de Teste

**ID**  
AUT-33

**Título**  
Validar exclusão de gasto inexistente

**Prioridade**  
Média

**Rastreabilidade**  
AUT-6 - Excluir gasto existente

**Pré-Condições**  
- Fluxo de exclusão implementado

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar exclusão para um ID inexistente | O sistema não deve localizar o registro |
| Passo 2 | Validar o status HTTP retornado | A API deve retornar `404` |
| Passo 3 | Confirmar integridade da base | Nenhum outro registro deve ser alterado |

**Pós-Condições**  
- Regra de erro consistente para exclusão inexistente

---

## Caso de Teste

**ID**  
AUT-34

**Título**  
Criar testes funcionais da exclusão de gasto

**Prioridade**  
Média

**Rastreabilidade**  
AUT-6 - Excluir gasto existente

**Pré-Condições**  
- Exclusão implementada
- Ambiente de testes configurado

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Criar teste para exclusão com sucesso | O teste deve validar retorno `204` |
| Passo 2 | Criar teste para exclusão de item inexistente | O teste deve validar retorno `404` |
| Passo 3 | Validar a ausência do item após exclusão | O teste deve confirmar que o registro não pode mais ser consultado |

**Pós-Condições**  
- Cobertura funcional da exclusão disponível

---

## Caso de Teste

**ID**  
AUT-35

**Título**  
Configurar endpoint da documentação Swagger

**Prioridade**  
Baixa

**Rastreabilidade**  
AUT-9 - Acessar documentação Swagger da API

**Pré-Condições**  
- Swagger integrado ao projeto
- Servidor da aplicação configurado

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Configurar a rota de acesso à documentação | O endpoint do Swagger deve ser publicado |
| Passo 2 | Acessar a documentação via navegador | A interface do Swagger deve carregar corretamente |
| Passo 3 | Validar integração com a aplicação | A publicação da documentação não deve afetar a API |

**Pós-Condições**  
- Base da documentação Swagger publicada

---

## Caso de Teste

**ID**  
AUT-36

**Título**  
Documentar endpoints de login e gastos

**Prioridade**  
Baixa

**Rastreabilidade**  
AUT-9 - Acessar documentação Swagger da API

**Pré-Condições**  
- Endpoints principais implementados
- Swagger configurado

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Documentar o endpoint `POST /login` | O endpoint deve aparecer corretamente no Swagger |
| Passo 2 | Documentar os endpoints de `gastos` | As operações de listagem, criação, consulta, atualização e exclusão devem estar visíveis |
| Passo 3 | Revisar parâmetros e respostas | A documentação deve refletir o comportamento real da API |

**Pós-Condições**  
- Swagger cobrindo os principais endpoints do sistema

---

## Caso de Teste

**ID**  
AUT-37

**Título**  
Adicionar exemplos de requisição e resposta no Swagger

**Prioridade**  
Baixa

**Rastreabilidade**  
AUT-9 - Acessar documentação Swagger da API

**Pré-Condições**  
- Endpoints já documentados no Swagger

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Adicionar exemplos de payload de entrada | O Swagger deve exibir exemplos de requisição |
| Passo 2 | Adicionar exemplos de resposta de sucesso | O Swagger deve exibir exemplos de retorno esperado |
| Passo 3 | Adicionar exemplos de resposta de erro | O Swagger deve exibir exemplos para falhas comuns |

**Pós-Condições**  
- Documentação mais completa para testes manuais e integração
