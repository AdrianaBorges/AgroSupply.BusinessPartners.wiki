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

A entidade `BusinessPartner` representa o principal conceito de negócio da solução e funciona como entidade principal do agregado.

Além dos comportamentos relacionados aos dados cadastrais e à inativação lógica, o `BusinessPartner` controla as operações relacionadas aos seus telefones:

- inclusão;
- consulta;
- atualização;
- remoção.

`PhoneNumber` representa os números de telefone associados ao Business Partner e possui comportamento próprio para atualização de seus dados.

Os tipos de telefone definidos no domínio são:

- `Mobile`;
- `Residential`;
- `Commercial`.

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
- `GetPhoneNumberFromBusinessPartnerUseCase`
- `UpdatePhoneNumberFromBusinessPartnerUseCase`
- `RemovePhoneNumberFromBusinessPartnerUseCase`

A camada também contém a abstração:

`IBusinessPartnerRepository`

A definição da interface de persistência na camada de aplicação permite que os casos de uso dependam de uma abstração, e não diretamente da implementação responsável pelo acesso ao banco de dados.

As operações relacionadas a `PhoneNumber` continuam utilizando o agregado `BusinessPartner`, sem introduzir um repositório independente para a entidade dependente.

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

O relacionamento entre `BusinessPartner` e `PhoneNumber` utiliza `DeleteBehavior.ClientCascade`, permitindo que a remoção explícita de um telefone da coleção do agregado seja corretamente refletida pelo Entity Framework Core durante a persistência.

Essa configuração mantém o comportamento de persistência na Infrastructure, sem introduzir dependências do Entity Framework Core no domínio ou na Application.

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
- `UpdatePhoneNumberRequest`

A composição das dependências da aplicação é realizada no `Program.cs`.

Atualmente são disponibilizadas **9 operações REST**, contemplando o gerenciamento do Business Partner e o CRUD dos telefones pertencentes ao agregado.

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

O mesmo princípio é aplicado às operações de consulta, atualização e remoção de telefone.

Por exemplo, na remoção:

```text
DELETE /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
                    │
                    ▼
BusinessPartnersController
                    │
                    ▼
RemovePhoneNumberFromBusinessPartnerUseCase
                    │
                    ▼
BusinessPartner.RemovePhoneNumber(...)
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

Dessa forma, o Controller não concentra regras de negócio e os casos de uso não conhecem os detalhes de persistência no SQL Server.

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

Os casos de uso também são registrados no ponto de composição, mantendo a criação das dependências fora das classes que as utilizam.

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

`BusinessPartner` funciona como entidade principal do agregado e controla as operações relacionadas aos telefones:

```text
BusinessPartner
      │
      ├── AddPhoneNumber(...)
      ├── GetPhoneNumber(...)
      ├── UpdatePhoneNumber(...)
      └── RemovePhoneNumber(...)
```

Essa decisão mantém as alterações da coleção dentro do domínio e evita que componentes externos manipulem diretamente os telefones associados.

Na persistência, o relacionamento é representado através da chave estrangeira `BusinessPartnerId`.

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

### Estratégia de remoção

A solução diferencia a estratégia utilizada para as duas entidades:

| Entidade | Estratégia |
| --- | --- |
| `BusinessPartner` | Inativação lógica |
| `PhoneNumber` | Remoção física explícita |

A inativação do `BusinessPartner` preserva o registro e seu histórico através de `IsActive` e `DeactivatedAt`.

Já a remoção de `PhoneNumber` retira a entidade dependente da coleção do agregado e é persistida pelo Entity Framework Core.

O relacionamento utiliza:

```csharp
DeleteBehavior.ClientCascade
```

Essa configuração permite que o Entity Framework Core trate corretamente a remoção da entidade dependente quando o agregado está carregado e rastreado pelo contexto, sem transferir essa responsabilidade para o domínio.

A justificativa completa está registrada na página **Decisões Técnicas — Persistência e Remoção de Telefones**.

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
| Domain.Tests | 22 |
| Application.Tests | 16 |
| Api.Tests | 15 |
| **Total** | **53** |

Todos os **53 testes automatizados estão aprovados**, sem falhas.

A evolução da suíte acompanhou a própria evolução funcional:

```text
26 testes
    ↓
36 testes
    ↓
