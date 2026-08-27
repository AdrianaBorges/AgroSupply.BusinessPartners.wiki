# Persistência e Banco de Dados

A solução **AgroSupply.BusinessPartners** utiliza **Entity Framework Core 8** com **SQL Server** para persistência dos dados.

A camada de persistência está concentrada no projeto:

`AgroSupply.BusinessPartners.Infrastructure`

Essa separação mantém os detalhes de acesso a dados fora do domínio e da camada de aplicação.

---

## Tecnologias Utilizadas

A persistência da aplicação utiliza:

- Entity Framework Core 8;
- SQL Server;
- Fluent API;
- Repository;
- migrations;
- injeção de dependência.

O acesso ao banco é realizado através do `BusinessPartnersDbContext`.

---

## DbContext

O contexto de persistência da aplicação é:

`BusinessPartnersDbContext`

O agregado principal é exposto através de:

```csharp
public DbSet<BusinessPartner> BusinessPartners { get; set; }
```

A entidade `PhoneNumber` é incorporada ao modelo do Entity Framework Core através do relacionamento definido com `BusinessPartner` e de sua configuração específica.

Não é necessário expor um `DbSet<PhoneNumber>` público para que a entidade seja mapeada e persistida.

As configurações das entidades são carregadas automaticamente através de:

```csharp
modelBuilder.ApplyConfigurationsFromAssembly(
    typeof(BusinessPartnersDbContext).Assembly);
```

Essa abordagem permite manter as configurações de cada entidade em classes separadas, evitando concentrar toda a configuração do modelo dentro do `DbContext`.

---

## Configuração das Entidades

As entidades são configuradas utilizando a Fluent API do Entity Framework Core.

Atualmente existem duas configurações:

- `BusinessPartnerConfiguration`;
- `PhoneNumberConfiguration`.

---

## BusinessPartnerConfiguration

A configuração de `BusinessPartner` define:

- tabela `BusinessPartners`;
- chave primária `Id`;
- obrigatoriedade de `Name`;
- tamanho máximo de 150 caracteres para `Name`;
- obrigatoriedade de `Cpf`;
- tamanho máximo de 11 caracteres para `Cpf`;
- obrigatoriedade de `BirthDate`;
- obrigatoriedade de `IsActive`;
- relacionamento 1:N com `PhoneNumber`.

O relacionamento é configurado através de:

```csharp
builder.HasMany(x => x.PhoneNumbers)
    .WithOne()
    .HasForeignKey("BusinessPartnerId")
    .IsRequired()
    .OnDelete(DeleteBehavior.ClientCascade);
```

A configuração determina que cada telefone deve estar obrigatoriamente associado a um Business Partner.

A utilização de `DeleteBehavior.ClientCascade` também permite que o Entity Framework Core trate corretamente a remoção de um `PhoneNumber` da coleção do agregado quando as entidades estão sendo rastreadas pelo contexto.

---

## PhoneNumberConfiguration

A configuração de `PhoneNumber` define:

- tabela `PhoneNumbers`;
- chave primária `Id`;
- obrigatoriedade de `Type`;
- obrigatoriedade de `Number`;
- tamanho máximo de 20 caracteres para `Number`.

Exemplo:

```csharp
builder.Property(x => x.Number)
    .IsRequired()
    .HasMaxLength(20);
```

O tipo do telefone é persistido como valor inteiro correspondente ao enum:

```csharp
public enum PhoneNumberType
{
    Mobile = 1,
    Residential = 2,
    Commercial = 3
}
```

---

## Relacionamento 1:N

O relacionamento entre Business Partner e Phone Number é representado da seguinte forma:

```text
BusinessPartners
      1
      │
      │
      N
PhoneNumbers
```

A tabela `PhoneNumbers` possui a chave estrangeira:

`BusinessPartnerId`

Essa coluna é obrigatória e referencia:

`BusinessPartners.Id`

A estrutura conceitual pode ser representada por:

```text
BusinessPartners
-------------------------
Id
Name
Cpf
BirthDate
IsActive
DeactivatedAt


PhoneNumbers
-------------------------
Id
Type
Number
BusinessPartnerId
```

---

## DeleteBehavior.ClientCascade

O relacionamento utiliza atualmente:

`DeleteBehavior.ClientCascade`

Essa configuração foi adotada durante a implementação da remoção de telefones.

Inicialmente o relacionamento utilizava:

```csharp
DeleteBehavior.Restrict
```

Ao remover um `PhoneNumber` da coleção do `BusinessPartner`, o relacionamento obrigatório era rompido.

Como `BusinessPartnerId` não aceita valor nulo, o Entity Framework Core não poderia manter o telefone persistido sem sua associação obrigatória.

Durante o `SaveChangesAsync`, esse comportamento resultava em uma `InvalidOperationException`.

A configuração foi então alterada para:

```csharp
DeleteBehavior.ClientCascade
```

