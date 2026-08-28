# AgroSupply.BusinessPartners

API REST desenvolvida em **.NET 8** para gerenciamento de parceiros de negócios e relacionamentos comerciais em um contexto B2B.

A solução foi construída de forma incremental, aplicando **orientação a objetos, DDD, Clean Architecture, padrões de projeto, injeção de dependência, persistência com Entity Framework Core, documentação Swagger/OpenAPI e testes automatizados**.

O objetivo da implementação não é apenas disponibilizar operações CRUD, mas demonstrar uma solução organizada, testável, extensível e preparada para evolução.

---

## Diferenciais da Solução

Além dos requisitos funcionais, o projeto explora práticas, frameworks, padrões e recursos que agregam qualidade arquitetural e técnica à entrega.

| Recurso | Aplicação no projeto |
| --- | --- |
| **Clean Architecture** | Separação da solução entre Domain, Application, Infrastructure e API |
| **Domain-Driven Design (DDD)** | Entidades com comportamento, regras e invariantes encapsuladas no domínio |
| **Orientação a Objetos** | Encapsulamento de estado e comportamento nas entidades de domínio |
| **Repository Pattern** | Abstração da persistência através de interfaces na camada Application |
| **Dependency Injection** | Injeção de repositories e casos de uso através do container nativo do ASP.NET Core |
| **Use Cases / Application Services** | Organização explícita dos fluxos de negócio na camada Application |
| **Aggregate** | `BusinessPartner` controla o ciclo de vida dos seus `PhoneNumber` |
| **Entity Framework Core** | Persistência, Fluent API, relacionamentos e migrations |
| **Swagger / OpenAPI** | Documentação interativa dos contratos e respostas HTTP |
| **REST** | Recursos, rotas e códigos HTTP semanticamente adequados |
| **Testes Automatizados** | Cobertura das regras de domínio, casos de uso e contratos da API |
| **Testes de Integração** | Execução real da API através de `WebApplicationFactory` |
| **Isolamento dos Testes** | Banco EF Core InMemory exclusivo para os testes de integração |
| **Evolução B2B** | Modelagem do relacionamento comercial `Supplier → Buyer`, incluindo regras de consistência e ciclo de vida |

### Stack utilizada

- .NET 8
- ASP.NET Core Web API
- Entity Framework Core 8
- SQL Server / LocalDB
- Entity Framework Core InMemory
- Swagger / OpenAPI
- xUnit
- Microsoft.AspNetCore.Mvc.Testing
- Docker
- Git

### Qualidade da entrega

A evolução do projeto foi acompanhada por testes automatizados desde as primeiras regras de domínio até os fluxos de integração da API.

```text
78 testes executados
78 testes aprovados
0 falhas
```

A solução busca demonstrar não apenas o funcionamento de uma API CRUD, mas também decisões de arquitetura, orientação a objetos, separação de responsabilidades, testabilidade e preparação para evolução.

---

## Objetivo

O objetivo do **AgroSupply.BusinessPartners** é disponibilizar uma API para gerenciamento de parceiros de negócios, seus números de telefone e seus relacionamentos comerciais B2B.

A solução contempla atualmente três conceitos principais:

```text
BusinessPartner
      │
      │ 1:N
      ▼
PhoneNumber

BusinessPartner (Supplier)
      │
      │ B2B
      ▼
BusinessPartner (Buyer)
```

`BusinessPartner` permanece como entidade principal responsável pelos seus dados cadastrais e números de telefone.

A evolução B2B introduz `BusinessRelationship`, responsável por representar uma relação comercial entre um parceiro fornecedor (`Supplier`) e um parceiro comprador (`Buyer`).

---

## Arquitetura

A solução está organizada nas seguintes camadas:

- **Domain** — entidades, estados e comportamentos de negócio.
- **Application** — casos de uso e abstrações.
- **Infrastructure** — persistência e implementações técnicas.
- **API** — contratos e exposição dos recursos através de endpoints REST.
- **Tests** — testes automatizados de domínio, aplicação e API.

O fluxo principal segue:

```text
HTTP Request
     ↓
    API
     ↓
Application
     ↓
  Domain
     ↓
Repository
     ↓
Infrastructure
     ↓
SQL Server
```

A arquitetura utiliza princípios de **Clean Architecture e DDD de forma pragmática**, evitando abstrações sem necessidade concreta para o escopo da solução.

---

## Funcionalidades

### BusinessPartner

Estão disponíveis:

- criação;
- consulta por identificador;
- listagem;
- atualização cadastral;
- inativação lógica.

### PhoneNumber

Estão disponíveis:

- inclusão de telefone;
- consulta individual;
- atualização;
- remoção.

Os tipos de telefone suportados são:

```text
Mobile
Residential
Commercial
```

### BusinessRelationship

A evolução B2B adiciona:

- criação de relacionamento comercial entre fornecedor e comprador;
- consulta por identificador;
- desativação lógica;
- validação da existência dos parceiros;
- validação de parceiros ativos;
- bloqueio de relacionamento do parceiro consigo mesmo;
- bloqueio de relacionamento comercial ativo duplicado.

Um relacionamento comercial é criado inicialmente com:

```text
Status = Active
CreatedAt = data/hora da criação
```

Ao ser desativado:

```text
Status = Inactive
DeactivatedAt = data/hora da desativação
```

A desativação é **idempotente**, preservando o histórico e impedindo alterações desnecessárias quando o relacionamento já se encontra inativo.

---

## Regras de Negócio B2B

A criação de um `BusinessRelationship` respeita as seguintes invariantes:

```text
Supplier obrigatório
Buyer obrigatório
Supplier deve existir e estar ativo
Buyer deve existir e estar ativo
Supplier não pode ser igual ao Buyer
Não pode existir outro relacionamento ativo Supplier → Buyer
```

A relação possui direção definida:

```text
Supplier A → Buyer B
```

Os papéis de fornecedor e comprador são semanticamente distintos. Portanto:

```text
Supplier A → Buyer B
```

não representa necessariamente a mesma relação que:

```text
Supplier B → Buyer A
```

### Prevenção de duplicidade

Quando já existe um relacionamento ativo entre o mesmo fornecedor e comprador, uma nova tentativa de criação é rejeitada com:

```text
409 Conflict
```

e a mensagem:

```text
Já existe um relacionamento comercial ativo entre os parceiros informados.
```

Relacionamentos previamente desativados não impedem a criação de uma nova relação comercial entre os mesmos parceiros.

---

## Estratégias de Remoção

A solução diferencia as estratégias de remoção conforme a responsabilidade de cada entidade.

| Entidade | Estratégia |
| --- | --- |
| `BusinessPartner` | Inativação lógica |
| `PhoneNumber` | Remoção física |
| `BusinessRelationship` | Inativação lógica |

### BusinessPartner

Na inativação:

```text
IsActive = false
DeactivatedAt = data/hora da inativação
```

O registro permanece disponível para rastreabilidade histórica.

### BusinessRelationship

Na desativação:

```text
Status = Inactive
DeactivatedAt = data/hora da desativação
```

O relacionamento também permanece persistido, preservando seu histórico.

### PhoneNumber

Um `PhoneNumber` removido deixa de existir fisicamente na persistência.

Essa diferença é intencional e representa as responsabilidades distintas dos objetos dentro do domínio.

---

## Persistência

A persistência é implementada através de:

- Entity Framework Core 8;
- SQL Server;
- Fluent API;
- Repository Pattern;
- migrations.

A evolução do banco contempla:

```text
InitialCreate
      ↓
AddBusinessPartnerDeactivatedAt
      ↓
AddBusinessPartnerPhoneNumbers
      ↓
AddBusinessRelationships
```

### BusinessPartner e PhoneNumber

O relacionamento entre `BusinessPartner` e `PhoneNumber` utiliza:

```csharp
DeleteBehavior.ClientCascade
```

Essa configuração permite que o Entity Framework Core trate corretamente a remoção explícita de telefones pertencentes ao agregado.

### BusinessRelationship

Os relacionamentos B2B possuem referências independentes para fornecedor e comprador, preservando os registros dos parceiros.

A verificação de relacionamento ativo duplicado considera:

```text
SupplierBusinessPartnerId
+
BuyerBusinessPartnerId
+
Status = Active
```

---

## API REST

A API disponibiliza atualmente **12 operações REST**.

### Business Partners

```text
POST    /api/BusinessPartners
GET     /api/BusinessPartners
GET     /api/BusinessPartners/{id}
PUT     /api/BusinessPartners/{id}
DELETE  /api/BusinessPartners/{id}
```

### Phone Numbers

