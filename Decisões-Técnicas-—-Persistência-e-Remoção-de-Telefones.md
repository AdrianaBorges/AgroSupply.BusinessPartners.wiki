# Decisões Técnicas — Persistência e Remoção de Telefones

## Contexto

O domínio do projeto estabelece um relacionamento **1:N** entre `BusinessPartner` e `PhoneNumber`, no qual um parceiro de negócio pode possuir múltiplos números de telefone.

O `BusinessPartner` representa a entidade principal do agregado e concentra as operações relacionadas aos seus telefones.

A remoção de um telefone é realizada através do próprio agregado:

```csharp
businessPartner.RemovePhoneNumber(phoneNumberId);
```

Essa abordagem mantém o comportamento de negócio encapsulado no domínio e evita que as camadas externas manipulem diretamente a coleção de telefones.

---

## Modelo do Relacionamento

O relacionamento entre as entidades pode ser representado da seguinte forma:

```text
BusinessPartner
      |
      | 1:N
      |
      └────────── PhoneNumber
```

Cada `PhoneNumber` pertence obrigatoriamente a um `BusinessPartner`.

A associação é configurada no Entity Framework Core através de Fluent API, mantendo as configurações de persistência fora das entidades de domínio.

---

## Tipos de Telefone

Os números de telefone são classificados através do enum `PhoneNumberType`:

```csharp
public enum PhoneNumberType
{
    Mobile = 1,
    Residential = 2,
    Commercial = 3
}
```

Os tipos representam:

| Valor | Tipo | Descrição |
|---|---|---|
| 1 | `Mobile` | Celular |
| 2 | `Residential` | Residencial |
| 3 | `Commercial` | Comercial |

Essa definição mantém a nomenclatura técnica do código em inglês, preservando os tipos de telefone previstos pelo modelo funcional da aplicação.

---

## Operações de Telefone

Os números de telefone são tratados como parte do agregado `BusinessPartner`.

A API disponibiliza operações para:

- adicionar um telefone;
- consultar um telefone específico;
- atualizar um telefone;
- remover um telefone.

Os endpoints correspondentes são:

| Método | Endpoint | Finalidade |
|---|---|---|
| POST | `/api/BusinessPartners/{id}/phone-numbers` | Adicionar telefone |
| GET | `/api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}` | Consultar telefone |
| PUT | `/api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}` | Atualizar telefone |
| DELETE | `/api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}` | Remover telefone |

As operações preservam o relacionamento do telefone com o `BusinessPartner` ao qual pertence.

---

## Remoção de Telefone

A remoção de um telefone é iniciada pela camada Application, que recupera o agregado através do repositório:

```text
RemovePhoneNumberFromBusinessPartnerUseCase
        ↓
IBusinessPartnerRepository
        ↓
BusinessPartner
```

Após localizar o `BusinessPartner`, a operação é delegada ao domínio:

```csharp
businessPartner.RemovePhoneNumber(phoneNumberId);
```

Dessa forma, a camada Application coordena o caso de uso, enquanto o domínio permanece responsável pela alteração do estado do agregado.

---

## Comportamento Identificado na Persistência

Durante a implementação da remoção de telefones, o relacionamento estava inicialmente configurado com:

```csharp
.OnDelete(DeleteBehavior.Restrict);
```

Ao remover um `PhoneNumber` da coleção do `BusinessPartner`, a entidade deixava corretamente de fazer parte da coleção em memória.

Entretanto, durante o `SaveChangesAsync`, o Entity Framework Core identificava o rompimento de uma relação obrigatória.

Como a chave estrangeira que associa `PhoneNumber` ao `BusinessPartner` não permite valor nulo, o relacionamento não poderia simplesmente ser desfeito mantendo a entidade dependente persistida.

O comportamento resultava em uma `InvalidOperationException` durante a persistência.

---

## Decisão Adotada

Após a análise do comportamento do Entity Framework Core, a configuração do relacionamento foi alterada para:

```csharp
.OnDelete(DeleteBehavior.ClientCascade);
```

