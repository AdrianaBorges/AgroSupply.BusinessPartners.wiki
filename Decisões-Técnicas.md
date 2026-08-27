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
- inclusão de números de telefone;
- consulta de telefone;
- atualização de telefone;
- remoção de telefone.

### Motivação

Evitar um modelo composto apenas por estruturas de dados manipuladas externamente por services ou controllers.

### Resultado

O domínio possui comportamento próprio sem introduzir uma estrutura DDD excessivamente complexa para o tamanho da aplicação.

---

## BusinessPartner como Entidade Principal do Agregado

`BusinessPartner` foi modelado como o principal ponto de controle das operações relacionadas ao parceiro de negócios.

Os telefones pertencem ao contexto desse agregado.

Conceitualmente:

```text
BusinessPartner
      │
      ├── AddPhoneNumber(...)
      ├── GetPhoneNumber(...)
      ├── UpdatePhoneNumber(...)
      └── RemovePhoneNumber(...)
                │
                ▼
           PhoneNumber
```

### Motivação

As operações de telefone pertencem ao contexto do Business Partner e devem ocorrer através de comportamentos explícitos do domínio.

A evolução para consulta, atualização e remoção de telefone não justificava transformar `PhoneNumber` em um agregado independente.

### Resultado

Componentes externos não manipulam diretamente a coleção de telefones.

Mesmo com a evolução para o CRUD completo de `PhoneNumber`, o `BusinessPartner` permanece como entidade principal do agregado.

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
Mobile = 1
Residential = 2
Commercial = 3
```

Funcionalmente:

| Valor | Tipo técnico | Representação |
| ---: | --- | --- |
| `1` | `Mobile` | Celular |
| `2` | `Residential` | Residencial |
| `3` | `Commercial` | Comercial |

### Motivação

Evitar valores arbitrários ou strings espalhadas pela aplicação para representar um conceito conhecido pelo domínio.

A nomenclatura técnica foi mantida em inglês e alinhada aos tipos funcionais suportados pela solução.

### Resultado

O contrato permanece explícito e limitado aos valores suportados pelo domínio.

---

## Encapsulamento das Entidades

As entidades utilizam setters privados e comportamentos explícitos para proteger alterações de estado.

Em `PhoneNumber`, por exemplo:

```csharp
public Guid Id { get; private set; }

public PhoneNumberType Type { get; private set; }

public string Number { get; private set; }
```

A atualização é realizada através de comportamento da própria entidade, em vez da exposição pública dos setters.

A coleção de telefones do `BusinessPartner` também não é exposta para manipulação indiscriminada.

### Motivação

Evitar que componentes externos alterem diretamente o estado das entidades ou a composição do agregado.

### Resultado

Inclusão, atualização e remoção passam por comportamentos explícitos do domínio.

---

## Inativação Lógica de BusinessPartner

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

## Remoção Física de PhoneNumber

A estratégia de remoção de `PhoneNumber` é diferente da utilizada para `BusinessPartner`.

Quando um telefone é explicitamente removido do agregado:

```text
BusinessPartner.RemovePhoneNumber(phoneNumberId)
```

a intenção é que a entidade dependente deixe de existir.

### Motivação

A preservação histórica exigida para o Business Partner não implica que um telefone removido de sua coleção precise permanecer como registro ativo e sem associação.

Como `PhoneNumber` possui uma relação obrigatória com `BusinessPartner`, sua remoção do agregado representa sua exclusão.

### Resultado

A solução diferencia explicitamente:

| Entidade | Operação DELETE |
| --- | --- |
| `BusinessPartner` | Inativação lógica |
| `PhoneNumber` | Remoção física |

Uma consulta ao telefone após sua remoção retorna `404 Not Found`.

---

## DeleteBehavior.ClientCascade

O relacionamento entre `BusinessPartner` e `PhoneNumber` utiliza:

`DeleteBehavior.ClientCascade`

Essa configuração substituiu a configuração inicial:

`DeleteBehavior.Restrict`

### Contexto da Decisão

Durante a implementação do fluxo de remoção de telefone, o domínio removia corretamente o `PhoneNumber` da coleção do `BusinessPartner`.

Entretanto, ao executar `SaveChangesAsync`, o Entity Framework Core identificava que uma relação obrigatória havia sido rompida.

Como a chave estrangeira `BusinessPartnerId` é obrigatória e não pode receber `null`, a configuração `Restrict` resultava em uma `InvalidOperationException`.

O problema foi identificado através do teste automatizado do endpoint de remoção.

### Motivação

Era necessário permitir que o Entity Framework Core interpretasse corretamente a remoção da entidade dependente da coleção do agregado sem introduzir lógica específica de EF Core no domínio.

A configuração foi alterada para:

```csharp
DeleteBehavior.ClientCascade
```

### Resultado

Quando o `BusinessPartner` e seus telefones estão carregados e rastreados pelo contexto, o Entity Framework Core consegue refletir corretamente a remoção da entidade dependente durante a persistência.

Conceitualmente:

```text
BusinessPartner + PhoneNumbers
            │
            ▼