```text
POST    /api/BusinessPartners/{id}/phone-numbers
GET     /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
PUT     /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
DELETE  /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

As rotas de telefone permanecem subordinadas ao `BusinessPartner`, refletindo a modelagem do agregado.

### Business Relationships

```text
POST    /api/business-relationships
GET     /api/business-relationships/{id}
DELETE  /api/business-relationships/{id}
```

Os endpoints B2B expõem separadamente o ciclo de vida do relacionamento comercial.

---

## Contratos HTTP

Os endpoints utilizam códigos HTTP compatíveis com o resultado de cada operação.

Na criação de um relacionamento comercial são previstos:

| Código | Situação |
| --- | --- |
| `201 Created` | Relacionamento criado |
| `400 Bad Request` | Violação de regra estrutural, como autorrelacionamento |
| `404 Not Found` | Supplier ou Buyer inexistente/inativo |
| `409 Conflict` | Relacionamento comercial ativo duplicado |

A criação utiliza `CreatedAtAction`, disponibilizando a localização do recurso recém-criado.

Consultas retornam `200 OK` ou `404 Not Found`.

A desativação retorna `204 No Content` quando concluída ou `404 Not Found` quando o relacionamento não existe.

---

## Swagger / OpenAPI

A documentação técnica da API é disponibilizada através de **Swagger/OpenAPI**.

Durante a execução da aplicação em ambiente de desenvolvimento:

```text
/swagger
```

disponibiliza a documentação interativa.

O documento OpenAPI pode ser consultado em:

```text
/swagger/v1/swagger.json
```

Os principais códigos HTTP são explicitamente documentados através de `ProducesResponseType`, permitindo visualizar no Swagger os possíveis resultados de cada operação.

---

## Testes Automatizados

Os testes acompanham a solução em diferentes níveis:

- regras de domínio;
- casos de uso;
- contratos HTTP;
- fluxos de integração da API.

Resultado atual:

```text
78 testes executados
78 testes aprovados
0 falhas
```

Entre os cenários B2B cobertos estão:

- criação de relacionamento válido;
- Supplier inexistente;
- Buyer inexistente;
- Supplier inativo;
- Buyer inativo;
- tentativa de autorrelacionamento;
- relacionamento comercial ativo duplicado;
- consulta de relacionamento existente;
- consulta de relacionamento inexistente;
- desativação;
- tentativa de desativação de relacionamento inexistente.

### Isolamento dos testes de integração

Os testes da API utilizam:

```text
WebApplicationFactory<Program>
        ↓
CustomWebApplicationFactory
        ↓
Entity Framework Core InMemory
```

O banco utilizado pelos testes é independente do LocalDB configurado para execução da aplicação.

Essa estratégia evita que execuções automatizadas deixem registros de teste no banco utilizado durante desenvolvimento e validação funcional.

---

## Evolução Incremental

A construção da solução seguiu uma evolução incremental:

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

A suíte automatizada acompanhou essa evolução:

```text
26 testes
    ↓
36 testes
    ↓
53 testes
    ↓
78 testes
```

A primeira etapa consolidou o gerenciamento de:

```text
BusinessPartner
      │
      └── PhoneNumber
```

A evolução seguinte adicionou o contexto comercial:

```text
Supplier
    │
    ▼
BusinessRelationship
    │
    ▼
Buyer
```

A arquitetura existente permitiu incorporar a nova responsabilidade sem alterar o núcleo das funcionalidades já implementadas.

Cada nova responsabilidade foi implementada, compilada, testada e validada antes do avanço para a próxima etapa.

---

## Documentação e Evidências

Além do README, o projeto possui uma Wiki utilizada para registrar arquitetura, decisões técnicas, testes e evidências funcionais.

### Arquitetura e Domínio

- **Arquitetura da Solução**
- **Modelo de Domínio**
- **Persistência e Banco de Dados**
- **Decisões Técnicas**
- **Decisões Técnicas — Persistência e Remoção de Telefones**

### API

- **Contratos e Endpoints da API**
- **Documentação da API — Swagger e OpenAPI**

### Testes e Evidências

- **Testes Automatizados**
- **Evidências de Testes**
- **Evidências Funcionais - B2B**

As evidências funcionais B2B contemplam:

- criação;
- persistência;
- consulta;
- recurso inexistente;
- desativação;
- autorrelacionamento;
- Supplier inexistente;
- Buyer inexistente;
- Supplier inativo;
- relacionamento comercial duplicado.

A documentação acompanha a evolução do código, mantendo alinhamento entre implementação, decisões arquiteturais e comportamento observado.

---

## Estado Atual

A solução encontra-se funcional e validada com:

```text
.NET 8

Clean Architecture
Domain-Driven Design
Orientação a Objetos
Repository Pattern
Dependency Injection
Use Cases

BusinessPartner
BusinessPartner 1:N PhoneNumber
BusinessRelationship Supplier → Buyer

12 operações REST

Entity Framework Core 8
SQL Server / LocalDB
EF Core InMemory para testes

Swagger / OpenAPI

78 testes automatizados
78 testes aprovados
0 falhas
```

A evolução B2B encontra-se funcionalmente concluída para o escopo definido, incluindo criação, consulta, desativação e proteção das principais invariantes do relacionamento comercial.

O projeto busca entregar não apenas uma API funcional, mas uma solução **compreensível, testável, documentada, extensível e proporcional ao escopo proposto**.
