# Contratos e Endpoints da API

A API do projeto **AgroSupply.BusinessPartners** disponibiliza operações REST para gerenciamento de Business Partners e seus números de telefone.

Esta página apresenta uma visão funcional dos contratos HTTP da aplicação.

A especificação técnica completa e interativa dos endpoints é disponibilizada através do **Swagger/OpenAPI**.

---

## Visão Geral

Atualmente a API disponibiliza seis operações:

| Método | Endpoint | Finalidade | Sucesso |
| --- | --- | --- | --- |
| POST | `/api/BusinessPartners` | Criar Business Partner | `201 Created` |
| GET | `/api/BusinessPartners` | Listar Business Partners | `200 OK` |
| GET | `/api/BusinessPartners/{id}` | Consultar Business Partner por identificador | `200 OK` |
| PUT | `/api/BusinessPartners/{id}` | Atualizar Business Partner | `200 OK` |
| DELETE | `/api/BusinessPartners/{id}` | Inativar Business Partner | `204 No Content` |
| POST | `/api/BusinessPartners/{id}/phone-numbers` | Associar telefone ao Business Partner | `200 OK` |

Os endpoints estão concentrados no:

`BusinessPartnersController`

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

| Valor | Tipo |
| ---: | --- |
| `1` | Mobile |
| `2` | Landline |
| `3` | Other |

### Respostas

| Código | Resultado |
| ---: | --- |
| `200 OK` | Telefone associado ao Business Partner |
| `400 Bad Request` | Dados da requisição inválidos |
| `404 Not Found` | Business Partner não encontrado |

Após a operação, o telefone passa a fazer parte da coleção `PhoneNumbers` do Business Partner e é persistido através do relacionamento 1:N.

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
    └── AddPhoneNumberRequest
```

Essa separação evita utilizar diretamente as entidades de domínio como modelos de entrada HTTP.

Dessa forma, alterações no contrato da API não precisam necessariamente modificar a representação interna do domínio.

---

## Códigos HTTP

A API utiliza códigos HTTP de acordo com o resultado das operações.

| Código | Significado | Utilização |
| ---: | --- | --- |
| `200` | OK | Consulta, atualização e associação de telefone |
| `201` | Created | Criação de Business Partner |
| `204` | No Content | Inativação realizada |
| `400` | Bad Request | Requisição inválida |
| `404` | Not Found | Business Partner não encontrado |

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
- retorno `404 Not Found` para identificadores inexistentes.

Atualmente o projeto `Api.Tests` possui **9 testes automatizados**, todos aprovados.

A suíte completa da solução possui **36 testes aprovados**.

---

## Resultado

Os contratos HTTP foram mantidos simples e alinhados às responsabilidades da aplicação.

A API disponibiliza operações para todo o fluxo implementado no desafio:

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

A documentação detalhada permanece integrada ao código através de Swagger/OpenAPI, enquanto esta página fornece uma visão funcional dos recursos disponibilizados pela aplicação.