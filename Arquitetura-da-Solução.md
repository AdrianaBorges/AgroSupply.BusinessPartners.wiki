# Arquitetura da Solução

O projeto **AgroSupply.BusinessPartners** foi estruturado com separação clara de responsabilidades, utilizando princípios de **Clean Architecture** e **Domain-Driven Design (DDD)** de forma pragmática, evitando complexidade desnecessária para o escopo da solução.

A arquitetura foi organizada para manter as regras de negócio independentes dos detalhes de infraestrutura, persistência e exposição HTTP.

---

## Visão Geral

A solução está dividida em quatro projetos principais e três projetos de testes:

```text
AgroSupply.BusinessPartners
│
├── src
│   ├── AgroSupply.BusinessPartners.Api
│   ├── AgroSupply.BusinessPartners.Application
│   ├── AgroSupply.BusinessPartners.Domain
│   └── AgroSupply.BusinessPartners.Infrastructure
│
└── tests
    ├── AgroSupply.BusinessPartners.Api.Tests
    ├── AgroSupply.BusinessPartners.Application.Tests
    └── AgroSupply.BusinessPartners.Domain.Tests
```

Essa separação permite que cada camada possua uma responsabilidade específica e que as dependências permaneçam controladas.

---

## Camadas da Aplicação

### Domain

O projeto `AgroSupply.BusinessPartners.Domain` contém o núcleo das regras de negócio.

Atualmente são definidos:

**Entities**

- `BusinessPartner`
- `PhoneNumber`

**Enums**

- `PhoneNumberType`

A entidade `BusinessPartner` representa o principal conceito de negócio da solução e concentra comportamentos relacionados aos seus dados cadastrais, inativação e associação de telefones.

`PhoneNumber` representa os números de telefone associados ao Business Partner.

O domínio permanece independente de detalhes relacionados a HTTP, banco de dados ou Entity Framework Core.

---

### Application

O projeto `AgroSupply.BusinessPartners.Application` coordena os casos de uso da aplicação.

Os casos de uso atualmente implementados são:

- `CreateBusinessPartnerUseCase`
- `GetBusinessPartnerByIdUseCase`
- `GetAllBusinessPartnersUseCase`
- `UpdateBusinessPartnerUseCase`
- `DeactivateBusinessPartnerUseCase`
- `AddPhoneNumberToBusinessPartnerUseCase`

A camada também contém a abstração:

`IBusinessPartnerRepository`

A definição da interface de persistência na camada de aplicação permite que os casos de uso dependam de uma abstração, e não diretamente da implementação responsável pelo acesso ao banco de dados.

---

### Infrastructure

O projeto `AgroSupply.BusinessPartners.Infrastructure` contém os detalhes técnicos relacionados à persistência.

Sua estrutura atual inclui:

**Persistence**

- `BusinessPartnersDbContext`

**Configurations**

- `BusinessPartnerConfiguration`
- `PhoneNumberConfiguration`

**Repositories**

- `BusinessPartnerRepository`

**Migrations**

- criação inicial da estrutura;
- inclusão de `DeactivatedAt`;
- inclusão da estrutura de `PhoneNumbers`.

O acesso aos dados é realizado através do **Entity Framework Core 8**, utilizando **SQL Server**.

A implementação `BusinessPartnerRepository` concretiza o contrato `IBusinessPartnerRepository` definido pela camada Application.

---

### API

O projeto `AgroSupply.BusinessPartners.Api` representa a camada de entrada da aplicação.

É responsável por:

- disponibilizar os endpoints REST;
- receber os contratos HTTP;
- encaminhar as operações aos casos de uso;
- produzir os códigos de resposta HTTP;
- configurar a injeção de dependências;
- disponibilizar a documentação Swagger/OpenAPI.

A API contém atualmente:

**Controller**

- `BusinessPartnersController`

**Contracts**

- `CreateBusinessPartnerRequest`
- `UpdateBusinessPartnerRequest`
- `AddPhoneNumberRequest`

A composição das dependências da aplicação é realizada no `Program.cs`.

---

## Fluxo de uma Requisição

Uma operação iniciada através da API segue, de forma simplificada, o seguinte fluxo:

```text
HTTP Request
     │
     ▼
    API
     │
     ▼
Application
     │
     ▼
  Domain
     │
     ▼
Repository Abstraction
     │
     ▼
Infrastructure
     │
     ▼
SQL Server
```

Por exemplo, na associação de um telefone:

```text
POST /api/BusinessPartners/{id}/phone-numbers
                    │
                    ▼
BusinessPartnersController
                    │
                    ▼
AddPhoneNumberToBusinessPartnerUseCase
                    │
                    ▼
BusinessPartner.AddPhoneNumber(...)
                    │
                    ▼
IBusinessPartnerRepository
                    │
                    ▼
BusinessPartnerRepository
                    │
                    ▼
Entity Framework Core
                    │
                    ▼
SQL Server
```

Dessa forma, o Controller não concentra a regra de negócio e o caso de uso não conhece os detalhes de persistência no SQL Server.

---

## Direção das Dependências

Um dos princípios adotados é manter as dependências direcionadas para as abstrações e para o núcleo da aplicação.

De forma conceitual:

```text
API ───────────────► Application
 │                       │
 │                       ▼
 │                     Domain
 │
 └──────────────► Infrastructure
                         │
                         ▼
                    Application
```

O projeto `Domain` permanece no núcleo e não depende das camadas externas.

`Application` utiliza o domínio e define as abstrações necessárias para execução dos casos de uso.

`Infrastructure` implementa essas abstrações.

`API` funciona como ponto de composição da aplicação, registrando as implementações através de injeção de dependências.

Exemplo:

```csharp
builder.Services.AddScoped<IBusinessPartnerRepository, BusinessPartnerRepository>();
```

Essa abordagem aplica o princípio de **inversão de dependência**, permitindo que a regra de aplicação permaneça desacoplada da implementação concreta de persistência.

---

## Modelo de Domínio

O relacionamento principal implementado é:

```text
BusinessPartner
      │
      │ 1
      │
      └─────────────── N
                    PhoneNumber
```

Um `BusinessPartner` pode possuir vários números de telefone.

A associação é controlada pelo próprio Business Partner, mantendo o comportamento relacionado ao agregado dentro do domínio.

Na persistência, o relacionamento é representado através da chave estrangeira `BusinessPartnerId` associada ao telefone.

---

## Estratégia de Persistência

A solução utiliza:

- Entity Framework Core 8;
- SQL Server;
- Fluent API para configuração das entidades;
- migrations para evolução do schema;
- Repository para abstração da persistência.

As alterações estruturais do banco são versionadas através das migrations, permitindo que a estrutura necessária para execução da aplicação seja reproduzida de maneira controlada.

Atualmente a evolução do banco contempla:

```text
InitialCreate
      │
      ▼
AddBusinessPartnerDeactivatedAt
      │
      ▼
AddBusinessPartnerPhoneNumbers
```

Dessa forma, a evolução do modelo de dados acompanha a própria evolução funcional da aplicação.

---

## Estratégia de Testes

A arquitetura também é refletida na organização dos testes:

```text
Domain
   │
   └── Domain.Tests

Application
   │
   └── Application.Tests

API
   │
   └── Api.Tests
```

Essa organização permite validar responsabilidades em diferentes níveis.

Os testes de domínio verificam regras e comportamentos das entidades.

Os testes de aplicação validam os casos de uso.

Os testes da API validam os fluxos HTTP e sua integração com as demais camadas.

Atualmente a solução possui:

| Projeto de Testes | Testes |
| --- | ---: |
| Domain.Tests | 17 |
| Application.Tests | 10 |
| Api.Tests | 9 |
| **Total** | **36** |

Todos os **36 testes automatizados estão aprovados**.

---

## Decisões Arquiteturais

Durante o desenvolvimento foram adotadas decisões com o objetivo de manter equilíbrio entre qualidade arquitetural, clareza e simplicidade.

### Clean Architecture sem overengineering

A solução aplica separação de responsabilidades e inversão de dependência sem introduzir abstrações ou componentes que não apresentem necessidade concreta para o escopo atual.

A arquitetura deve apoiar o domínio e a manutenção da aplicação, e não adicionar complexidade apenas para reproduzir um modelo arquitetural.

### Domínio independente

As entidades de domínio não dependem de ASP.NET Core, Entity Framework Core ou SQL Server.

Isso mantém as regras de negócio isoladas dos detalhes tecnológicos utilizados pelas camadas externas.

### Casos de uso explícitos

Cada operação principal possui um caso de uso específico.

Essa decisão torna as responsabilidades mais claras e permite testar a camada Application independentemente da exposição HTTP.

### Repository como abstração de persistência

A camada Application depende de `IBusinessPartnerRepository`, enquanto sua implementação concreta, `BusinessPartnerRepository`, permanece na Infrastructure.

Assim, os casos de uso não precisam conhecer Entity Framework Core ou SQL Server.

### Inativação lógica

A remoção de Business Partner foi modelada como **inativação lógica**, e não como exclusão física.

Após a operação, o registro permanece persistido com:

- `IsActive = false`;
- `DeactivatedAt` preenchido;
- demais informações cadastrais preservadas.

Essa decisão mantém a rastreabilidade e o histórico do parceiro de negócios.

### Relacionamento Business Partner → Phone Numbers

O telefone foi modelado dentro do contexto do Business Partner através de um relacionamento **1:N**.

A associação é realizada pelo comportamento do domínio, mantendo no Business Partner o controle sobre sua coleção de telefones.

### Evolução do banco através de migrations

Alterações estruturais do banco de dados são versionadas através das migrations do Entity Framework Core.

Essa abordagem permite reproduzir e acompanhar a evolução do schema juntamente com a evolução da aplicação.

### Documentação técnica da API

A API utiliza **Swagger/OpenAPI** para geração de documentação técnica dos endpoints.

Comentários XML são incorporados à especificação OpenAPI, permitindo documentar operações, contratos e códigos HTTP diretamente a partir do código-fonte.

A documentação técnica relacionada ao código e à API é mantida em **inglês**, seguindo a nomenclatura utilizada na própria solução.

A documentação explicativa do projeto e as evidências são mantidas em **português (pt-BR)**.

### Desenvolvimento incremental

A solução foi construída e validada progressivamente, seguindo o fluxo:

```text
Domain
  ↓
Domain.Tests
  ↓
Application
  ↓
Application.Tests
  ↓
Infrastructure
  ↓
API
  ↓
Api.Tests
```

As funcionalidades foram acompanhadas por testes automatizados durante sua evolução, reduzindo o risco de regressões à medida que novas responsabilidades foram incorporadas.

---

## Resultado Arquitetural

A arquitetura resultante mantém:

- regras de negócio concentradas no domínio;
- casos de uso isolados na aplicação;
- persistência encapsulada na infraestrutura;
- contratos HTTP concentrados na API;
- dependências controladas através de abstrações;
- evolução do banco versionada por migrations;
- documentação automática através de Swagger/OpenAPI;
- testes automatizados distribuídos pelas principais camadas.

A solução permanece simples para o escopo atual, mas possui separação suficiente para permitir novas evoluções sem criar acoplamento direto entre regras de negócio, exposição HTTP e detalhes de persistência.