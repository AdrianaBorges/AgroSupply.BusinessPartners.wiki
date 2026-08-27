# Modelo de Domínio

O domínio do projeto **AgroSupply.BusinessPartners** representa os conceitos e comportamentos relacionados ao gerenciamento de parceiros de negócios em um contexto B2B.

A modelagem foi mantida intencionalmente simples, concentrando as regras de negócio nas entidades e evitando que responsabilidades do domínio sejam transferidas para controllers ou componentes de infraestrutura.

---

## BusinessPartner

`BusinessPartner` representa o principal conceito de negócio da aplicação.

A entidade mantém as informações cadastrais do parceiro e controla comportamentos relacionados à atualização cadastral, inativação lógica e gerenciamento de seus números de telefone.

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

Além da criação, a entidade possui comportamento próprio para atualização de seus dados, preservando o encapsulamento do estado.

A associação, consulta, atualização e remoção dos telefones são controladas através do agregado `BusinessPartner`, evitando a manipulação indiscriminada da coleção por componentes externos.

---

## PhoneNumberType

Os tipos de telefone são representados pelo enum:

`PhoneNumberType`

Atualmente o domínio possui três possibilidades:

| Valor | Tipo | Representação funcional |
| ---: | --- | --- |
| 1 | `Mobile` | Celular |
| 2 | `Residential` | Residencial |
| 3 | `Commercial` | Comercial |

A nomenclatura técnica permanece em inglês, enquanto os valores representam os tipos definidos pelo modelo funcional da aplicação.

O uso de um enum evita a utilização de valores arbitrários para representar o tipo de telefone e mantém esse conceito explícito no domínio.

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

A chave estrangeira pertence ao modelo de persistência e não precisa ser exposta como uma preocupação pública da entidade de domínio.

---

## BusinessPartner como Agregado

Na modelagem adotada, `BusinessPartner` funciona como a entidade principal do agregado.

As operações relacionadas aos telefones são realizadas através do Business Partner:

```text
BusinessPartner
      │
      ├── AddPhoneNumber(...)
      │
      ├── GetPhoneNumber(...)
      │
      ├── UpdatePhoneNumber(...)
      │
      └── RemovePhoneNumber(...)
                │
                ▼
           PhoneNumber
```

Essa decisão mantém o comportamento relacionado aos telefones concentrado no contexto do parceiro de negócios ao qual pertencem.

A camada Application solicita a operação ao Business Partner e utiliza o repositório para recuperar ou persistir o estado resultante.

De forma simplificada:

```text
Use Case
    │
    ▼
BusinessPartner
    │
    ▼
Comportamento do agregado
    │
    ▼
PhoneNumber
```

Dessa forma, o caso de uso coordena a operação, enquanto o domínio mantém os comportamentos relacionados ao agregado.

---

## Inclusão de Telefone

A inclusão de um telefone é realizada através do comportamento:

```csharp
businessPartner.AddPhoneNumber(type, number);
```

O próprio `BusinessPartner` cria a entidade `PhoneNumber` e a adiciona à sua coleção interna.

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

A coleção não precisa ser exposta para alteração direta pelas camadas externas.

---

## Consulta de Telefone

Um telefone específico pode ser localizado dentro do agregado através de seu identificador.

Conceitualmente:

```text
BusinessPartner
      │
      └── GetPhoneNumber(phoneNumberId)
                    │
                    ▼
               PhoneNumber
```

A operação garante que a consulta ao telefone aconteça no contexto do Business Partner ao qual ele pertence.

Isso também é refletido pelas rotas da API:

```text
/api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

---

## Atualização de Telefone

A atualização de telefone também preserva o encapsulamento do domínio.

O `BusinessPartner` localiza o telefone pertencente ao agregado e a alteração do estado é realizada através do comportamento da entidade `PhoneNumber`.

Conceitualmente:

```text
BusinessPartner
      │
      └── UpdatePhoneNumber(...)
                    │
                    ▼
               PhoneNumber
                    │
                    ▼
                 Update(...)
```

Dessa forma, propriedades como `Type` e `Number` permanecem protegidas por setters privados e não precisam ser modificadas diretamente pelas camadas externas.

---

## Remoção de Telefone

A remoção de um telefone é realizada através do agregado:

```csharp
businessPartner.RemovePhoneNumber(phoneNumberId);
```

O `BusinessPartner` identifica o telefone correspondente e o remove de sua coleção interna.

Conceitualmente:

```text
BusinessPartner
      │
      └── RemovePhoneNumber(phoneNumberId)
                    │
                    ▼
             PhoneNumbers
                    │
                    ▼
              PhoneNumber
                 removido
