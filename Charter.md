
# Charters por User Story no Modelo de Relatório de Sessão 
Inspirado no artigo de John Bach sobre Session-Based Test Management (2001)

## US01 - Login do gestor

**Data e Hora do Início:** `03/05/2026 09:00`  
**Nome do Testador:** `Jerusa`  
**Módulo:** `Autenticação`

**Test Charter:**  
Explore o endpoint de login `POST /login`  
Com credenciais válidas, inválidas e incompletas  
Para descobrir se a autenticação retorna os códigos corretos, entrega os dados esperados do usuário e trata corretamente falhas de preenchimento e credenciais incorretas

**Tamanho da Sessão:** `30 minutos`

**Notas**
- (I) Ao enviar `username=admin` e `password=123456`, a API retornou `200`, token simples e usuário com perfil `gestor`.
- (I) Ao enviar senha incorreta, a API retornou `401` com mensagem de credenciais inválidas.
- (R) O token retornado não é reutilizado nem validado nos demais endpoints, o que reduz a efetividade da autenticação como controle de acesso.

**Defeitos**
- Ausência de autenticação efetiva nos endpoints de gastos após o login.
- Token retornado sem mecanismo de expiração ou validação posterior.
- Não existe proteção contra tentativas repetidas de login inválido.

**Perguntas**
- O token retornado será futuramente validado nos endpoints de gastos?
- Existe regra para bloquear múltiplas tentativas inválidas de login?
- Haverá outros perfis de usuário além de `gestor`?

---

## US02 - Cadastro de gasto

**Data e Hora do Início:** `03/05/2026 09:40`  
**Nome do Testador:** `Jerusa`  
**Módulo:** `Gastos - Cadastro`

**Test Charter:**  
Explore o endpoint de cadastro `POST /gastos`  
Com combinações de payload válido, incompleto, sem descrição e com valor inválido  
Para descobrir se a API exige os campos obrigatórios, gera identificador sequencial e grava o gasto com a estrutura esperada

**Tamanho da Sessão:** `30 minutos`

**Notas**
- (I) Um cadastro válido retornou `201` e gerou `id` sequencial para o novo gasto.
- (I) Quando `descricao` não foi enviada, a API gravou string vazia conforme comportamento esperado.
- (R) O controller aceita valores negativos e não valida se `tipo` pertence à lista documentada no Swagger.

**Defeitos**
- Falta validação para impedir valores negativos em `valor`.
- Falta validação efetiva do campo `tipo` no cadastro.
- O formato de `data` não é validado pelo controller.

**Perguntas**
- O campo `tipo` deve aceitar apenas os valores definidos no Swagger?
- Valores negativos devem ser rejeitados como regra de negócio?
- Deve existir validação formal para o formato de `data`?

---

## US03 - Listagem de gastos

**Data e Hora do Início:** `03/05/2026 10:20`  
**Nome do Testador:** `Jerusa`  
**Módulo:** `Gastos - Listagem`

**Test Charter:**  
Explore o endpoint de listagem `GET /gastos`  
Com base inicial, dados recém-cadastrados e diferentes volumes de registros em memória  
Para descobrir se a API retorna todos os gastos cadastrados com estrutura consistente e refletindo o estado atual dos dados

**Tamanho da Sessão:** `30 minutos`

**Notas**
- (I) A listagem retornou `200` e exibiu os gastos cadastrados em formato de array.
- (I) Após criar um novo gasto, o item passou a aparecer na listagem sem necessidade de novo processamento.
- (R) Não existe ordenação declarada para a resposta, o que pode causar inconsistência de exibição no cliente.

**Defeitos**
- Ausência de critério explícito de ordenação na listagem.
- Não há paginação para crescimento futuro da base.
- Não existe metadata de resposta para apoiar navegação ou resumo da listagem.

**Perguntas**
- A ordenação da lista deve seguir algum critério de negócio?
- Em caso de base vazia, a API deve retornar lista vazia sem mensagem adicional?
- Futuramente será necessário paginação?

---

## US04 - Consulta de gasto por identificador

**Data e Hora do Início:** `03/05/2026 11:00`  
**Nome do Testador:** `Jerusa`  
**Módulo:** `Gastos - Consulta por ID`

**Test Charter:**  
Explore o endpoint de consulta `GET /gastos/{id}`  
Com identificadores válidos, inexistentes e valores limítrofes  
Para descobrir se a API localiza o gasto correto, devolve os dados completos e trata corretamente registros não encontrados

**Tamanho da Sessão:** `30 minutos`

**Notas**
- (I) A consulta por um `id` existente retornou `200` com todos os campos do gasto.
- (I) A consulta por um `id` inexistente retornou `404` com mensagem adequada.
- (R) Não há tratamento explícito para parâmetros de rota inválidos além da conversão numérica simples.

**Defeitos**
- Falta validação clara para `id` inválido ou não numérico na rota.
- A API depende de conversão implícita para número ao buscar o gasto.
- O contrato não documenta claramente o comportamento para valores fora do padrão esperado.

**Perguntas**
- Como a API deve tratar `id` inválido ou não numérico na rota?
- Existe necessidade de mascarar alguma informação no retorno do gasto?
- O comportamento esperado para `id` inexistente é sempre `404` em todos os ambientes?