53 testes
```

A etapa mais recente adicionou cobertura para consulta, atualização e remoção de `PhoneNumber`, completando a proteção automatizada das operações implementadas para a entidade.

---

## Decisões Arquiteturais

Durante o desenvolvimento foram adotadas decisões com o objetivo de manter equilíbrio entre qualidade arquitetural, clareza e simplicidade.

### Clean Architecture sem overengineering

A solução aplica separação de responsabilidades e inversão de dependência sem introduzir abstrações ou componentes que não apresentem necessidade concreta para o escopo atual.

A arquitetura deve apoiar o domínio e a manutenção da aplicação, e não adicionar complexidade apenas para reproduzir um modelo arquitetural.

### Domínio independente

As entidades de domínio não dependem de ASP.NET Core, Entity Framework Core ou SQL Server.

Isso mantém as regras de negócio isoladas dos detalhes tecnológicos utilizados pelas camadas externas.

### BusinessPartner como agregado

`BusinessPartner` permanece como entidade principal do agregado.

Os telefones são gerenciados através de comportamentos explícitos do Business Partner, mantendo a coleção protegida contra manipulação direta pelas camadas externas.

Essa decisão foi mantida mesmo após a evolução para o CRUD completo de `PhoneNumber`.

Não foi criado um agregado ou repositório independente para telefone apenas para atender às novas operações.

### Casos de uso explícitos

Cada operação principal possui um caso de uso específico.

As operações relacionadas a telefone seguem o mesmo princípio:

```text
AddPhoneNumberToBusinessPartnerUseCase
GetPhoneNumberFromBusinessPartnerUseCase
UpdatePhoneNumberFromBusinessPartnerUseCase
RemovePhoneNumberFromBusinessPartnerUseCase
```

Essa decisão torna as responsabilidades mais claras e permite testar a camada Application independentemente da exposição HTTP.

### Repository como abstração de persistência

A camada Application depende de `IBusinessPartnerRepository`, enquanto sua implementação concreta, `BusinessPartnerRepository`, permanece na Infrastructure.

Assim, os casos de uso não precisam conhecer Entity Framework Core ou SQL Server.

O mesmo repositório permanece responsável pela persistência do agregado e seus telefones.

### Inativação lógica

A remoção de Business Partner foi modelada como **inativação lógica**, e não como exclusão física.

Após a operação, o registro permanece persistido com:

- `IsActive = false`;
- `DeactivatedAt` preenchido;
- demais informações cadastrais preservadas.

Essa decisão mantém a rastreabilidade e o histórico do parceiro de negócios.

### Remoção física de PhoneNumber

A remoção de um telefone possui semântica diferente.

Quando explicitamente removido através do agregado, o `PhoneNumber` deixa de existir na persistência.

Essa distinção mantém:

```text
BusinessPartner → histórico preservado
PhoneNumber     → remoção física explícita
```

### DeleteBehavior.ClientCascade

Durante a implementação da remoção de telefones, os testes automatizados identificaram que `DeleteBehavior.Restrict` não permitia que o Entity Framework Core tratasse corretamente o rompimento da relação obrigatória ao remover um telefone da coleção.

A configuração foi alterada para:

```csharp
DeleteBehavior.ClientCascade
```

A decisão mantém o comportamento específico de persistência na Infrastructure e permite que a intenção expressa pelo domínio seja corretamente refletida no banco.

### Relacionamento Business Partner → Phone Numbers

O telefone foi modelado dentro do contexto do Business Partner através de um relacionamento **1:N**.

A inclusão, consulta, atualização e remoção são realizadas no contexto do agregado.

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

A evolução do CRUD de telefones seguiu o mesmo princípio: comportamento de domínio, caso de uso, exposição HTTP e testes foram incorporados de forma incremental.

---

## Resultado Arquitetural

A arquitetura resultante mantém:

- regras de negócio concentradas no domínio;
- `BusinessPartner` como entidade principal do agregado;
- gerenciamento dos telefones através do agregado;
- casos de uso isolados na Application;
- persistência encapsulada na Infrastructure;
- contratos HTTP concentrados na API;
- dependências controladas através de abstrações;
- evolução do banco versionada por migrations;
- inativação lógica de Business Partner;
- remoção física explícita de PhoneNumber;
- estratégia `ClientCascade` restrita à responsabilidade de persistência;
- documentação automática através de Swagger/OpenAPI;
- **9 operações REST** disponibilizadas;
- testes automatizados distribuídos pelas principais camadas;
- **53 testes executados e 53 aprovados**.

A solução permanece simples para o escopo atual, mas possui separação suficiente para permitir novas evoluções sem criar acoplamento direto entre regras de negócio, exposição HTTP e detalhes de persistência.

A evolução do CRUD de `PhoneNumber` preservou essa arquitetura: novas operações foram adicionadas sem romper os limites existentes entre Domain, Application, Infrastructure e API.