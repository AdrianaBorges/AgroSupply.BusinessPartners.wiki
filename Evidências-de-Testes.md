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