RemovePhoneNumber(...)
            │
            ▼
PhoneNumber removido da coleção
            │
            ▼
EF Core Change Tracking
            │
            ▼
DELETE em PhoneNumbers
```

A decisão permanece restrita à camada Infrastructure.

O domínio continua sem conhecer `DbContext`, estados do Entity Framework Core ou estratégias de cascade.

---

## ClientCascade em vez de Cascade no Banco

A utilização de `DeleteBehavior.ClientCascade` foi escolhida de forma intencional.

Ela permite que o Entity Framework Core trate a remoção das entidades dependentes que estão carregadas e rastreadas pelo contexto, sem delegar ao SQL Server uma exclusão automática indiscriminada do relacionamento.

### Motivação

A aplicação não possui uma regra de exclusão física de `BusinessPartner`.

Business Partners são inativados logicamente.

Portanto, não havia necessidade de introduzir uma estratégia de cascade delete físico do agregado no banco apenas para suportar a remoção individual de telefones.

### Resultado

As duas regras permanecem distintas:

```text
BusinessPartner
      │
      └── Inativação lógica

PhoneNumber
      │
      └── Remoção física explícita
```

A Infrastructure é responsável por traduzir corretamente essas intenções para a persistência.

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

## Não Criação de PhoneNumberRepository

Mesmo após a evolução para consulta, atualização e remoção de telefones, não foi criado um repositório específico para `PhoneNumber`.

### Motivação

`PhoneNumber` continua pertencendo ao agregado `BusinessPartner`.

Criar um `PhoneNumberRepository` apenas porque a entidade passou a possuir mais operações introduziria uma nova abstração sem necessidade concreta e enfraqueceria a fronteira definida para o agregado.

### Resultado

As operações de telefone continuam sendo realizadas a partir do `BusinessPartner` carregado através de:

`IBusinessPartnerRepository`

Essa decisão preserva o modelo arquitetural sem adicionar complexidade artificial.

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

A alteração para `DeleteBehavior.ClientCascade` está relacionada ao comportamento do Entity Framework Core para entidades rastreadas e não exigiu a introdução de uma nova estrutura funcional no modelo de dados.

---

## Casos de Uso Explícitos

As operações possuem casos de uso específicos:

```text
CreateBusinessPartnerUseCase
GetBusinessPartnerByIdUseCase
GetAllBusinessPartnersUseCase
UpdateBusinessPartnerUseCase
DeactivateBusinessPartnerUseCase
AddPhoneNumberToBusinessPartnerUseCase
GetPhoneNumberFromBusinessPartnerUseCase
UpdatePhoneNumberFromBusinessPartnerUseCase
RemovePhoneNumberFromBusinessPartnerUseCase
```

### Motivação

Manter a coordenação das operações fora dos Controllers e explicitar as ações suportadas pela aplicação.

A evolução do CRUD de telefones seguiu o mesmo padrão já utilizado nas operações de Business Partner.

### Resultado

Controllers permanecem concentrados em responsabilidades HTTP e os casos de uso podem ser testados separadamente.

---

## Contratos HTTP Separados do Domínio

Os requests da API possuem modelos próprios:

```text
CreateBusinessPartnerRequest
UpdateBusinessPartnerRequest
AddPhoneNumberRequest
UpdatePhoneNumberRequest
```

### Motivação

Evitar utilizar diretamente entidades do domínio como contratos de entrada HTTP.

A representação externa da API e a representação interna do domínio possuem responsabilidades diferentes.

### Resultado

A evolução de um contrato HTTP não precisa necessariamente alterar a estrutura da entidade de domínio.

---

## Rotas de PhoneNumber Subordinadas ao BusinessPartner

Os endpoints de telefone foram mantidos sob o recurso `BusinessPartner`:

```text
POST   /api/BusinessPartners/{id}/phone-numbers
GET    /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
PUT    /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
DELETE /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

