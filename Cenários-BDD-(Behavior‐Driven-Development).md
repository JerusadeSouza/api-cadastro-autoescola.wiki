# Cenários BDD (Behavior-Driven Development - Desenvolvimento Orientado a Comportamento) por User Story

## US01 - Login do gestor

**User Story**  
Como gestor, quero realizar login na aplicação para acessar as funcionalidades de controle de gastos com segurança.

**Funcionalidade:** Autenticação do gestor

### Cenário: Realizar login com credenciais válidas
**Dado** que existe um usuário cadastrado com username `admin` e password `123456`  
**Quando** eu enviar uma requisição `POST /login` com username e password válidos  
**Então** a API deve responder com status `200`  
**E** deve retornar `message`, `token` e `user`  
**E** o usuário retornado deve possuir o perfil `gestor`

### Cenário: Tentar login com senha inválida
**Dado** que existe um usuário cadastrado com username `admin`  
**Quando** eu enviar uma requisição `POST /login` com password incorreta  
**Então** a API deve responder com status `401`  
**E** deve retornar a mensagem `Credenciais inválidas.`

### Cenário: Tentar login sem informar username
**Dado** que a API exige `username` e `password` para autenticação  
**Quando** eu enviar uma requisição `POST /login` sem o campo `username`  
**Então** a API deve responder com status `400`  
**E** deve retornar a mensagem `Username e password são obrigatórios.`

### Cenário: Tentar login sem informar password
**Dado** que a API exige `username` e `password` para autenticação  
**Quando** eu enviar uma requisição `POST /login` sem o campo `password`  
**Então** a API deve responder com status `400`  
**E** deve retornar a mensagem `Username e password são obrigatórios.`

## US02 - Cadastro de gasto

**User Story**  
Como gestor, quero cadastrar um gasto de um veículo informando tipo, valor, data e descrição para manter o histórico mensal atualizado.

**Funcionalidade:** Cadastro de gastos

### Cenário: Cadastrar gasto com dados válidos
**Dado** que existe ao menos um veículo identificado na operação  
**Quando** eu enviar uma requisição `POST /gastos` com `veiculoId`, `tipo`, `valor`, `data` e `descricao` válidos  
**Então** a API deve responder com status `201`  
**E** deve retornar o gasto criado com `id` numérico e sequencial  
**E** os dados retornados devem ser iguais aos dados enviados

### Cenário: Cadastrar gasto sem descrição
**Dado** que `descricao` é um campo opcional no cadastro de gastos  
**Quando** eu enviar uma requisição `POST /gastos` contendo apenas `veiculoId`, `tipo`, `valor` e `data`  
**Então** a API deve responder com status `201`  
**E** deve retornar o gasto criado  
**E** o campo `descricao` deve ser retornado como string vazia

### Cenário: Tentar cadastrar gasto sem veiculoId
**Dado** que `veiculoId`, `tipo`, `valor` e `data` são obrigatórios  
**Quando** eu enviar uma requisição `POST /gastos` sem o campo `veiculoId`  
**Então** a API deve responder com status `400`  
**E** deve retornar a mensagem `veiculoId, tipo, valor e data são obrigatórios.`

### Cenário: Tentar cadastrar gasto sem tipo
**Dado** que `veiculoId`, `tipo`, `valor` e `data` são obrigatórios  
**Quando** eu enviar uma requisição `POST /gastos` sem o campo `tipo`  
**Então** a API deve responder com status `400`  
**E** deve retornar a mensagem `veiculoId, tipo, valor e data são obrigatórios.`

### Cenário: Tentar cadastrar gasto com valor não numérico
**Dado** que o campo `valor` deve ser enviado como número  
**Quando** eu enviar uma requisição `POST /gastos` com `valor` em formato textual  
**Então** a API deve responder com status `400`  
**E** deve retornar a mensagem `veiculoId, tipo, valor e data são obrigatórios.`

## US03 - Listagem de gastos

**User Story**  
Como gestor, quero listar todos os gastos cadastrados para acompanhar rapidamente os custos dos veículos.

**Funcionalidade:** Consulta geral de gastos

### Cenário: Listar todos os gastos cadastrados
**Dado** que existem gastos cadastrados na base em memória  
**Quando** eu enviar uma requisição `GET /gastos`  
**Então** a API deve responder com status `200`  
**E** deve retornar uma lista de gastos  
**E** cada item da lista deve conter `id`, `veiculoId`, `tipo`, `valor`, `data` e `descricao`

### Cenário: Listar gastos após novo cadastro
**Dado** que um novo gasto foi cadastrado com sucesso  
**Quando** eu enviar uma requisição `GET /gastos`  
**Então** a API deve responder com status `200`  
**E** a lista retornada deve conter o novo gasto cadastrado

### Cenário: Listar gastos quando não houver registros
**Dado** que não existem gastos cadastrados na base em memória  
**Quando** eu enviar uma requisição `GET /gastos`  
**Então** a API deve responder com status `200`  
**E** deve retornar uma lista vazia

## US04 - Consulta de gasto por identificador

**User Story**  
Como gestor, quero consultar um gasto específico por identificador para analisar um registro com mais detalhe.

**Funcionalidade:** Consulta individual de gasto

