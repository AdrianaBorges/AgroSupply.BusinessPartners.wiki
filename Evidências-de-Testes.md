# Evidências de Testes

Esta página reúne as evidências de validação do projeto **AgroSupply.BusinessPartners**, contemplando testes automatizados e testes funcionais executados sobre a API.

O objetivo é registrar a evolução da solução e demonstrar que os fluxos implementados foram validados desde as regras de domínio até a exposição HTTP e a persistência no SQL Server.

---

## Estratégia de Validação

A validação do projeto é realizada em duas frentes:

- **Testes automatizados** — validação das regras de domínio, casos de uso e fluxos HTTP da aplicação.
- **Testes funcionais** — validação dos endpoints da API, integração com Entity Framework Core e persistência no SQL Server.

Os fluxos são validados de ponta a ponta sempre que necessário:

```text
API
 ↓
Application
 ↓
Domain
 ↓
Repository
 ↓
Entity Framework Core
 ↓
SQL Server
```

---

## Testes Automatizados

Os testes automatizados acompanham a evolução incremental da solução.

Atualmente estão distribuídos da seguinte forma:

| Projeto de Testes | Testes | Resultado |
| --- | ---: | --- |
| Domain.Tests | 22 | Aprovados |
| Application.Tests | 16 | Aprovados |
| Api.Tests | 15 | Aprovados |
| **Total** | **53** | **53 aprovados** |

Resultado da execução:

```text
53 testes executados
53 testes aprovados
0 falhas
0 ignorados
```

A cobertura automatizada contempla:

- criação de Business Partner;
- validações de domínio;
- consulta por identificador;
- listagem;
- atualização cadastral;
- inativação lógica;
- associação de telefone;
- consulta individual de telefone;
- atualização de telefone;
- remoção de telefone;
- cenários de registros inexistentes;
- persistência efetiva da remoção.

---

# Validação Funcional — BusinessPartner

## Cenário 1 — Criação de Business Partner

### Endpoint

```http
POST /api/BusinessPartners
```

### Objetivo

Validar a criação de um novo Business Partner através da API e sua persistência no banco de dados.

### Resultado esperado

- retorno HTTP `201 Created`;
- geração de um identificador único;
- retorno dos dados cadastrados;
- persistência do registro no banco de dados.

### Evidência — Swagger

<img width="900" alt="Evidência - Swagger API BusinessPartners" src="https://github.com/user-attachments/assets/c2796c83-4dce-4826-a159-54991ce8ef2d" />

A requisição foi processada com sucesso.

O Business Partner **Campo Verde Distribuidora Ltda** foi criado com o identificador:

```text
8fd0bd67-b9a2-4509-96b5-f334d7c16f34
```

A evidência abaixo apresenta os dados enviados, o retorno HTTP `201 Created` e o identificador gerado pela API.

<img width="900" alt="Evidência - Criação de Business Partner via Swagger" src="https://github.com/user-attachments/assets/2864f54d-4f77-47f0-be15-03f04bb5b303" />

### Resultado

**Criação de Business Partner validada com sucesso.**

---

## Cenário 2 — Persistência no SQL Server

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

### Evidência

<img width="900" alt="Evidência - Persistência do Business Partner no SQL Server" src="https://github.com/user-attachments/assets/c5173429-e5f4-477f-be75-8450e8104a1d" />

### Resultado obtido

O Business Partner **Campo Verde Distribuidora Ltda** foi localizado na tabela `dbo.BusinessPartners`.

O identificador persistido corresponde ao identificador retornado pela API:

```text
8fd0bd67-b9a2-4509-96b5-f334d7c16f34
```

**Resultado: persistência do Business Partner validada com sucesso.**

---

## Cenário 3 — Consulta de Business Partner por ID

### Endpoint

```http
GET /api/BusinessPartners/{id}
```

### Objetivo

Validar a recuperação do Business Partner utilizando o identificador gerado durante sua criação e posteriormente confirmado no banco de dados.

### Identificador utilizado

```text
8fd0bd67-b9a2-4509-96b5-f334d7c16f34
```

### Resultado esperado

- retorno HTTP `200 OK`;
- localização correta pelo identificador;
- retorno dos dados persistidos;
- recuperação do registro através da API.

