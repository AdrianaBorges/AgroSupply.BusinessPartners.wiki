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

Atualmente são expostos os seguintes conjuntos de entidades:

```csharp
public DbSet<BusinessPartner> BusinessPartners { get; set; }

public DbSet<PhoneNumber> PhoneNumbers { get; set; }
```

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

- `BusinessPartnerConfiguration`
- `PhoneNumberConfiguration`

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
- `DeactivatedAt` opcional;
- relacionamento 1:N com `PhoneNumber`.

O relacionamento é configurado através de:

```csharp
builder.HasMany(x => x.PhoneNumbers)
    .WithOne()
    .HasForeignKey("BusinessPartnerId")
    .IsRequired()
    .OnDelete(DeleteBehavior.Restrict);
```

Essa configuração determina que um telefone deve estar obrigatoriamente associado a um Business Partner.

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

## DeleteBehavior.Restrict

O relacionamento utiliza:

`DeleteBehavior.Restrict`

Essa decisão impede que a remoção física de um Business Partner provoque automaticamente a exclusão em cascata dos seus telefones.

A escolha é coerente com a própria regra de negócio adotada para Business Partner, que utiliza **inativação lógica** em vez de exclusão física.

Dessa forma, a persistência evita operações destrutivas automáticas sobre registros relacionados.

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
- atualização/persistência das alterações do agregado.

A camada Application depende apenas da abstração e não conhece o Entity Framework Core diretamente.

---

## Carregamento dos Telefones

Como `PhoneNumber` faz parte do contexto do agregado `BusinessPartner`, as consultas do repositório carregam os telefones associados através de:

```csharp
.Include(x => x.PhoneNumbers)
```

Esse comportamento é aplicado nas consultas utilizadas para recuperar o Business Partner e sua coleção de telefones.

---

## Persistência de Novos Telefones

A inclusão de um telefone ocorre no domínio através de:

```text
BusinessPartner.AddPhoneNumber(...)
```

Após a criação da nova entidade `PhoneNumber`, a camada Infrastructure é responsável por garantir que o Entity Framework Core reconheça o novo registro como uma entidade a ser inserida.

O fluxo de persistência pode ser representado por:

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

A responsabilidade de definir estados específicos do Entity Framework Core permanece na Infrastructure, evitando introduzir dependência do mecanismo de persistência dentro do domínio.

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

Também foi criada:

- chave primária em `Id`;
- chave estrangeira para `BusinessPartners.Id`;
- índice em `BusinessPartnerId`.

A FK utiliza:

`ON DELETE RESTRICT`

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

A persistência foi validada durante os testes funcionais através de consultas diretas ao SQL Server.

Foram validados, entre outros cenários:

- criação de Business Partner;
- atualização cadastral;
- inativação lógica;
- preenchimento de `DeactivatedAt`;
- inclusão de telefone;
- persistência do telefone;
- associação através de `BusinessPartnerId`.

A associação de telefone foi confirmada através da consulta:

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

As evidências completas estão registradas na seção **Evidências de Teste** da Wiki.

---

## Resultado

A estratégia de persistência adotada mantém os detalhes de banco de dados concentrados na camada Infrastructure.

A implementação contempla:

- SQL Server para persistência de longa duração;
- Entity Framework Core para mapeamento objeto-relacional;
- Fluent API para configuração explícita das entidades;
- Repository como abstração de acesso aos dados;
- migrations para evolução controlada do schema;
- relacionamento 1:N entre Business Partner e Phone Number;
- chave estrangeira obrigatória;
- proteção contra exclusão física em cascata;
- integração com injeção de dependência.

Essa abordagem mantém a aplicação simples para o escopo atual, ao mesmo tempo em que permite evolução controlada do modelo de dados.