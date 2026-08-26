# Evidências de Testes

Esta página reúne as evidências de validação do projeto **AgroSupply.BusinessPartners**, contemplando testes automatizados e testes funcionais executados sobre a API.

O objetivo é registrar a evolução do projeto e demonstrar que os fluxos implementados foram validados desde a camada de domínio até a persistência dos dados.

---

## Estratégia de Validação

A validação do projeto é realizada em duas frentes:

- **Testes automatizados** — validação das regras de domínio e dos casos de uso da aplicação.
- **Testes funcionais** — validação dos endpoints da API, integração com o Entity Framework Core e persistência no SQL Server.

O primeiro fluxo vertical foi validado ponta a ponta:

`POST → Application → Repository → EF Core → SQL Server → GET`

---

## Testes Automatizados

Os testes automatizados acompanham a evolução incremental da solução e validam principalmente:

- criação de Business Partner;
- regras da entidade de domínio;
- casos de uso da camada Application;
- comportamento esperado independentemente da infraestrutura.

Os testes são implementados com **xUnit**.

---

## Validação Funcional da API

### Cenário 1 — Criação de Business Partner

<img width="900" alt="Evidência - Swagger API BusinessPartners" src="https://github.com/user-attachments/assets/c2796c83-4dce-4826-a159-54991ce8ef2d" />

**Endpoint**

`POST /api/BusinessPartners`

**Objetivo**

Validar a criação de um novo Business Partner através da API e sua persistência no banco de dados.

**Dados utilizados**
### Resultado esperado

- Retorno HTTP `201 Created`;
- geração de um identificador único para o Business Partner;
- retorno dos dados cadastrados;
- persistência do registro no banco de dados.

### Resultado obtido

A requisição foi processada com sucesso, retornando HTTP `201 Created`.

O Business Partner **Campo Verde Distribuidora Ltda** foi criado com o identificador:

`8fd0bd67-b9a2-4509-96b5-f334d7c16f34`

### Evidência — Criação via Swagger

A evidência abaixo demonstra a execução do endpoint `POST /api/BusinessPartners`, incluindo os dados enviados, o retorno HTTP `201 Created` e o identificador gerado pela API.
### Resultado esperado

- Retorno HTTP `201 Created`;
- geração de um identificador único para o Business Partner;
- retorno dos dados cadastrados;
- persistência do registro no banco de dados.

### Resultado obtido

A requisição foi processada com sucesso, retornando HTTP `201 Created`.

O Business Partner **Campo Verde Distribuidora Ltda** foi criado com o identificador:

`8fd0bd67-b9a2-4509-96b5-f334d7c16f34`

### Evidência — Criação via Swagger

A evidência abaixo demonstra a execução do endpoint `POST /api/BusinessPartners`, incluindo os dados enviados, o retorno HTTP `201 Created` e o identificador gerado pela API.

<img width="900" alt="Evidência - Criação de Business Partner via Swagger" src="https://github.com/user-attachments/assets/2864f54d-4f77-47f0-be15-03f04bb5b303" />

---

## Cenário 2 — Validação da Persistência no SQL Server

### Objetivo

Confirmar que o Business Partner criado através da API foi persistido corretamente no banco de dados.

### Consulta utilizada

```sql
SELECT
    Id,
    Name,
    Cpf,
    BirthDate,
    IsActive
FROM dbo.BusinessPartners;
```

<img width="900" alt="Evidência - Persistência do Business Partner no SQL Server" src="https://github.com/user-attachments/assets/c5173429-e5f4-477f-be75-8450e8104a1d" />

### Resultado obtido

O registro do Business Partner **Campo Verde Distribuidora Ltda** foi localizado com sucesso na tabela `dbo.BusinessPartners`.

O identificador persistido corresponde ao identificador retornado pela API:

`8fd0bd67-b9a2-4509-96b5-f334d7c16f34`

**Resultado:** persistência do Business Partner validada com sucesso.

---

## Cenário 3 — Consulta de Business Partner por ID

### Objetivo

Validar a recuperação do Business Partner utilizando o identificador gerado durante sua criação e confirmado posteriormente no banco de dados.

### Endpoint utilizado

`GET /api/BusinessPartners/{id}`

### Identificador utilizado

`8fd0bd67-b9a2-4509-96b5-f334d7c16f34`

### Resultado esperado

- retorno HTTP `200 OK`;
- localização correta do Business Partner pelo identificador informado;
- retorno dos mesmos dados persistidos no SQL Server;
- confirmação de que o registro pode ser recuperado através da API.

### Evidência — Consulta via Swagger

A evidência abaixo demonstra a execução do endpoint `GET /api/BusinessPartners/{id}` utilizando o mesmo identificador validado anteriormente no banco de dados.

<img width="900" alt="Evidência da listagem de Business Partners via Swagger" src="https://github.com/user-attachments/assets/dcc02c2e-0467-4cef-9fb3-87b9e293053d" />

### Resultado obtido

A requisição foi processada com sucesso, retornando HTTP `200 OK`.

O Business Partner **Campo Verde Distribuidora Ltda** foi localizado pelo identificador informado e os dados retornados correspondem ao registro persistido anteriormente no SQL Server.

**Resultado:** consulta de Business Partner por ID validada com sucesso.

---

## Cenário 4 — Listagem de Business Partners

### Objetivo

Validar a recuperação da coleção de Business Partners cadastrados e persistidos no banco de dados através da API.

### Endpoint utilizado

`GET /api/BusinessPartners`

### Resultado esperado

- retorno HTTP `200 OK`;
- retorno de uma coleção de Business Partners;
- recuperação dos registros persistidos no SQL Server;
- disponibilização dos dados através da API.