### Evidência — Consulta via Swagger

<img width="900" alt="Evidência da consulta de Business Partner por identificador via Swagger" src="https://github.com/user-attachments/assets/dcc02c2e-0467-4cef-9fb3-87b9e293053d" />

### Resultado obtido

A requisição retornou HTTP `200 OK`.

O Business Partner **Campo Verde Distribuidora Ltda** foi localizado e os dados retornados correspondem ao registro persistido no SQL Server.

**Resultado: consulta de Business Partner por ID validada com sucesso.**

---

## Cenário 4 — Listagem de Business Partners

### Endpoint

```http
GET /api/BusinessPartners
```

### Objetivo

Validar a recuperação da coleção de Business Partners cadastrados e persistidos no banco de dados.

### Resultado esperado

- retorno HTTP `200 OK`;
- retorno de uma coleção;
- recuperação dos registros persistidos;
- disponibilização dos dados através da API.

### Evidência — Listagem via Swagger

<img width="900" alt="Evidência da listagem de Business Partners via Swagger" src="https://github.com/user-attachments/assets/1ac8c980-67c0-413d-a615-0f52769f3d0f" />

### Resultado obtido

A requisição retornou HTTP `200 OK`.

A API retornou uma coleção contendo os Business Partners persistidos no banco de dados.

**Resultado: listagem de Business Partners validada com sucesso.**

---

## Cenário 5 — Atualização de Business Partner

### Endpoint

```http
PUT /api/BusinessPartners/{id}
```

### Objetivo

Validar a atualização dos dados de um Business Partner existente através da API e confirmar a persistência das alterações no SQL Server.

### Identificador utilizado

```text
325f43c4-13d5-4b98-a0bc-1663a0a33fb3
```

### Dados utilizados

```json
{
  "name": "Campo Verde Distribuidora Atualizada Ltda",
  "cpf": "98765432100",
  "birthDate": "1985-10-20T00:00:00"
}
```

### Evidência — Atualização via Swagger

<img width="900" alt="Evidência da atualização de Business Partner via Swagger" src="https://github.com/user-attachments/assets/c8663bda-a0f3-492e-a947-1a9d94260f52" />

A operação retornou HTTP `200 OK` e preservou o identificador original do registro.

### Evidência — Persistência no SQL Server

<img width="900" alt="Evidência da persistência da atualização no SQL Server" src="https://github.com/user-attachments/assets/5e1ff117-28ad-4eed-8b52-d20a421e7897" />

A consulta confirmou que os novos dados foram persistidos corretamente.

### Resultado obtido

O Business Partner manteve seu identificador e passou a apresentar os novos dados informados na requisição.

**Resultado: atualização de Business Partner validada com sucesso de ponta a ponta.**

---

## Cenário 6 — Inativação de Business Partner

### Endpoint

```http
DELETE /api/BusinessPartners/{id}
```

### Objetivo

Validar a inativação lógica de um Business Partner, preservando seu registro e histórico no banco de dados.

### Decisão de negócio

A exclusão física poderia comprometer a rastreabilidade e a integridade histórica de relacionamentos existentes ou futuros.

Por esse motivo, a operação foi modelada como **inativação lógica**.

Após sua execução:

```text
IsActive      = false
DeactivatedAt = data/hora da inativação
```

Os demais dados permanecem preservados.

### Identificador utilizado

```text
78f21006-1bc4-4543-9954-10646b8032f6
```

### Resultado esperado

- retorno HTTP `204 No Content`;
- preservação física do registro;
- `IsActive = false`;
- preenchimento de `DeactivatedAt`;
- manutenção dos demais dados.

### Evidência — Inativação via Swagger

<img width="900" alt="Evidência da inativação de Business Partner via DELETE com respostas 204 e 404 documentadas no Swagger" src="https://github.com/user-attachments/assets/dcfb6760-48be-4579-b17d-0bc7a65bc051" />

A execução retornou HTTP `204 No Content`.

### Evidência — Consulta após a inativação

<img width="900" alt="Evidência da consulta do Business Partner após a inativação lógica" src="https://github.com/user-attachments/assets/2e4540db-9f4d-4de5-8b85-593357f46b8d" />

A consulta posterior retornou HTTP `200 OK`, apresentando:

- `isActive: false`;
- `deactivatedAt` preenchido.

### Evidência — Persistência no SQL Server

<img width="900" alt="Evidência da persistência da inativação do Business Partner no SQL Server" src="https://github.com/user-attachments/assets/301c3201-ce7f-44c5-bf99-e2662960acf6" />

A consulta confirmou:

```text
IsActive = 0
DeactivatedAt = 2026-08-26 21:26:37.1372877
```

O identificador e os demais dados cadastrais permaneceram preservados.

### Resultado obtido

**Resultado: inativação lógica validada com sucesso de ponta a ponta.**

---

# Validação Funcional — PhoneNumber

A validação dos telefones comprova o funcionamento do relacionamento **1:N** entre `BusinessPartner` e `PhoneNumber`.

As operações permanecem subordinadas ao Business Partner:

```text
BusinessPartner
      │
      └── PhoneNumbers
```

---

## Cenário 7 — Inclusão de PhoneNumber

### Endpoint

```http
POST /api/BusinessPartners/{id}/phone-numbers
```

### Business Partner utilizado

```text
e38a060b-1cd5-4a41-b780-cbd6727941c5
```

### Dados utilizados

```json
{
  "type": 1,
  "number": "21999999999"
}
```

O valor `1` corresponde a:

```text
Mobile
```

### Resultado esperado

- retorno HTTP `200 OK`;
- geração de identificador para o telefone;
- associação ao Business Partner;
- inclusão na coleção `phoneNumbers`;
- persistência no SQL Server.

### Evidência — Inclusão via Swagger

<img width="900" alt="Inclusão de telefone via Swagger" src="https://github.com/user-attachments/assets/5b6aec62-e7b1-46bc-9ac8-df7a7e9dc863" />

### Resultado obtido

A operação retornou HTTP `200 OK`.

O telefone passou a fazer parte da coleção `phoneNumbers` do Business Partner.

---

## Cenário 8 — Recuperação do Telefone pela Consulta do Business Partner

Após a inclusão, foi realizada uma nova consulta:

```http
GET /api/BusinessPartners/{id}
```

utilizando o mesmo identificador.

### Evidência

<img width="900" alt="Consulta do Business Partner após inclusão do telefone" src="https://github.com/user-attachments/assets/b30bc19d-de65-43e0-a634-dfb1a629ba3e" />

### Resultado obtido

A operação retornou HTTP `200 OK`.

O telefone anteriormente incluído foi recuperado na coleção `phoneNumbers`, confirmando que a associação permaneceu disponível em uma nova requisição.

**Resultado: recuperação do telefone através do agregado validada com sucesso.**

---

## Cenário 9 — Persistência de PhoneNumber no SQL Server

### Objetivo

Confirmar a persistência física do telefone e sua associação ao Business Partner.

### Consulta utilizada

```sql
SELECT
    p.Id,
    p.Type,
    p.Number,
    p.BusinessPartnerId
FROM dbo.PhoneNumbers p
WHERE p.BusinessPartnerId = 'e38a060b-1cd5-4a41-b780-cbd6727941c5';
```

### Evidência

<img width="900" alt="Persistência do telefone no SQL Server" src="https://github.com/user-attachments/assets/debc7766-4fc1-4716-a474-c4024d980e99" />

### Resultado obtido

A consulta retornou o telefone persistido com:

```text
Type              = 1
Number            = 21999999999
BusinessPartnerId = E38A060B-1CD5-4A41-B780-CBD6727941C5
```

O `BusinessPartnerId` corresponde ao Business Partner utilizado durante os testes.

**Resultado: persistência e relacionamento 1:N validados com sucesso.**

---

## Cenário 10 — Consulta Individual de PhoneNumber

### Endpoint

```http
GET /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

### Objetivo

Validar a recuperação individual de um telefone pertencente ao Business Partner.

### Resultado esperado

- retorno HTTP `200 OK`;
- recuperação do telefone correto;
- preservação de `Id`, `Type` e `Number`;
- retorno `404 Not Found` quando o telefone não for localizado no agregado.

### Evidência — Consulta via Swagger

> **INSERIR AQUI A EVIDÊNCIA DO GET INDIVIDUAL DE PHONENUMBER**

### Resultado

Este cenário será complementado com a evidência funcional correspondente.

A operação já possui cobertura automatizada na suíte da API.

---

## Cenário 11 — Atualização de PhoneNumber

### Endpoint

```http
PUT /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

