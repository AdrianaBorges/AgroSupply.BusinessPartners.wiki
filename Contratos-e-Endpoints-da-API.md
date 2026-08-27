# Contratos e Endpoints da API

A API do projeto **AgroSupply.BusinessPartners** disponibiliza operações REST para gerenciamento de Business Partners e seus números de telefone.

Esta página apresenta uma visão funcional dos contratos HTTP da aplicação.

A especificação técnica completa e interativa dos endpoints é disponibilizada através do **Swagger/OpenAPI**.

---

## Visão Geral

Atualmente a API disponibiliza nove operações:

| Método | Endpoint | Finalidade | Sucesso |
| --- | --- | --- | --- |
| POST | `/api/BusinessPartners` | Criar Business Partner | `201 Created` |
| GET | `/api/BusinessPartners` | Listar Business Partners | `200 OK` |
| GET | `/api/BusinessPartners/{id}` | Consultar Business Partner por identificador | `200 OK` |
| PUT | `/api/BusinessPartners/{id}` | Atualizar Business Partner | `200 OK` |
| DELETE | `/api/BusinessPartners/{id}` | Inativar Business Partner | `204 No Content` |
| POST | `/api/BusinessPartners/{id}/phone-numbers` | Associar telefone ao Business Partner | `200 OK` |
| GET | `/api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}` | Consultar telefone | `200 OK` |
| PUT | `/api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}` | Atualizar telefone | `200 OK` |
| DELETE | `/api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}` | Remover telefone | `204 No Content` |

Os endpoints estão concentrados no:

`BusinessPartnersController`

A estrutura das rotas de telefone representa `PhoneNumber` como um recurso pertencente ao `BusinessPartner`, refletindo o relacionamento **1:N** definido no domínio.

---

## Criar Business Partner

### Endpoint

```http
POST /api/BusinessPartners
```

### Contrato

A requisição utiliza:

`CreateBusinessPartnerRequest`

Exemplo:

```json
{
  "name": "Agro Supply Ltda",
  "cpf": "12345678901",
  "birthDate": "1990-05-15T00:00:00"
}
```

### Respostas

| Código | Resultado |
| ---: | --- |
| `201 Created` | Business Partner criado com sucesso |
| `400 Bad Request` | Dados da requisição inválidos |

Após a criação, a API retorna o Business Partner criado.

A operação utiliza `CreatedAtAction`, permitindo que a resposta represente semanticamente a criação de um novo recurso.

---

## Listar Business Partners

### Endpoint

```http
GET /api/BusinessPartners
```

### Resposta

| Código | Resultado |
| ---: | --- |
| `200 OK` | Coleção de Business Partners |

A operação retorna os Business Partners disponíveis na persistência.

---

## Consultar Business Partner por Identificador

### Endpoint

```http
GET /api/BusinessPartners/{id}
```

O parâmetro `id` utiliza um identificador no formato `Guid`.

Exemplo:

```http
GET /api/BusinessPartners/e38a060b-1cd5-4a41-b780-cbd6727941c5
```

### Respostas

| Código | Resultado |
| ---: | --- |
| `200 OK` | Business Partner encontrado |
| `404 Not Found` | Identificador não localizado |

Quando encontrado, o retorno contém os dados do Business Partner e seus telefones associados.

---

## Atualizar Business Partner

### Endpoint

```http
PUT /api/BusinessPartners/{id}
```

### Contrato

A requisição utiliza:

`UpdateBusinessPartnerRequest`

Exemplo:

```json
{
  "name": "Agro Supply Atualizada Ltda",
  "cpf": "12345678901",
  "birthDate": "1990-05-15T00:00:00"
}
```

### Respostas

| Código | Resultado |
| ---: | --- |
| `200 OK` | Business Partner atualizado |
| `400 Bad Request` | Dados da requisição inválidos |
| `404 Not Found` | Business Partner não encontrado |

---

## Inativar Business Partner

### Endpoint

```http
DELETE /api/BusinessPartners/{id}
```

Embora seja utilizado o verbo HTTP `DELETE`, a operação implementa uma **inativação lógica**.

O Business Partner não é removido fisicamente da base.

Seu estado passa a representar:

```text
IsActive      = false
DeactivatedAt = data/hora da inativação
```

### Respostas

| Código | Resultado |
| ---: | --- |
| `204 No Content` | Business Partner inativado |
| `404 Not Found` | Business Partner não encontrado |