### Cenário: Consultar gasto existente por identificador
**Dado** que existe um gasto cadastrado com identificador conhecido  
**Quando** eu enviar uma requisição `GET /gastos/{id}` com um `id` existente  
**Então** a API deve responder com status `200`  
**E** deve retornar os dados completos do gasto correspondente

### Cenário: Consultar gasto inexistente por identificador
**Dado** que não existe gasto cadastrado para o identificador informado  
**Quando** eu enviar uma requisição `GET /gastos/{id}` com um `id` inexistente  
**Então** a API deve responder com status `404`  
**E** deve retornar a mensagem `Gasto não encontrado.`

## US05 - Atualização de gasto

**User Story**  
Como gestor, quero atualizar um gasto já cadastrado para corrigir valores, datas ou descrições quando necessário.

**Funcionalidade:** Atualização de gastos

### Cenário: Atualizar parcialmente um gasto existente
**Dado** que existe um gasto cadastrado com identificador válido  
**Quando** eu enviar uma requisição `PUT /gastos/{id}` informando apenas novos valores para `valor` e `descricao`  
**Então** a API deve responder com status `200`  
**E** deve retornar o gasto com os campos enviados atualizados  
**E** os campos não enviados devem permanecer inalterados

### Cenário: Atualizar todos os campos editáveis de um gasto
**Dado** que existe um gasto cadastrado com identificador válido  
**Quando** eu enviar uma requisição `PUT /gastos/{id}` com `veiculoId`, `tipo`, `valor`, `data` e `descricao`  
**Então** a API deve responder com status `200`  
**E** deve retornar o gasto com todos os campos atualizados

### Cenário: Tentar atualizar um gasto inexistente
**Dado** que não existe gasto cadastrado para o identificador informado  
**Quando** eu enviar uma requisição `PUT /gastos/{id}` com um `id` inexistente  
**Então** a API deve responder com status `404`  
**E** deve retornar a mensagem `Gasto não encontrado.`

## US06 - Exclusão de gasto

**User Story**  
Como gestor, quero remover um gasto indevido para manter a base consistente.

**Funcionalidade:** Exclusão de gastos

### Cenário: Excluir um gasto existente
**Dado** que existe um gasto cadastrado com identificador válido  
**Quando** eu enviar uma requisição `DELETE /gastos/{id}` para esse identificador  
**Então** a API deve responder com status `204`  
**E** o gasto removido não deve mais estar disponível para consulta posterior

### Cenário: Tentar excluir um gasto inexistente
**Dado** que não existe gasto cadastrado para o identificador informado  
**Quando** eu enviar uma requisição `DELETE /gastos/{id}` com um `id` inexistente  
**Então** a API deve responder com status `404`  
**E** deve retornar a mensagem `Gasto não encontrado.`

## US07 - Filtro de gastos por veículo e tipo

**User Story**  
Como gestor, quero filtrar gastos por veículo e tipo para analisar categorias de custo com mais precisão.

**Funcionalidade:** Filtros de consulta de gastos

### Cenário: Filtrar gastos por veículo
**Dado** que existem gastos cadastrados para mais de um veículo  
**Quando** eu enviar uma requisição `GET /gastos?veiculoId=CAR-001`  
**Então** a API deve responder com status `200`  
**E** todos os itens retornados devem possuir `veiculoId` igual a `CAR-001`

### Cenário: Filtrar gastos por tipo
**Dado** que existem gastos cadastrados com mais de um tipo  
**Quando** eu enviar uma requisição `GET /gastos?tipo=combustivel`  
**Então** a API deve responder com status `200`  
**E** todos os itens retornados devem possuir `tipo` igual a `combustivel`

### Cenário: Filtrar gastos por veículo e tipo simultaneamente
**Dado** que existem gastos cadastrados com combinações diferentes de veículo e tipo  
**Quando** eu enviar uma requisição `GET /gastos?veiculoId=CAR-001&tipo=combustivel`  
**Então** a API deve responder com status `200`  
**E** todos os itens retornados devem atender simultaneamente aos dois filtros

### Cenário: Filtrar gastos sem registros compatíveis
**Dado** que não existe gasto compatível com os filtros informados  
**Quando** eu enviar uma requisição `GET /gastos?veiculoId=CAR-999&tipo=lavagem`  
**Então** a API deve responder com status `200`  
**E** deve retornar uma lista vazia

## US08 - Acesso à documentação Swagger

**User Story**  
Como gestor, quero acessar a documentação Swagger com exemplos de requisição para facilitar testes e integração.

**Funcionalidade:** Consulta da documentação da API

### Cenário: Acessar a página da documentação Swagger
**Dado** que a API está em execução com a documentação habilitada  
**Quando** eu acessar a rota `/api-docs`  
**Então** a documentação deve ser carregada com sucesso

### Cenário: Consultar a documentação do endpoint de login
**Dado** que a documentação Swagger está acessível  
**Quando** eu localizar o endpoint `POST /login`  
**Então** o endpoint deve estar documentado  
**E** deve apresentar exemplo de requisição  
**E** deve apresentar respostas de sucesso e erro

### Cenário: Consultar a documentação dos endpoints de gastos
**Dado** que a documentação Swagger está acessível  
**Quando** eu localizar os endpoints relacionados a `/gastos`  
**Então** os endpoints de listagem, cadastro, consulta por id, atualização e exclusão devem estar documentados  
**E** deve existir exemplo de payload pelo menos para o cadastro