### Objetivo

Validar a alteração do tipo e/ou número de um telefone existente e confirmar sua persistência.

### Exemplo de requisição

```json
{
  "type": 2,
  "number": "2133334444"
}
```

O valor `2` corresponde a:

```text
Residential
```

### Resultado esperado

- retorno HTTP `200 OK`;
- preservação do identificador do telefone;
- atualização de `Type`;
- atualização de `Number`;
- persistência das alterações no SQL Server.

### Evidência — Atualização via Swagger

> **INSERIR AQUI A EVIDÊNCIA DO PUT DE PHONENUMBER**

### Evidência — Persistência no SQL Server

> **INSERIR AQUI A EVIDÊNCIA DA ATUALIZAÇÃO DO PHONENUMBER NO SQL SERVER**

### Resultado

Este cenário será complementado após a captura das evidências funcionais.

A operação já possui cobertura automatizada nas camadas correspondentes.

---

## Cenário 12 — Remoção de PhoneNumber

### Endpoint

```http
DELETE /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

### Objetivo

Validar a remoção física de um telefone pertencente ao Business Partner.

Diferentemente do `BusinessPartner`, que utiliza inativação lógica, a remoção de `PhoneNumber` representa exclusão física da entidade dependente.

### Resultado esperado

- retorno HTTP `204 No Content`;
- remoção do telefone da coleção;
- exclusão do registro da tabela `PhoneNumbers`;
- consulta posterior retornando `404 Not Found`.

### Evidência — Remoção via Swagger

> **INSERIR AQUI A EVIDÊNCIA DO DELETE DE PHONENUMBER**

### Evidência — Consulta após a remoção

> **INSERIR AQUI A EVIDÊNCIA DO GET RETORNANDO 404 NOT FOUND**

### Evidência — SQL Server

> **INSERIR AQUI A EVIDÊNCIA CONFIRMANDO A AUSÊNCIA DO REGISTRO EM PHONENUMBERS**

### Resultado

Este cenário será complementado após a captura das evidências funcionais.

A persistência desse comportamento já foi validada através dos testes automatizados.

---

## Validação Automatizada da Remoção

Durante a implementação do `DELETE` de telefone, o teste automatizado identificou um comportamento importante na persistência.

A configuração inicial:

```csharp
DeleteBehavior.Restrict
```

não permitia que o Entity Framework Core persistisse corretamente a remoção de uma entidade dependente pertencente a uma relação obrigatória.

O teste expôs a falha durante `SaveChangesAsync`.

Após a análise, o relacionamento foi ajustado para:

```csharp
DeleteBehavior.ClientCascade
```

A suíte completa foi executada novamente após a alteração:

```text
53 testes executados
53 testes aprovados
0 falhas
```

A decisão técnica está documentada em detalhes na página **Decisões Técnicas — Persistência e Remoção de Telefones**.

---

## Resultado Geral da Validação

Os fluxos funcionais já documentados comprovam:

```text
BusinessPartner
      │
      ├── POST
      ├── GET
      ├── GET All
      ├── PUT
      └── DELETE → inativação lógica

PhoneNumber
      │
      ├── POST
      ├── GET
      ├── PUT
      └── DELETE → remoção física
```

As validações realizadas confirmam:

- criação e persistência de Business Partner;
- consulta por identificador;
- listagem;
- atualização cadastral;
- inativação lógica;
- preservação histórica após a inativação;
- relacionamento **1:N**;
- inclusão e persistência de telefone;
- recuperação dos telefones associados;
- cobertura automatizada do CRUD de `PhoneNumber`;
- comportamento correto da remoção da entidade dependente;
- integração entre API, Application, Domain, Infrastructure e SQL Server.

A suíte completa encontra-se atualmente em:

```text
53 testes executados
53 testes aprovados
0 falhas
0 ignorados
```

As evidências funcionais de **consulta individual, atualização e remoção de PhoneNumber** serão incorporadas a esta página após sua execução e captura no Swagger e no SQL Server.