Uma consulta posterior pelo mesmo identificador continua recuperando o registro, permitindo preservar seu histórico.

---

## Associar Telefone

### Endpoint

```http
POST /api/BusinessPartners/{id}/phone-numbers
```

A operação adiciona um novo número de telefone ao Business Partner informado.

### Contrato

A requisição utiliza:

`AddPhoneNumberRequest`

Exemplo:

```json
{
  "type": 1,
  "number": "21999999999"
}
```

### Tipos de Telefone

O campo `type` utiliza o enum `PhoneNumberType`.

| Valor | Tipo | Representação funcional |
| ---: | --- | --- |
| `1` | `Mobile` | Celular |
| `2` | `Residential` | Residencial |
| `3` | `Commercial` | Comercial |

A nomenclatura técnica permanece em inglês, enquanto os três valores representam os tipos definidos pelo modelo funcional da aplicação.

### Respostas

| Código | Resultado |
| ---: | --- |
| `200 OK` | Telefone associado ao Business Partner |
| `400 Bad Request` | Dados da requisição inválidos |
| `404 Not Found` | Business Partner não encontrado |

Após a operação, o telefone passa a fazer parte da coleção `PhoneNumbers` do Business Partner e é persistido através do relacionamento **1:N**.

---

## Consultar Telefone

### Endpoint

```http
GET /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

A operação recupera um telefone específico pertencente ao Business Partner informado.

Os parâmetros `id` e `phoneNumberId` utilizam identificadores no formato `Guid`.

### Respostas

| Código | Resultado |
| ---: | --- |
| `200 OK` | Telefone encontrado |
| `404 Not Found` | Business Partner ou telefone não encontrado |

Quando localizado, o recurso retornado contém:

```json
{
  "id": "7dbe9e4d-d074-4f73-a62d-56cceacda31d",
  "type": 1,
  "number": "21999999999"
}
```

A consulta é realizada dentro do contexto do agregado `BusinessPartner`, preservando a associação entre as entidades.

---

## Atualizar Telefone

### Endpoint

```http
PUT /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

A operação atualiza o tipo e o número de um telefone pertencente ao Business Partner.

### Contrato

A requisição utiliza:

`UpdatePhoneNumberRequest`

Exemplo:

```json
{
  "type": 2,
  "number": "2133334444"
}
```

Nesse exemplo, o telefone passa a ser classificado como `Residential`.

### Respostas

| Código | Resultado |
| ---: | --- |
| `200 OK` | Telefone atualizado |
| `400 Bad Request` | Dados da requisição inválidos |
| `404 Not Found` | Business Partner ou telefone não encontrado |

A atualização é delegada ao agregado `BusinessPartner`, que localiza o telefone correspondente e solicita à própria entidade `PhoneNumber` a atualização de seu estado.

---

## Remover Telefone

### Endpoint

```http
DELETE /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

Diferentemente da operação `DELETE` aplicada ao `BusinessPartner`, a remoção de `PhoneNumber` representa uma **exclusão física da entidade dependente**.

### Respostas

| Código | Resultado |
| ---: | --- |
| `204 No Content` | Telefone removido |
| `404 Not Found` | Business Partner ou telefone não encontrado |

Após uma remoção bem-sucedida, uma consulta ao mesmo telefone retorna:

```http
404 Not Found
```

O comportamento é protegido por teste automatizado de integração, garantindo que a remoção seja efetivamente refletida na persistência.

A estratégia utilizada pelo Entity Framework Core para persistir essa operação está documentada na página **Decisões Técnicas — Persistência e Remoção de Telefones**.

---

## CRUD das Entidades

Com a evolução dos endpoints de telefone, as duas entidades principais da proposta possuem operações de manutenção através da API.

### BusinessPartner

```text
POST    /api/BusinessPartners
GET     /api/BusinessPartners
GET     /api/BusinessPartners/{id}
PUT     /api/BusinessPartners/{id}
DELETE  /api/BusinessPartners/{id}
```

### PhoneNumber

```text
POST    /api/BusinessPartners/{id}/phone-numbers
GET     /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
PUT     /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
DELETE  /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

`PhoneNumber` permanece modelado como parte do agregado `BusinessPartner`. Por esse motivo, suas rotas permanecem subordinadas ao identificador do Business Partner ao qual pertence.

---

## Contratos da API

