# Modelo de Domínio

O domínio do projeto **AgroSupply.BusinessPartners** representa os conceitos e comportamentos relacionados ao gerenciamento de parceiros de negócios em um contexto B2B.

A modelagem foi mantida intencionalmente simples, concentrando as regras de negócio nas entidades e evitando que responsabilidades do domínio sejam transferidas para controllers ou componentes de infraestrutura.

---

## BusinessPartner

`BusinessPartner` representa o principal conceito de negócio da aplicação.

A entidade mantém as informações cadastrais do parceiro e controla comportamentos relacionados à atualização cadastral, inativação lógica e associação de números de telefone.

Entre suas principais informações estão:

- identificador;
- nome;
- CPF;
- data de nascimento;
- situação ativa/inativa;
- data de inativação;
- coleção de números de telefone.

De forma simplificada:

```text
BusinessPartner
│
├── Id
├── Name
├── Cpf
├── BirthDate
├── IsActive
├── DeactivatedAt
│
└── PhoneNumbers
```

A criação e as alterações relevantes da entidade são realizadas através de comportamentos definidos no próprio domínio.

---

## PhoneNumber

`PhoneNumber` representa um número de telefone associado a um Business Partner.

A entidade possui:

```text
PhoneNumber
│
├── Id
├── Type
└── Number
```

Cada telefone possui seu próprio identificador e uma classificação representada por `PhoneNumberType`.

A associação de um telefone não é realizada diretamente por componentes externos sobre a coleção.

O comportamento é exposto através do próprio `BusinessPartner`, mantendo o controle da associação dentro do domínio.

---

## PhoneNumberType

Os tipos de telefone são representados pelo enum:

`PhoneNumberType`

Atualmente o domínio possui três possibilidades, representadas na API pelos valores:

| Valor | Tipo |
| ---: | --- |
| 1 | Mobile |
| 2 | Landline |
| 3 | Other |

O uso de um enum evita a utilização de valores arbitrários para representar o tipo de telefone e mantém esse conceito explícito no modelo.

---

## Relacionamento entre as Entidades

O relacionamento entre as entidades é **1:N**:

```text
BusinessPartner
      │
      │ 1
      │
      ├─────────────── PhoneNumber
      │
      ├─────────────── PhoneNumber
      │
      └─────────────── PhoneNumber
                       N
```

Um Business Partner pode possuir vários números de telefone, enquanto cada telefone pertence ao contexto de um único Business Partner.

Na persistência, esse relacionamento é representado através da chave estrangeira:

`BusinessPartnerId`

na tabela de telefones.

---

## BusinessPartner como Agregado

Na modelagem adotada, `BusinessPartner` funciona como a entidade principal do agregado.

A associação de telefone ocorre através do Business Partner:

```text
BusinessPartner
      │
      └── AddPhoneNumber(...)
                │
                ▼
           PhoneNumber
```

Essa decisão mantém o comportamento relacionado ao parceiro de negócios concentrado no próprio modelo de domínio.

A camada Application solicita a operação ao Business Partner e posteriormente utiliza o repositório para persistir o estado resultante.

O fluxo pode ser representado por:

```text
AddPhoneNumberToBusinessPartnerUseCase
                │
                ▼
        BusinessPartner
                │
                ▼
       AddPhoneNumber(...)
                │
                ▼
          PhoneNumber
```

Dessa forma, o caso de uso coordena a operação, enquanto o domínio mantém o comportamento relacionado à associação.

---

## Encapsulamento

As entidades foram estruturadas para evitar alterações indiscriminadas em seu estado.

`PhoneNumber`, por exemplo, utiliza setters privados em suas propriedades:

```csharp
public Guid Id { get; private set; }

public PhoneNumberType Type { get; private set; }

public string Number { get; private set; }
```

O construtor público é responsável pela criação válida da entidade.

Um construtor sem parâmetros e com acesso restrito também é disponibilizado para permitir a materialização pelo Entity Framework Core sem transformar essa necessidade técnica em uma operação pública do domínio.

Essa abordagem mantém compatibilidade com a persistência sem abrir desnecessariamente o estado da entidade para alteração externa.

---

## Inativação Lógica

A exclusão de um Business Partner foi modelada como uma mudança de estado do domínio, e não como remoção física do registro.

Após sua inativação:

```text
IsActive      = false
DeactivatedAt = data/hora da inativação
```

As demais informações permanecem preservadas.

O comportamento permite manter o histórico do parceiro de negócios e sua rastreabilidade.

A operação exposta pela API utiliza semanticamente:

```text
DELETE /api/BusinessPartners/{id}
```

mas sua implementação representa uma **inativação lógica**.

Isso significa que uma consulta posterior ao mesmo identificador continua recuperando o Business Partner, agora identificado como inativo.

---

## Atualização Cadastral

As alterações cadastrais também são tratadas como comportamento do Business Partner.

A camada Application coordena o caso de uso, mas a alteração do estado pertence ao domínio.

Essa separação evita que regras relacionadas à entidade sejam implementadas diretamente no Controller ou no mecanismo de persistência.

---

## Independência do Domínio

O projeto `AgroSupply.BusinessPartners.Domain` não possui responsabilidade sobre:

- endpoints HTTP;
- controllers;
- Swagger/OpenAPI;
- Entity Framework Core;
- SQL Server;
- migrations;
- contratos de request da API.

Essas responsabilidades pertencem às camadas externas.

O domínio concentra os conceitos e comportamentos de negócio.

Essa separação permite representar conceitualmente:

```text
          ┌─────────────────────────┐
          │     BusinessPartner     │
          │                         │
          │  Dados cadastrais       │
          │  Estado                 │
          │  Inativação             │
          │  PhoneNumbers           │
          │  Comportamentos         │
          └────────────┬────────────┘
                       │
                       │ 1:N
                       ▼
          ┌─────────────────────────┐
          │       PhoneNumber       │
          │                         │
          │  Type                   │
          │  Number                 │
          └─────────────────────────┘
```

sem necessidade de conhecimento sobre como essas informações serão expostas ou persistidas.

---

## Validação do Domínio

As regras e comportamentos das entidades possuem cobertura específica no projeto:

`AgroSupply.BusinessPartners.Domain.Tests`

Atualmente são **17 testes de domínio**, incluindo cenários relacionados a:

- criação de Business Partner;
- validações da entidade;
- atualização cadastral;
- inativação;
- estado `IsActive`;
- preenchimento de `DeactivatedAt`;
- criação de `PhoneNumber`;
- validações relacionadas ao telefone;
- associação de telefone ao Business Partner.

Isso permite validar o comportamento do domínio independentemente da API e do banco de dados.

---

## Resultado

O modelo de domínio mantém `BusinessPartner` como o principal ponto de controle das operações relacionadas ao parceiro de negócios.

A modelagem adotada proporciona:

- regras de negócio próximas das entidades às quais pertencem;
- encapsulamento do estado;
- relacionamento explícito entre Business Partner e seus telefones;
- preservação histórica através da inativação lógica;
- independência em relação aos detalhes de infraestrutura;
- possibilidade de testar o domínio isoladamente.

O objetivo não é criar um modelo excessivamente complexo, mas manter as responsabilidades de negócio explícitas e protegidas à medida que a solução evolui.