# Decisões Técnicas

Esta página registra as principais decisões técnicas e arquiteturais adotadas durante o desenvolvimento do **AgroSupply.BusinessPartners**.

O objetivo não é apenas descrever as tecnologias utilizadas, mas apresentar o raciocínio empregado na construção da solução e os critérios considerados para manter equilíbrio entre qualidade, simplicidade, testabilidade e capacidade de evolução.

---

## .NET 8

A solução foi desenvolvida utilizando **.NET 8**.

### Motivação

A escolha permite utilizar uma versão moderna e LTS da plataforma .NET, com suporte ao ASP.NET Core, Entity Framework Core e ao ecossistema utilizado no projeto.

### Resultado

Todos os projetos da solução utilizam o mesmo target framework, mantendo consistência entre API, Application, Domain, Infrastructure e projetos de testes.

---

## Arquitetura em Camadas

A solução foi organizada nos projetos:

```text
Domain
Application
Infrastructure
Api
```

com projetos de testes correspondentes às principais responsabilidades.

### Motivação

A separação busca evitar que regras de negócio, contratos HTTP e detalhes de persistência sejam concentrados em uma única camada.

Cada projeto possui uma responsabilidade clara:

| Camada | Responsabilidade |
| --- | --- |
| Domain | Entidades, estados e comportamentos de negócio |
| Application | Coordenação dos casos de uso e abstrações |
| Infrastructure | Persistência e implementações técnicas |
| API | Contratos e exposição HTTP |

### Resultado

Alterações relacionadas à persistência ou à exposição HTTP podem evoluir sem transferir essas responsabilidades para o domínio.

---

## Clean Architecture de Forma Pragmática

Foram utilizados princípios de **Clean Architecture**, especialmente separação de responsabilidades e inversão de dependência.

Entretanto, a solução não busca reproduzir todas as abstrações possíveis de uma arquitetura de referência.

### Motivação

O escopo do projeto é pequeno e conhecido.

Adicionar camadas, interfaces ou padrões sem uma necessidade concreta aumentaria a quantidade de código e o custo de manutenção sem necessariamente melhorar a solução.

### Resultado

A arquitetura mantém separação suficiente para proteger o domínio e facilitar testes, mas evita complexidade estrutural desnecessária.

---

## Domain-Driven Design de Forma Pragmática

Conceitos de **Domain-Driven Design (DDD)** foram utilizados para manter os comportamentos relacionados ao negócio próximos das entidades às quais pertencem.

`BusinessPartner` representa o principal conceito do domínio e controla comportamentos como:

- atualização cadastral;
- inativação;
- associação de números de telefone.

### Motivação

Evitar um modelo composto apenas por estruturas de dados manipuladas externamente por services ou controllers.

### Resultado

O domínio possui comportamento próprio sem introduzir uma estrutura DDD excessivamente complexa para o tamanho da aplicação.

---

## BusinessPartner como Entidade Principal do Agregado

`BusinessPartner` foi modelado como o principal ponto de controle das operações relacionadas ao parceiro de negócios.

O relacionamento com telefone ocorre através de:

```text
BusinessPartner
      │
      └── AddPhoneNumber(...)
                │
                ▼
           PhoneNumber
```

### Motivação

A associação de um telefone pertence ao contexto do Business Partner e deve ocorrer através de um comportamento explícito do domínio.

### Resultado

Componentes externos não precisam manipular diretamente a coleção de telefones para realizar a associação.

---

## Relacionamento 1:N para Telefones

Um Business Partner pode possuir vários números de telefone.

Por isso, o modelo utiliza:

```text
BusinessPartner 1 ───────── N PhoneNumber
```

### Motivação

Representar explicitamente a possibilidade de múltiplos contatos por parceiro de negócios e manter cada telefone como um registro individual.

### Resultado

A persistência utiliza a chave estrangeira obrigatória:

`BusinessPartnerId`

na tabela `PhoneNumbers`.

---

## Enum para Tipo de Telefone

O tipo de telefone é representado por:

`PhoneNumberType`

com os valores:

```text
Mobile
Landline
Other
```

### Motivação

Evitar valores arbitrários ou strings espalhadas pela aplicação para representar um conceito conhecido pelo domínio.

### Resultado

O contrato permanece explícito e limitado aos valores suportados pela solução.

---

## Inativação Lógica

A operação de remoção de Business Partner não realiza exclusão física.

O estado é alterado para:

```text
IsActive = false
DeactivatedAt = data/hora da inativação
```

### Motivação

Preservar o histórico e a rastreabilidade do parceiro de negócios.

Uma exclusão física eliminaria informações que podem continuar sendo relevantes para auditoria ou histórico da aplicação.

### Resultado

O endpoint utiliza semanticamente:

```http
DELETE /api/BusinessPartners/{id}
```

mas o registro continua disponível para consulta após sua inativação.

---

## DeleteBehavior.Restrict

O relacionamento entre Business Partner e seus telefones utiliza:

`DeleteBehavior.Restrict`

### Motivação

Evitar exclusões físicas automáticas em cascata.

Essa decisão é coerente com a estratégia de inativação lógica adotada para Business Partner.

### Resultado

A persistência não elimina automaticamente os telefones associados caso seja realizada uma tentativa de exclusão física do registro principal.

---

## Repository

A persistência é abstraída através de:

`IBusinessPartnerRepository`

com implementação:

`BusinessPartnerRepository`

### Motivação

Permitir que os casos de uso dependam de uma abstração da persistência, e não diretamente do Entity Framework Core.

### Resultado

A camada Application não precisa conhecer `DbContext`, SQL Server ou detalhes específicos do mecanismo de persistência.

Também é possível testar os casos de uso utilizando implementações controladas do repositório.

---

## Entity Framework Core e SQL Server

A solução utiliza **Entity Framework Core 8** como ORM e **SQL Server** como banco de dados.

### Motivação

A combinação fornece integração nativa com .NET, mapeamento objeto-relacional, suporte a migrations e configuração explícita através da Fluent API.

### Resultado

Os detalhes de persistência permanecem concentrados na camada Infrastructure.

---

## Fluent API

O mapeamento das entidades é realizado através de classes específicas de configuração:

```text
BusinessPartnerConfiguration
PhoneNumberConfiguration
```

### Motivação

Evitar adicionar atributos de persistência às entidades de domínio e manter a configuração do banco concentrada na Infrastructure.

### Resultado

O domínio permanece independente do Entity Framework Core.

---

## Migrations

A evolução do schema é versionada através de migrations.

A evolução atual inclui:

```text
InitialCreate
      ↓
AddBusinessPartnerDeactivatedAt
      ↓
AddBusinessPartnerPhoneNumbers
```

### Motivação

Permitir que alterações estruturais do banco acompanhem o código-fonte e possam ser reproduzidas de forma controlada.

### Resultado

A estrutura necessária para execução da aplicação pode ser criada e atualizada sem depender de scripts manuais isolados.

---

## Casos de Uso Explícitos

As principais operações possuem casos de uso específicos:

```text
CreateBusinessPartnerUseCase
GetBusinessPartnerByIdUseCase
GetAllBusinessPartnersUseCase
UpdateBusinessPartnerUseCase
DeactivateBusinessPartnerUseCase
AddPhoneNumberToBusinessPartnerUseCase
```

### Motivação

Manter a coordenação das operações fora dos Controllers e explicitar as ações suportadas pela aplicação.

### Resultado

Controllers permanecem concentrados em responsabilidades HTTP e os casos de uso podem ser testados separadamente.

---

## Contratos HTTP Separados do Domínio

Os requests da API possuem modelos próprios:

```text
CreateBusinessPartnerRequest
UpdateBusinessPartnerRequest
AddPhoneNumberRequest
```

### Motivação

Evitar utilizar diretamente entidades do domínio como contratos de entrada HTTP.

A representação externa da API e a representação interna do domínio possuem responsabilidades diferentes.