Os contratos de entrada permanecem separados das entidades de domínio.

Atualmente são utilizados:

```text
Contracts
│
└── BusinessPartners
    ├── CreateBusinessPartnerRequest
    ├── UpdateBusinessPartnerRequest
    ├── AddPhoneNumberRequest
    └── UpdatePhoneNumberRequest
```

Essa separação evita utilizar diretamente as entidades de domínio como modelos de entrada HTTP.

Dessa forma, alterações no contrato da API não precisam necessariamente modificar a representação interna do domínio.

---

## Códigos HTTP

A API utiliza códigos HTTP de acordo com o resultado das operações.

| Código | Significado | Utilização |
| ---: | --- | --- |
| `200` | OK | Consultas, atualizações e associação de telefone |
| `201` | Created | Criação de Business Partner |
| `204` | No Content | Inativação de Business Partner e remoção de telefone |
| `400` | Bad Request | Requisição inválida |
| `404` | Not Found | Business Partner ou telefone não encontrado |

Os códigos esperados também são declarados nos endpoints através de `ProducesResponseType`, permitindo que façam parte da especificação OpenAPI gerada pela aplicação.

---

## Swagger / OpenAPI

A documentação técnica completa dos contratos está disponível através do Swagger UI durante a execução da API:

```text
/swagger
```

O documento OpenAPI também pode ser consultado diretamente através de:

```text
/swagger/v1/swagger.json
```

A documentação gerada apresenta:

- endpoints;
- parâmetros;
- contratos de entrada;
- schemas;
- descrições das operações;
- códigos HTTP esperados.

Os comentários XML presentes no código são incorporados automaticamente à especificação OpenAPI.

Com a evolução do CRUD de `PhoneNumber`, o Swagger passa a apresentar também as operações de consulta, atualização e remoção de telefones.

Mais detalhes sobre essa configuração estão disponíveis na página **Documentação da API — Swagger e OpenAPI** desta Wiki.

---

## Separação de Responsabilidades

O fluxo de uma operação HTTP segue a separação arquitetural adotada no projeto:

```text
HTTP Request
     │
     ▼
Controller
     │
     ▼
Use Case
     │
     ▼
Domain
     │
     ▼
Repository
     │
     ▼
Persistence
```

O Controller permanece responsável pelo contrato HTTP, enquanto os casos de uso coordenam a operação e o domínio mantém os comportamentos de negócio.

Essa separação evita concentrar regras de negócio na camada de apresentação da API.

No CRUD de telefones, essa divisão permanece explícita:

```text
Controller
    ↓
PhoneNumber Use Case
    ↓
BusinessPartner
    ↓
PhoneNumber
    ↓
Repository
```

A Application coordena o fluxo sem depender diretamente do Entity Framework Core.

---

## Testes dos Endpoints

Os principais fluxos HTTP possuem cobertura automatizada no projeto:

`AgroSupply.BusinessPartners.Api.Tests`

Entre os cenários cobertos estão:

- criação;
- consulta por identificador;
- listagem;
- atualização;
- inativação lógica;
- consulta após inativação;
- associação de telefone;
- consulta de telefone;
- atualização de telefone;
- remoção de telefone;
- confirmação da remoção através de consulta posterior;
- retorno `404 Not Found` para recursos inexistentes.

Atualmente o projeto `Api.Tests` possui **15 testes automatizados**, todos aprovados.

A suíte completa da solução possui **53 testes aprovados**, sem falhas.

---

## Resultado

Os contratos HTTP foram mantidos simples e alinhados às responsabilidades da aplicação.

A API disponibiliza atualmente o seguinte fluxo para Business Partners:

```text
Criar
  ↓
Consultar
  ↓
Listar
  ↓
Atualizar
  ↓
Associar Telefone
  ↓
Inativar
```

Os telefones associados possuem seu próprio ciclo de manutenção dentro do agregado:

```text
Adicionar
   ↓
Consultar
   ↓
Atualizar
   ↓
Remover
```

Dessa forma, a solução disponibiliza operações de CRUD para as duas entidades principais, preservando o relacionamento **1:N** entre `BusinessPartner` e `PhoneNumber`.

A documentação detalhada permanece integrada ao código através de Swagger/OpenAPI, enquanto esta página fornece uma visão funcional dos recursos disponibilizados pela aplicação.

**Estado atual: 9 operações REST documentadas e 53 testes automatizados aprovados.**