### Motivação

As rotas refletem a modelagem do domínio: `PhoneNumber` pertence ao contexto de um `BusinessPartner`.

Expor uma rota independente como:

```text
/api/PhoneNumbers/{id}
```

não acrescentaria benefício para o escopo atual e reduziria a clareza dessa relação.

### Resultado

O desenho da API permanece coerente com a fronteira do agregado definida no domínio.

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

Atualmente a API disponibiliza **9 operações REST** documentadas.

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
| Domain.Tests | 22 |
| Application.Tests | 16 |
| Api.Tests | 15 |
| **Total** | **53** |

Todos os **53 testes automatizados estão aprovados**, sem falhas.

A suíte evoluiu juntamente com a aplicação:

```text
26 testes
    ↓
36 testes
    ↓
53 testes
```

---

## Testes como Apoio às Decisões Técnicas

Os testes não foram utilizados apenas como validação final das funcionalidades.

Durante a evolução da solução, também serviram como instrumento para identificar comportamentos de integração e persistência.

Um exemplo foi a remoção de `PhoneNumber`.

O teste de integração revelou que a configuração anterior com:

```text
DeleteBehavior.Restrict
```

não representava corretamente a intenção de remover uma entidade dependente de uma relação obrigatória.

A falha apresentou o comportamento antes que a funcionalidade fosse considerada concluída.

Após a análise, a configuração foi ajustada para:

```text
DeleteBehavior.ClientCascade
```

e toda a suíte foi novamente executada.

### Resultado

```text
53 testes executados
53 testes aprovados
0 falhas
```

Esse cenário demonstra o papel dos testes também como mecanismo de feedback sobre decisões arquiteturais e de persistência.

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

A evolução do CRUD de `PhoneNumber` seguiu o mesmo processo, sem introduzir todas as alterações de uma única vez.

---

## O que Deliberadamente Não Foi Adicionado

Também fez parte das decisões técnicas determinar o que **não** seria introduzido na solução.

Para o escopo atual, não houve necessidade de adicionar estruturas como:

- MediatR;
- CQRS completo;
- Event Bus;
- mensageria;
- `PhoneNumberRepository`;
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
- agregado explicitamente definido;
- persistência isolada;
- testabilidade;
- rastreabilidade;
- documentação;
- simplicidade operacional;
- capacidade de evolução.

A evolução do CRUD de `PhoneNumber` reforçou as decisões arquiteturais iniciais em vez de exigir sua substituição.

O `BusinessPartner` permaneceu como entidade principal do agregado, os novos casos de uso foram incorporados à Application, os contratos permaneceram na API e os detalhes necessários para persistir corretamente a remoção de uma entidade dependente permaneceram na Infrastructure.

A arquitetura não foi tratada como um objetivo isolado.

Cada decisão foi utilizada para apoiar a implementação do domínio e manter a solução compreensível, testável e proporcional ao escopo do desafio.