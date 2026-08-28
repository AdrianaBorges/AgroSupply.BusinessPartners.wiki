# AgroSupply.BusinessPartners

API REST desenvolvida em **.NET 8** para gerenciamento de parceiros de negócios em um contexto B2B, aplicando princípios de **DDD**, **Clean Architecture**, persistência com **Entity Framework Core**, documentação **Swagger/OpenAPI** e testes automatizados.

O projeto foi desenvolvido de forma incremental, mantendo separação clara de responsabilidades entre domínio, aplicação, infraestrutura e apresentação.

---

## Objetivo

O objetivo do **AgroSupply.BusinessPartners** é disponibilizar uma API para gerenciamento de parceiros de negócios e seus números de telefone, demonstrando uma implementação simples, testável, documentada e preparada para evolução.

A solução contempla atualmente operações de CRUD para as duas entidades principais:

```text
BusinessPartner
      │
      │ 1:N
      ▼
PhoneNumber
```

`BusinessPartner` permanece como entidade principal do agregado e controla os comportamentos relacionados aos seus telefones.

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

---

## Estratégias de Remoção

A solução diferencia o comportamento de remoção das duas entidades.

| Entidade | Estratégia |
| --- | --- |
| `BusinessPartner` | Inativação lógica |
| `PhoneNumber` | Remoção física |

Na inativação do Business Partner:

```text
IsActive = false
DeactivatedAt = data/hora da inativação
```

O registro permanece disponível para rastreabilidade histórica.

Já um `PhoneNumber` removido deixa de existir na persistência.

---

## Persistência

A persistência é realizada através de:

- Entity Framework Core 8;
- SQL Server;
- Fluent API;
- Repository;
- migrations.

A evolução atual do banco contempla:

```text
InitialCreate
      ↓
AddBusinessPartnerDeactivatedAt
      ↓
AddBusinessPartnerPhoneNumbers
```

O relacionamento entre `BusinessPartner` e `PhoneNumber` utiliza:

```csharp
DeleteBehavior.ClientCascade
```

Essa configuração permite que o Entity Framework Core trate corretamente a remoção explícita de telefones pertencentes ao agregado.

---

## API REST

A API disponibiliza atualmente **9 operações REST**.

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

Os endpoints possuem XML Documentation Comments e códigos HTTP documentados através de `ProducesResponseType`.

---

## Testes Automatizados

A solução possui testes distribuídos por três projetos:

| Projeto de Testes | Testes | Resultado |
| --- | ---: | --- |
| Domain.Tests | 22 | Aprovados |
| Application.Tests | 16 | Aprovados |
| Api.Tests | 15 | Aprovados |
| **Total** | **53** | **53 aprovados** |

Resultado atual:

```text
53 testes executados
53 testes aprovados
0 falhas
0 ignorados
```

A cobertura acompanha a evolução funcional da solução e valida regras de domínio, casos de uso, contratos HTTP e comportamentos de persistência.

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

A suíte automatizada também acompanhou essa evolução:

```text
26 testes
    ↓
36 testes
    ↓
53 testes
```

Cada nova responsabilidade foi implementada, compilada, testada, validada e documentada antes do avanço para a próxima etapa.

---

## Documentação da Wiki

A Wiki registra não apenas o funcionamento da aplicação, mas também as decisões tomadas durante sua evolução.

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

A documentação é atualizada juntamente com a aplicação para manter alinhamento entre código, arquitetura, testes e decisões técnicas.

---

## Estado Atual

A solução encontra-se funcional e validada com:

```text
.NET 8
9 operações REST
BusinessPartner 1:N PhoneNumber
SQL Server + Entity Framework Core
Swagger / OpenAPI
53 testes automatizados
53 testes aprovados
0 falhas
```

O projeto mantém como princípio entregar não apenas uma API funcional, mas uma solução compreensível, testável, documentada e proporcional ao escopo do desafio.


<img width="1441" height="1422" alt="image" src="https://github.com/user-attachments/assets/4a4641ba-d773-4303-adb4-0ebcaab88ad0" />

<img width="1912" height="940" alt="image" src="https://github.com/user-attachments/assets/9383251e-e6c9-4f62-88ad-9e14e2251dc2" />

<img width="1432" height="1032" alt="image" src="https://github.com/user-attachments/assets/04ec503f-5bb3-41c9-8e9e-1aa4613d7000" />


<img width="1432" height="1022" alt="image" src="https://github.com/user-attachments/assets/bfee9a56-7cda-4795-aa0b-fe4fc9f18e48" />



<img width="1432" height="862" alt="image" src="https://github.com/user-attachments/assets/53829999-f3fa-4c97-8d7e-f2a40c28bc2e" />

<img width="1435" height="1032" alt="image" src="https://github.com/user-attachments/assets/5e51b3ba-2e70-4b35-a8b3-d8e7df3bcf0b" />

<img width="1442" height="1332" alt="image" src="https://github.com/user-attachments/assets/76b3b8bb-d8bc-4e86-ab68-bf5e98018224" />

<img width="1427" height="1352" alt="image" src="https://github.com/user-attachments/assets/4441a2bd-f3f8-422e-a6d5-8af25dbef206" />

<img width="1432" height="1347" alt="image" src="https://github.com/user-attachments/assets/0ba4a31f-febf-4a29-9e57-e26426b8db8f" />