### Resultado

A evolução de um contrato HTTP não precisa necessariamente alterar a estrutura da entidade de domínio.

---

## Swagger e OpenAPI

A API utiliza **Swagger/OpenAPI** para documentação técnica dos endpoints.

A documentação é enriquecida através de XML Documentation Comments e `ProducesResponseType`.

### Motivação

Manter um contrato técnico navegável e atualizado juntamente com a implementação da API.

### Resultado

Durante a execução em desenvolvimento são disponibilizados:

```text
/swagger
/swagger/v1/swagger.json
```

contendo endpoints, contratos, schemas, parâmetros, descrições e códigos HTTP esperados.

---

## Padrão de Idioma

Foi definida uma separação entre idioma técnico e documentação explicativa.

| Contexto | Idioma |
| --- | --- |
| Código-fonte | Inglês |
| Classes, métodos e propriedades | Inglês |
| Entidades e enums | Inglês |
| Endpoints e contratos | Inglês |
| XML Documentation Comments | Inglês |
| Swagger / OpenAPI | Inglês |
| README | Português (pt-BR) |
| Wiki | Português (pt-BR) |
| Mensagens de negócio | Português (pt-BR) |

### Motivação

Manter consistência com convenções de desenvolvimento utilizadas no ecossistema técnico sem prejudicar a clareza da documentação destinada à apresentação da solução.

### Resultado

A nomenclatura técnica permanece uniforme em toda a base de código.

---

## Testes Desde o Início

Os testes automatizados foram desenvolvidos juntamente com a evolução da aplicação.

A sequência utilizada foi, de forma geral:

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

### Motivação

Validar cada responsabilidade antes de ampliar o escopo da solução e reduzir o risco de regressões durante as evoluções.

### Resultado

A solução possui atualmente:

| Projeto | Testes |
| --- | ---: |
| Domain.Tests | 17 |
| Application.Tests | 10 |
| Api.Tests | 9 |
| **Total** | **36** |

Todos os **36 testes automatizados estão aprovados**.

---

## Desenvolvimento Incremental

As funcionalidades foram incorporadas em pequenas etapas.

A cada evolução foram realizadas:

```text
Implementação
     ↓
Compilação
     ↓
Testes
     ↓
Validação
     ↓
Commit
```

### Motivação

Reduzir o tamanho das mudanças, facilitar diagnóstico de regressões e manter um histórico de evolução compreensível.

### Resultado

O histórico do repositório acompanha as principais decisões e evoluções da solução.

---

## O que Deliberadamente Não Foi Adicionado

Também fez parte das decisões técnicas determinar o que **não** seria introduzido na solução.

Para o escopo atual, não houve necessidade de adicionar estruturas como:

- MediatR;
- CQRS completo;
- Event Bus;
- mensageria;
- múltiplos repositories sem necessidade concreta;
- Unit of Work adicional sobre o próprio controle transacional do EF Core;
- múltiplos serviços de domínio artificiais;
- abstrações criadas apenas para reproduzir um template arquitetural.

### Motivação

Padrões arquiteturais devem resolver problemas existentes.

Adicionar componentes sem uma necessidade concreta aumentaria o número de dependências, arquivos e pontos de manutenção sem benefício proporcional para este domínio.

### Resultado

A solução mantém uma arquitetura preparada para evolução, mas proporcional ao problema que precisa resolver.

Caso novas necessidades apareçam, novos padrões podem ser incorporados quando houver justificativa técnica concreta.

---

## Resultado das Decisões

O conjunto de decisões adotadas resultou em uma solução que busca equilibrar:

- clareza;
- baixo acoplamento;
- separação de responsabilidades;
- domínio protegido;
- persistência isolada;
- testabilidade;
- rastreabilidade;
- documentação;
- simplicidade operacional;
- capacidade de evolução.

A arquitetura não foi tratada como um objetivo isolado.

Cada decisão foi utilizada para apoiar a implementação do domínio e manter a solução compreensível, testável e proporcional ao escopo do desafio.