### Evidência — Listagem via Swagger

A evidência abaixo demonstra a execução do endpoint `GET /api/BusinessPartners`, retornando os Business Partners cadastrados e persistidos no SQL Server.

<!-- inserir aqui a imagem da execução do GET /api/BusinessPartners -->
<img width="950" alt="Evidência da listagem de Business Partners via Swagger" src="https://github.com/user-attachments/assets/1ac8c980-67c0-413d-a615-0f52769f3d0f" />

### Resultado obtido

A requisição foi processada com sucesso, retornando HTTP `200 OK`.

A API retornou uma coleção contendo os Business Partners persistidos no banco de dados, confirmando o funcionamento do fluxo de listagem através das camadas da aplicação.

**Resultado:** listagem de Business Partners validada com sucesso.

---

## Cenário 5 — Atualização de Business Partner

### Objetivo

Validar a atualização dos dados de um Business Partner existente através da API e confirmar a persistência das alterações no SQL Server.

### Endpoint utilizado

`PUT /api/BusinessPartners/{id}`

### Identificador utilizado

`325f43c4-13d5-4b98-a0bc-1663a0a33fb3`

### Dados utilizados

```json
{
  "name": "Campo Verde Distribuidora Atualizada Ltda",
  "cpf": "98765432100",
  "birthDate": "1985-10-20T00:00:00"
}
```
### Evidência — Atualização via Swagger

A evidência abaixo demonstra a execução do endpoint `PUT /api/BusinessPartners/{id}`, utilizando o identificador do Business Partner existente e os novos dados informados para atualização.

A requisição foi processada com sucesso, retornando HTTP `200 OK` e mantendo o mesmo identificador do registro.

<img width="900" alt="Evidência da atualização de Business Partner via Swagger" src="https://github.com/user-attachments/assets/c8663bda-a0f3-492e-a947-1a9d94260f52" />

### Evidência — Persistência no SQL Server

Após a execução do `PUT`, foi realizada uma consulta no SQL Server utilizando o mesmo identificador do Business Partner.

A consulta confirmou que os novos dados foram persistidos corretamente na tabela `dbo.BusinessPartners`.

<img width="900" alt="Evidência da persistência da atualização no SQL Server" src="https://github.com/user-attachments/assets/5e1ff117-28ad-4eed-8b52-d20a421e7897" />

### Resultado obtido

A atualização foi concluída com sucesso através do endpoint `PUT /api/BusinessPartners/{id}`, retornando HTTP `200 OK`.

O Business Partner manteve seu identificador original e passou a apresentar os novos dados informados na requisição.

A consulta realizada posteriormente no SQL Server confirmou a persistência das alterações na tabela `dbo.BusinessPartners`, mantendo o registro ativo.

**Resultado:** atualização de Business Partner validada com sucesso de ponta a ponta.

---

## Cenário 6 — Inativação de Business Partner

### Objetivo

Validar a inativação lógica de um Business Partner, preservando o registro e seu histórico no banco de dados.

A operação de exclusão não remove fisicamente o registro. O Business Partner é marcado como inativo e a data/hora da inativação é registrada.

### Decisão de negócio

A exclusão física de um Business Partner poderia comprometer a rastreabilidade e a integridade histórica de relacionamentos existentes ou futuros, como pedidos, contatos e demais operações B2B.

Por esse motivo, a exclusão foi modelada como uma **inativação lógica**.

Ao executar a operação:

- `IsActive` passa de `true` para `false`;
- `DeactivatedAt` recebe a data/hora da inativação;
- o registro permanece persistido no banco de dados;
- seus demais dados são preservados.

### Endpoint utilizado

`DELETE /api/BusinessPartners/{id}`

### Identificador utilizado

`78f21006-1bc4-4543-9954-10646b8032f6`

### Resultado esperado

- retorno HTTP `204 No Content`;
- preservação física do registro;
- alteração de `IsActive` para `false`;
- preenchimento de `DeactivatedAt`;
- manutenção dos demais dados do Business Partner.

### Evidência — Inativação via Swagger

<img width="900" alt="Evidência da inativação de Business Partner via DELETE com respostas 204 e 404 documentadas no Swagger" src="https://github.com/user-attachments/assets/dcfb6760-48be-4579-b17d-0bc7a65bc051" />

A execução do endpoint retornou HTTP `204 No Content`, confirmando o processamento da solicitação de inativação.

### Evidência — Consulta após a inativação

<img width="900" alt="Evidência da consulta do Business Partner após a inativação lógica" src="https://github.com/user-attachments/assets/2e4540db-9f4d-4de5-8b85-593357f46b8d" />

A consulta realizada após a operação retornou HTTP `200 OK`, demonstrando que o Business Partner continua disponível para rastreabilidade histórica.

O retorno apresenta:

- `isActive: false`;
- `deactivatedAt` preenchido com a data/hora da inativação.

### Evidência — Persistência no SQL Server

<img width="900" alt="Evidência da persistência da inativação do Business Partner no SQL Server" src="https://github.com/user-attachments/assets/301c3201-ce7f-44c5-bf99-e2662960acf6" />

A consulta direta à tabela `dbo.BusinessPartners` confirmou que o registro permanece persistido, apresentando:

- `IsActive = 0`;
- `DeactivatedAt = 2026-08-26 21:26:37.1372877`;
- preservação do identificador e dos demais dados cadastrais.

### Resultado obtido

A inativação lógica foi concluída com sucesso.

O Business Partner não foi removido fisicamente do banco de dados, preservando sua rastreabilidade e seu histórico para relacionamentos e operações futuras.

**Resultado:** inativação de Business Partner validada com sucesso de ponta a ponta.