---

## US05 - Atualização de gasto

**Data e Hora do Início:** `03/05/2026 11:40`  
**Nome do Testador:** `Jerusa`  
**Módulo:** `Gastos - Atualização`

**Test Charter:**  
Explore o endpoint de atualização `PUT /gastos/{id}`  
Com mudanças parciais, alterações completas e tentativa de editar registros inexistentes  
Para descobrir se a API atualiza apenas os campos enviados, preserva os demais dados e responde corretamente quando o gasto não existe

**Tamanho da Sessão:** `30 minutos`

**Notas**
- (I) A atualização parcial alterou apenas `valor` e `descricao`, preservando os demais campos.
- (I) Um `id` inexistente retornou `404`, mantendo o comportamento esperado.
- (R) O endpoint usa `PUT`, mas na prática executa atualização parcial sem validação dos valores informados.

**Defeitos**
- Inconsistência semântica entre uso de `PUT` e comportamento parcial de atualização.
- Ausência de validação de negócio nos novos valores enviados.
- Não há trilha de auditoria para alterações realizadas em gastos.

**Perguntas**
- O endpoint deveria ser `PATCH` em vez de `PUT`, já que a atualização é parcial?
- Há campos que não deveriam mais ser editáveis após o cadastro?
- Deve existir auditoria para identificar quem alterou um gasto?

---

## US06 - Exclusão de gasto

**Data e Hora do Início:** `03/05/2026 13:30`  
**Nome do Testador:** `Jerusa`  
**Módulo:** `Gastos - Exclusão`

**Test Charter:**  
Explore o endpoint de exclusão `DELETE /gastos/{id}`  
Com registros existentes, inexistentes e validação posterior da remoção  
Para descobrir se a API remove efetivamente o gasto, impede consultas posteriores ao item excluído e retorna o código adequado para itens não encontrados

**Tamanho da Sessão:** `30 minutos`

**Notas**
- (I) A exclusão de um gasto existente retornou `204` sem corpo de resposta.
- (I) Após excluir, uma nova consulta ao mesmo `id` retornou `404`, indicando remoção efetiva.
- (R) A exclusão é física e não mantém histórico, o que pode comprometer rastreabilidade futura.

**Defeitos**
- Ausência de exclusão lógica para preservar histórico.
- Não existe confirmação adicional antes da remoção de dados.
- Não há registro de quem executou a exclusão.

**Perguntas**
- A exclusão deve ser física ou lógica no futuro?
- Existe alguma restrição de negócio para impedir exclusão de determinados gastos?
- Será necessário manter histórico de exclusões?

---

## US07 - Filtro de gastos por veículo e tipo

**Data e Hora do Início:** `03/05/2026 14:10`  
**Nome do Testador:** `Jerusa`  
**Módulo:** `Gastos - Filtros`

**Test Charter:**  
Explore os filtros do endpoint `GET /gastos` usando `veiculoId` e `tipo`  
Com filtros individuais, combinados e critérios que não retornem resultados  
Para descobrir se a API restringe corretamente os registros retornados e mantém consistência entre a listagem completa e a listagem filtrada

**Tamanho da Sessão:** `30 minutos`

**Notas**
- (I) O filtro por `veiculoId` retornou apenas gastos vinculados ao veículo informado.
- (I) A combinação de `veiculoId` com `tipo` restringiu corretamente os resultados.
- (R) Não há documentação clara sobre comportamento esperado quando nenhum registro atende ao filtro.

**Defeitos**
- Ausência de definição explícita para critérios sem resultado.
- Não há validação para normalização de maiúsculas e minúsculas nos filtros.
- Falta previsão de filtros adicionais úteis, como período e faixa de valor.

**Perguntas**
- Os filtros devem ser case sensitive?
- Quando não houver resultados, a resposta esperada é lista vazia com `200`?
- Futuramente haverá filtros por período ou faixa de valor?

---

## US08 - Acesso à documentação Swagger

**Data e Hora do Início:** `03/05/2026 14:50`  
**Nome do Testador:** `Jerusa`  
**Módulo:** `Documentação da API`

**Test Charter:**  
Explore a documentação Swagger disponível em `/api-docs`  
Com foco nos endpoints de login e gastos, exemplos de payload e respostas documentadas  
Para descobrir se a documentação está acessível, coerente com a API implementada e suficiente para apoiar testes e integração

**Tamanho da Sessão:** `30 minutos`

**Notas**
- (I) A rota `/api-docs` disponibilizou a interface Swagger com os endpoints principais da API.
- (I) Os endpoints de login e gastos possuem exemplos de payload e respostas documentadas.
- (R) Há divergência entre o Swagger e o controller em pontos como validação efetiva do campo `tipo` e exigência futura de autenticação.

**Defeitos**
- O Swagger documenta restrições que não são completamente aplicadas pelo controller.
- A documentação não evidencia a ausência de autenticação nos endpoints de gastos.
- Pode haver falsa sensação de cobertura funcional completa ao consumir apenas a documentação.

**Perguntas**
- O Swagger é atualizado manualmente ou a partir do código?
- Existem diferenças conhecidas entre a documentação e o comportamento real da API?
- Será necessário documentar autenticação futura nos endpoints de gastos?