A utilização de `ClientCascade` permite que o Entity Framework Core trate corretamente a exclusão da entidade dependente quando o telefone é removido da coleção do agregado enquanto as entidades estão sendo rastreadas pelo contexto.

Ao mesmo tempo, a decisão evita estabelecer uma regra de exclusão em cascata diretamente no banco de dados.

---

## Justificativa da Decisão

A decisão procura preservar duas características importantes da solução.

### Controle pelo domínio

A intenção de remover um telefone continua sendo expressa pelo próprio agregado:

```csharp
businessPartner.RemovePhoneNumber(phoneNumberId);
```

A camada Application não precisa conhecer detalhes do Entity Framework Core e o domínio não passa a depender da infraestrutura.

### Proteção do Business Partner

A remoção de um `PhoneNumber` representa uma exclusão física da entidade dependente.

Já o `BusinessPartner` utiliza **inativação lógica**, preservando o registro através das propriedades:

```text
IsActive
DeactivatedAt
```

Portanto, não existe necessidade de configurar uma exclusão física em cascata do `BusinessPartner` diretamente no banco de dados.

---

## Fluxo da Remoção

O fluxo final da operação é:

```text
DELETE /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
        ↓
BusinessPartnersController
        ↓
RemovePhoneNumberFromBusinessPartnerUseCase
        ↓
IBusinessPartnerRepository
        ↓
BusinessPartner.RemovePhoneNumber(...)
        ↓
BusinessPartnerRepository
        ↓
Entity Framework Core
        ↓
DELETE PhoneNumber
```

Cada camada mantém sua responsabilidade:

| Camada | Responsabilidade |
|---|---|
| API | Receber a requisição HTTP e retornar o status correspondente |
| Application | Orquestrar o caso de uso |
| Domain | Executar o comportamento do agregado |
| Infrastructure | Persistir a alteração |
| Entity Framework Core | Realizar o mapeamento objeto-relacional |

---

## Comportamento HTTP

Quando o telefone existe e pertence ao `BusinessPartner`, a remoção retorna:

```http
204 No Content
```

Uma consulta posterior ao mesmo telefone retorna:

```http
404 Not Found
```

Quando o telefone informado não existe para o `BusinessPartner`, a operação de remoção também retorna:

```http
404 Not Found
```

---

## Validação Automatizada

O comportamento de remoção é protegido por testes automatizados.

Entre os cenários validados estão:

```text
DeletePhoneNumber_ShouldReturnNoContent_WhenPhoneNumberExists
DeletePhoneNumber_ShouldReturnNotFound_WhenPhoneNumberDoesNotExist
```

O primeiro cenário valida o fluxo completo:

```text
Business Partner criado
        ↓
PhoneNumber associado
        ↓
DELETE PhoneNumber
        ↓
204 No Content
        ↓
GET PhoneNumber
        ↓
404 Not Found
```

Isso garante que a operação não apenas retorne o código HTTP esperado, mas que o telefone tenha sido efetivamente removido da persistência.

---

## Resultado da Validação

Após a alteração para `DeleteBehavior.ClientCascade`, a suíte completa de testes foi executada:

```text
53 testes executados
53 testes aprovados
0 falhas
```

A alteração foi validada sem regressões nos fluxos existentes.

---

## Resultado Arquitetural

A solução final preserva os princípios adotados pelo projeto:

- `BusinessPartner` permanece como entidade principal do agregado;
- `PhoneNumber` permanece associado ao `BusinessPartner` em uma relação 1:N;
- operações sobre telefones são realizadas através do agregado;
- regras de domínio permanecem independentes do Entity Framework Core;
- a camada Application permanece independente da implementação de persistência;
- configurações específicas do Entity Framework Core permanecem na Infrastructure;
- telefones podem ser removidos fisicamente;
- `BusinessPartner` continua utilizando inativação lógica;
- a persistência da remoção é tratada corretamente pelo Entity Framework Core;
- o comportamento é protegido por testes automatizados.

A utilização de `DeleteBehavior.ClientCascade` foi, portanto, uma decisão consciente de persistência para compatibilizar o comportamento do agregado com o rastreamento de entidades do Entity Framework Core, sem transferir responsabilidades de infraestrutura para o domínio.