Com essa estratégia, quando o agregado e seus telefones estão carregados e rastreados pelo contexto, o Entity Framework Core consegue interpretar a remoção da entidade dependente e executar sua exclusão.

---

## ClientCascade e o Banco de Dados

A utilização de `ClientCascade` não significa que o SQL Server tenha recebido uma regra de exclusão física em cascata do Business Partner para seus telefones.

A responsabilidade pelo comportamento em cascata permanece no lado do Entity Framework Core para as entidades rastreadas.

Conceitualmente:

```text
BusinessPartner + PhoneNumbers carregados
                │
                ▼
RemovePhoneNumber(...)
                │
                ▼
EF Core Change Tracking
                │
                ▼
PhoneNumber marcado para remoção
                │
                ▼
DELETE em PhoneNumbers
```

No banco, a chave estrangeira permanece protegida contra uma exclusão física automática do registro principal.

Essa distinção é importante porque o projeto possui dois comportamentos diferentes:

| Entidade | Estratégia |
| --- | --- |
| `BusinessPartner` | Inativação lógica |
| `PhoneNumber` | Remoção física explícita |

A decisão técnica completa está registrada na página **Decisões Técnicas — Persistência e Remoção de Telefones**.

---

## Repository

A persistência do agregado `BusinessPartner` é realizada através da implementação:

`BusinessPartnerRepository`

Essa classe implementa a abstração:

`IBusinessPartnerRepository`

definida na camada Application.

Entre as operações implementadas estão:

- inclusão;
- consulta por identificador;
- listagem;
- persistência das alterações do agregado.

A camada Application depende apenas da abstração e não conhece o Entity Framework Core diretamente.

---

## Carregamento dos Telefones

Como `PhoneNumber` pertence ao contexto do agregado `BusinessPartner`, as consultas do repositório carregam os telefones associados através de:

```csharp
.Include(x => x.PhoneNumbers)
```

Dessa forma, ao recuperar o Business Partner para operações relacionadas aos telefones, a coleção necessária para executar os comportamentos do agregado também está disponível.

---

## Persistência de Novos Telefones

A inclusão de um telefone ocorre no domínio através de:

```text
BusinessPartner.AddPhoneNumber(...)
```

Após a criação da nova entidade `PhoneNumber`, a camada Infrastructure garante que o Entity Framework Core reconheça o novo registro como uma entidade a ser inserida.

O fluxo pode ser representado por:

```text
BusinessPartner carregado
        │
        ▼
AddPhoneNumber(...)
        │
        ▼
PhoneNumber criado
        │
        ▼
Repository
        │
        ▼
Entity Framework Core
        │
        ▼
INSERT em PhoneNumbers
```

A responsabilidade sobre estados específicos do Entity Framework Core permanece na Infrastructure, evitando introduzir dependência do mecanismo de persistência no domínio ou na Application.

---

## Persistência da Atualização de Telefone

A atualização ocorre através do agregado:

```text
BusinessPartner
        │
        ▼
UpdatePhoneNumber(...)
        │
        ▼
PhoneNumber.Update(...)
```

Como o `BusinessPartner` e seus telefones são carregados pelo contexto, o Entity Framework Core acompanha as alterações realizadas na entidade rastreada.

Durante o `SaveChangesAsync`, as mudanças de `Type` e `Number` são persistidas no registro correspondente.

O fluxo pode ser representado por:

```text
GET BusinessPartner + PhoneNumbers
        │
        ▼
UpdatePhoneNumber(...)
        │
        ▼
PhoneNumber alterado
        │
        ▼
SaveChangesAsync
        │
        ▼
UPDATE PhoneNumbers
```

---

## Persistência da Remoção de Telefone

A remoção é iniciada no domínio através de:

```csharp
businessPartner.RemovePhoneNumber(phoneNumberId);
```

A entidade é removida da coleção interna do agregado.

Com `DeleteBehavior.ClientCascade`, o Entity Framework Core interpreta corretamente a remoção da entidade dependente durante o rastreamento e executa sua exclusão física.

O fluxo é:

```text
BusinessPartner carregado
        │
        ▼
RemovePhoneNumber(...)
        │
        ▼
PhoneNumber removido da coleção
        │
        ▼
Entity Framework Core
        │
        ▼
DELETE em PhoneNumbers
```

Uma consulta posterior ao mesmo telefone retorna `404 Not Found`, confirmando que a remoção foi efetivamente persistida.

---

## Migrations

A evolução do banco de dados é versionada utilizando migrations do Entity Framework Core.

Atualmente a solução possui a seguinte evolução:

```text
InitialCreate
      │
      ▼
AddBusinessPartnerDeactivatedAt
      │
      ▼
AddBusinessPartnerPhoneNumbers
```

---

### InitialCreate

Responsável pela criação inicial da estrutura necessária para persistência de Business Partners.

---

### AddBusinessPartnerDeactivatedAt

Adicionou a coluna:

`DeactivatedAt`

à tabela:

`BusinessPartners`

A coluna é opcional e registra a data/hora da inativação lógica do parceiro.

---

### AddBusinessPartnerPhoneNumbers

Responsável pela criação da tabela:

`PhoneNumbers`

com a seguinte estrutura:

```text
Id                 uniqueidentifier   NOT NULL
Type               int                NOT NULL
Number             nvarchar(20)       NOT NULL
BusinessPartnerId  uniqueidentifier   NOT NULL
```

Também foram criados:

- chave primária em `Id`;
- chave estrangeira para `BusinessPartners.Id`;
- índice em `BusinessPartnerId`.

A migration original foi criada sem exclusão física automática em cascata no banco.

A evolução posterior para `DeleteBehavior.ClientCascade` altera o comportamento de rastreamento no Entity Framework Core para entidades carregadas, sem transformar a remoção do `BusinessPartner` em uma exclusão física em cascata no SQL Server.

---

## Aplicação das Migrations

As migrations podem ser aplicadas através do Package Manager Console:

```powershell
Update-Database
```

Ou através da CLI do .NET:

```bash
dotnet ef database update
```

A execução aplica as migrations pendentes na ordem em que foram criadas.

---

## Connection String

A API obtém a configuração do banco através da connection string:

`DefaultConnection`

registrada na configuração da aplicação.

O `DbContext` é configurado no `Program.cs`:

```csharp
builder.Services.AddDbContext<BusinessPartnersDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")));
```

Essa configuração mantém o endereço e as credenciais do banco fora das classes de domínio e aplicação.

---

## Injeção de Dependência

A implementação concreta do repositório é registrada no ponto de composição da aplicação:

```csharp
builder.Services.AddScoped<
    IBusinessPartnerRepository,
    BusinessPartnerRepository>();
```

Dessa forma, os casos de uso recebem a abstração necessária através de injeção de dependência.

---

## Validação da Persistência

A persistência foi validada através de testes funcionais, testes automatizados e consultas diretas ao SQL Server.

Foram validados, entre outros cenários:

- criação de Business Partner;
- atualização cadastral;
- inativação lógica;
- preenchimento de `DeactivatedAt`;
- inclusão de telefone;
- persistência do telefone;
- associação através de `BusinessPartnerId`;
- consulta individual do telefone;
- atualização de telefone;
- remoção física do telefone;
- consulta posterior à remoção retornando `404 Not Found`.

A associação de telefone também foi confirmada diretamente no SQL Server através da consulta:

```sql
SELECT
    p.Id,
    p.Type,
    p.Number,
    p.BusinessPartnerId
FROM dbo.PhoneNumbers p
WHERE p.BusinessPartnerId = 'e38a060b-1cd5-4a41-b780-cbd6727941c5';
```

O resultado confirmou que o telefone foi persistido e relacionado corretamente ao Business Partner.

---

## Validação Automatizada da Remoção

A persistência da remoção de telefone é protegida pelo cenário automatizado:

```text
DELETE PhoneNumber
        ↓
204 No Content
        ↓
GET do mesmo PhoneNumber
        ↓
404 Not Found
```

Esse cenário foi especialmente importante durante o desenvolvimento, pois permitiu identificar o comportamento inadequado da configuração anterior com `DeleteBehavior.Restrict`.

Após a alteração para `DeleteBehavior.ClientCascade`, o fluxo passou a funcionar corretamente.

A suíte completa foi executada após a alteração:

```text
53 testes executados
53 testes aprovados
0 falhas
```

---

## Evidências

As evidências funcionais e automatizadas estão registradas na seção **Evidências de Teste** da Wiki.

A documentação técnica específica da decisão `ClientCascade` está disponível na página:

**Decisões Técnicas — Persistência e Remoção de Telefones**

---

## Resultado

A estratégia de persistência adotada mantém os detalhes de banco de dados concentrados na camada Infrastructure.

A implementação contempla:

- SQL Server para persistência de longa duração;
- Entity Framework Core para mapeamento objeto-relacional;
- Fluent API para configuração explícita das entidades;
- Repository como abstração de acesso aos dados;
- migrations para evolução controlada do schema;
- relacionamento **1:N** entre Business Partner e Phone Number;
- chave estrangeira obrigatória;
- carregamento dos telefones como parte do agregado;
- inclusão de novos telefones;
- atualização de telefones rastreados pelo contexto;
- remoção física explícita de `PhoneNumber`;
- inativação lógica de `BusinessPartner`;
- `DeleteBehavior.ClientCascade` para tratamento da entidade dependente no EF Core;
- ausência de exclusão física automática do Business Partner no banco;
- integração com injeção de dependência;
- validação automatizada com **53 testes aprovados**.

Essa abordagem mantém a aplicação simples para o escopo atual, preserva a independência do domínio e permite que o Entity Framework Core reflita corretamente as mudanças realizadas no agregado.