```

Diferentemente da inativação de `BusinessPartner`, a remoção de `PhoneNumber` representa uma exclusão física da entidade dependente na persistência.

A estratégia utilizada pelo Entity Framework Core para refletir essa remoção está documentada separadamente na página **Decisões Técnicas — Persistência e Remoção de Telefones**.

---

## Encapsulamento

As entidades foram estruturadas para evitar alterações indiscriminadas em seu estado.

`PhoneNumber`, por exemplo, utiliza setters privados em suas propriedades:

```csharp
public Guid Id { get; private set; }

public PhoneNumberType Type { get; private set; }

public string Number { get; private set; }
```

As alterações necessárias são realizadas através de comportamentos explícitos da entidade.

O construtor público é responsável pela criação válida de `PhoneNumber`.

Um construtor sem parâmetros e com acesso restrito também é disponibilizado para permitir a materialização pelo Entity Framework Core sem transformar essa necessidade técnica em uma operação pública do domínio.

Essa abordagem mantém compatibilidade com a persistência sem abrir desnecessariamente o estado da entidade para alteração externa.

A coleção de telefones do `BusinessPartner` segue o mesmo princípio:

```text
coleção interna mutável
        ↓
exposição somente para leitura
        ↓
alterações através do agregado
```

Isso impede que componentes externos adicionem ou removam elementos diretamente da coleção.

---

## Inativação Lógica do BusinessPartner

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

## Estratégias de Remoção

O modelo distingue explicitamente os dois comportamentos de remoção existentes na solução:

| Entidade | Operação | Comportamento |
| --- | --- | --- |
| `BusinessPartner` | DELETE | Inativação lógica |
| `PhoneNumber` | DELETE | Remoção física |

Para `BusinessPartner`, o histórico do registro é preservado através de `IsActive` e `DeactivatedAt`.

Para `PhoneNumber`, a remoção da coleção do agregado representa a intenção de excluir a entidade dependente.

Essa distinção permite que cada conceito utilize o comportamento mais adequado ao seu papel no domínio.

---

## Atualização Cadastral

As alterações cadastrais do Business Partner também são tratadas como comportamento da própria entidade.

A operação:

```text
BusinessPartner.Update(...)
```

é responsável por modificar os dados cadastrais após aplicar as validações correspondentes.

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
          │  Comportamentos         │
          └─────────────────────────┘
```

sem necessidade de conhecimento sobre como essas informações serão expostas ou persistidas.

---

## Validação do Domínio

As regras e comportamentos das entidades possuem cobertura específica no projeto:

`AgroSupply.BusinessPartners.Domain.Tests`

Atualmente são **22 testes de domínio**, incluindo cenários relacionados a:

- criação de Business Partner;
- validações da entidade;
- atualização cadastral;
- inativação;
- estado `IsActive`;
- preenchimento de `DeactivatedAt`;
- criação de `PhoneNumber`;
- validações relacionadas ao telefone;
- associação de telefone ao Business Partner;
- associação de múltiplos telefones;
- consulta de telefone;
- atualização de telefone;
- remoção de telefone;
- comportamento diante de identificadores de telefone inexistentes.

Isso permite validar os comportamentos do domínio independentemente da API e do banco de dados.

A suíte completa da solução possui atualmente:

```text
53 testes executados
53 testes aprovados
0 falhas
```

---

## Resultado

O modelo de domínio mantém `BusinessPartner` como o principal ponto de controle das operações relacionadas ao parceiro de negócios e aos telefones pertencentes ao agregado.

A modelagem adotada proporciona:

- regras de negócio próximas das entidades às quais pertencem;
- encapsulamento do estado;
- relacionamento **1:N** explícito entre Business Partner e seus telefones;
- gerenciamento dos telefones através do agregado;
- consulta, atualização e remoção de telefones sem exposição indevida da coleção;
- preservação histórica do Business Partner através da inativação lógica;
- remoção física de `PhoneNumber` quando explicitamente solicitada;
- independência em relação aos detalhes de infraestrutura;
- possibilidade de testar o domínio isoladamente.

O objetivo permanece o mesmo desde o início do projeto: **não criar um modelo excessivamente complexo**, mas manter responsabilidades, comportamentos e decisões de negócio explícitos e protegidos à medida que a solução evolui.