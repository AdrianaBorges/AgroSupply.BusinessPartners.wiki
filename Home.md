# AgroSupply.BusinessPartners

API REST desenvolvida em **.NET 8** para gerenciamento de parceiros de negócios e relacionamentos comerciais em um contexto B2B, aplicando princípios de **DDD**, **Clean Architecture**, persistência com **Entity Framework Core**, documentação **Swagger/OpenAPI** e testes automatizados.

O projeto foi desenvolvido de forma incremental, mantendo separação clara de responsabilidades entre domínio, aplicação, infraestrutura e apresentação.

---

## Objetivo

O objetivo do **AgroSupply.BusinessPartners** é disponibilizar uma API para gerenciamento de parceiros de negócios, seus números de telefone e seus relacionamentos comerciais B2B, demonstrando uma implementação simples, testável, documentada e preparada para evolução.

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

A arquitetura utiliza princípios de Clean Architecture e DDD de forma pragmática, evitando abstrações sem necessidade concreta para o escopo da solução.

---

## Tecnologias

- .NET 8
- ASP.NET Core Web API
- Entity Framework Core 8
- SQL Server / LocalDB
- Entity Framework Core InMemory para testes de integração
- Swagger / OpenAPI
- xUnit
- Docker
- Git

---

## Funcionalidades

Atualmente estão implementadas e validadas:

### BusinessPartner

- criação;
- consulta por identificador;
- listagem;
- atualização cadastral;
- inativação lógica.

### PhoneNumber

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

A desativação é idempotente e preserva o histórico do relacionamento.

---

## Regras B2B

A criação de um `BusinessRelationship` segue as seguintes regras:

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

e representa papéis comerciais distintos.

Quando já existe um relacionamento ativo entre o mesmo fornecedor e comprador, uma nova tentativa de criação retorna:

```text
409 Conflict
```

com a mensagem:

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

Na inativação do Business Partner:

```text
IsActive = false
DeactivatedAt = data/hora da inativação
```

Na desativação de um Business Relationship:

```text
Status = Inactive
DeactivatedAt = data/hora da desativação
```

Os registros permanecem disponíveis para rastreabilidade histórica.

Já um `PhoneNumber` removido deixa de existir na persistência.

---

## Persistência

A persistência é realizada através de:

- Entity Framework Core 8;
- SQL Server;
- Fluent API;
- Repository;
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

O relacionamento entre `BusinessPartner` e `PhoneNumber` utiliza:

```csharp
DeleteBehavior.ClientCascade
```

Essa configuração permite que o Entity Framework Core trate corretamente a remoção explícita de telefones pertencentes ao agregado.

Os relacionamentos B2B possuem referências independentes para fornecedor e comprador, preservando os registros dos parceiros.

A verificação de duplicidade considera a combinação:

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

### Business Relationships

```text
POST    /api/business-relationships
GET     /api/business-relationships/{id}
DELETE  /api/business-relationships/{id}
```

As rotas de telefone permanecem subordinadas ao `BusinessPartner`, refletindo a modelagem do agregado.

Os endpoints B2B expõem o ciclo de vida do relacionamento comercial separadamente.

---

## Swagger / OpenAPI

A documentação técnica da API é gerada através de **Swagger/OpenAPI**.

Durante a execução da aplicação em ambiente de desenvolvimento:

```text
/swagger
```

disponibiliza a documentação interativa.

O documento OpenAPI também pode ser consultado em:

```text
/swagger/v1/swagger.json
```

Os códigos HTTP dos endpoints B2B são explicitamente documentados através de `ProducesResponseType`.

Na criação de relacionamentos comerciais são previstos:

```text
201 Created
400 Bad Request
404 Not Found
409 Conflict
```

---

## Testes Automatizados

A solução possui testes automatizados distribuídos entre domínio, aplicação e API.

Resultado atual da suíte:

```text
78 testes executados
78 testes aprovados
0 falhas
```

A cobertura acompanha a evolução funcional da solução e valida:

- regras de domínio;
- casos de uso;
- contratos HTTP;
- criação e desativação de relacionamentos;
- parceiros inexistentes ou inativos;
- autorrelacionamento;
- relacionamento comercial ativo duplicado;
- comportamento dos endpoints REST.

Os testes de integração da API utilizam um banco **Entity Framework Core InMemory**, isolando a execução automatizada do banco LocalDB utilizado pela aplicação.

---

## Evolução do Projeto

A construção foi realizada de forma incremental:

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

A primeira etapa consolidou o gerenciamento de `BusinessPartner` e `PhoneNumber`.

A evolução seguinte adicionou o contexto B2B através de `BusinessRelationship`, mantendo a arquitetura existente e ampliando o domínio sem introduzir complexidade desnecessária.

Cada nova responsabilidade foi implementada, compilada, testada, validada e documentada antes do avanço para a próxima etapa.

---

## Documentação da Wiki

A Wiki registra o funcionamento da aplicação, decisões técnicas e evidências produzidas durante sua evolução.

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

As evidências B2B contemplam criação, persistência, consulta, desativação e validação das principais regras comerciais implementadas.

---

## Estado Atual

A solução encontra-se funcional e validada com:

```text
.NET 8
12 operações REST

BusinessPartner
BusinessPartner 1:N PhoneNumber
BusinessRelationship Supplier → Buyer

SQL Server + Entity Framework Core
EF Core InMemory para testes de integração

Swagger / OpenAPI

78 testes automatizados
78 testes aprovados
0 falhas
```

A evolução B2B encontra-se funcionalmente concluída para o escopo definido, incluindo criação, consulta, desativação e proteção das principais invariantes do relacionamento comercial.

O projeto mantém como princípio entregar não apenas uma API funcional, mas uma solução compreensível, testável, documentada e proporcional ao escopo do desafio.