# Testes Automatizados

Esta página documenta a estratégia de testes automatizados adotada no projeto **AgroSupply.BusinessPartners** e acompanha a evolução da cobertura ao longo da implementação da solução.

Os testes são desenvolvidos de forma incremental, juntamente com as funcionalidades e camadas da aplicação. Dessa forma, cada evolução é validada antes do avanço para a próxima etapa.

---

## Estratégia de Testes

A estratégia de qualidade acompanha a arquitetura da solução e está distribuída entre três projetos:

- **Domain.Tests** — valida entidades, regras e comportamentos do domínio.
- **Application.Tests** — valida os casos de uso e a orquestração da camada de aplicação.
- **Api.Tests** — valida os fluxos expostos através dos endpoints HTTP.

Os testes fazem parte do processo de desenvolvimento. À medida que novas responsabilidades são incorporadas à solução, seus respectivos cenários de teste também são adicionados à suíte.

---

## Evolução da Suíte de Testes

A cobertura automatizada foi construída acompanhando a própria evolução arquitetural do projeto.

A implementação começou pelo domínio, com a definição das primeiras regras de negócio e seus testes.

Em seguida, a cobertura foi ampliada para os casos de uso da camada de aplicação e, posteriormente, para os endpoints REST disponibilizados pela API.

A evolução adotada pode ser representada por:

`Domain → Domain.Tests → Application → Application.Tests → API → Api.Tests`

A suíte também acompanha as evoluções funcionais incorporadas ao projeto. Além da atualização cadastral, da inativação lógica e da associação de números de telefone, a cobertura passou a contemplar o CRUD dos telefones pertencentes ao agregado `BusinessPartner`.

---

## Cobertura Atual

Na etapa atual, os testes estão distribuídos da seguinte forma:

| Projeto de Testes | Testes | Resultado |
| --- | ---: | --- |
| Domain.Tests | 22 | Aprovados |
| Application.Tests | 16 | Aprovados |
| Api.Tests | 15 | Aprovados |
| **Total** | **53** | **53 aprovados** |

A execução completa apresenta:

- **53 testes executados**
- **53 testes aprovados**
- **0 testes com falha**
- **0 testes ignorados**

### Evidência da execução

<img width="900" alt="Evidência da execução automatizada com 53 testes aprovados e nenhuma falha" src="https://github.com/user-attachments/assets/1df00e82-6a9b-41fe-8751-44449273d1d5" />

---

## Cenários Cobertos

A suíte automatizada valida atualmente comportamentos nas três camadas da solução.

### Domínio

Os testes de domínio verificam regras e comportamentos das entidades `BusinessPartner` e `PhoneNumber`, incluindo:

- criação de Business Partner;
- validações obrigatórias;
- atualização dos dados cadastrais;
- inativação lógica;
- alteração de `IsActive`;
- registro de `DeactivatedAt`;
- criação de PhoneNumber;
- validação dos dados obrigatórios do telefone;
- inclusão de telefone no Business Partner;
- associação de múltiplos telefones ao mesmo Business Partner;
- consulta de telefone associado;
- atualização de telefone;
- remoção de telefone;
- preservação do relacionamento **1:N** entre `BusinessPartner` e `PhoneNumber`;
- utilização dos tipos `Mobile`, `Residential` e `Commercial`.

### Aplicação

Os testes da camada de aplicação validam os casos de uso implementados para:

- criação de Business Partner;
- consulta por identificador;
- listagem de Business Partners;
- atualização cadastral;
- inativação lógica;
- inclusão de telefone em Business Partner existente;
- consulta de telefone associado;
- atualização de telefone;
- remoção de telefone;
- tratamento de identificadores inexistentes nos fluxos aplicáveis;
- orquestração entre as regras de domínio e a persistência.

A camada de aplicação utiliza a abstração:

`IBusinessPartnerRepository`

mantendo os casos de uso independentes da implementação concreta de persistência.

### API

Os testes da API validam os contratos HTTP disponibilizados pela aplicação, incluindo:

- criação de Business Partner;
- recuperação por identificador;
- listagem;
- atualização;
- inativação;
- inclusão de telefone;
- consulta de telefone;
- atualização de telefone;
- remoção de telefone;
- retorno `404 Not Found` para recursos inexistentes;
- recuperação dos telefones associados ao Business Partner;
- preservação do registro após a inativação lógica.

Entre os fluxos validados está a criação seguida da recuperação do mesmo registro:

`POST → 201 Created → ID → GET → 200 OK`

A inativação também é validada de ponta a ponta:

`DELETE → 204 No Content → GET → 200 OK → IsActive = false → DeactivatedAt preenchido`

Esse cenário confirma que a operação não realiza exclusão física do Business Partner.

---

## CRUD de Telefones

A cobertura automatizada foi ampliada para contemplar as operações de manutenção dos números de telefone pertencentes ao `BusinessPartner`.

Os seguintes contratos são validados:

| Método | Endpoint | Finalidade |
| --- | --- | --- |
| POST | `/api/BusinessPartners/{id}/phone-numbers` | Adicionar telefone |
| GET | `/api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}` | Consultar telefone |
| PUT | `/api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}` | Atualizar telefone |
| DELETE | `/api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}` | Remover telefone |

A associação de telefone é validada através do fluxo:

`POST PhoneNumber → 200 OK → PhoneNumber associado ao BusinessPartner`

Também são validados os cenários em que o Business Partner ou o telefone solicitado não existe, garantindo o retorno adequado de:

`404 Not Found`

---

## Validação da Remoção de Telefone

A remoção de `PhoneNumber` possui cobertura de ponta a ponta.

O cenário positivo valida:

`DELETE PhoneNumber → 204 No Content → GET PhoneNumber → 404 Not Found`

Dessa forma, o teste verifica não apenas o código HTTP retornado pela operação de exclusão, mas também confirma que o telefone deixou efetivamente de existir na persistência.

Durante a implementação desse cenário, os testes identificaram um comportamento relacionado ao rompimento da associação obrigatória entre `BusinessPartner` e `PhoneNumber`.

A configuração de persistência foi ajustada para:

```csharp
DeleteBehavior.ClientCascade
```

A decisão permite que a remoção da entidade dependente seja corretamente tratada pelo Entity Framework Core quando o telefone é removido da coleção do agregado.

A justificativa arquitetural e os detalhes dessa escolha estão registrados na página **Decisões Técnicas — Persistência e Remoção de Telefones**.

Após o ajuste, o teste passou a ser executado com sucesso e a suíte completa permaneceu sem regressões.

---

## Evolução da Cobertura

A suíte de testes vem crescendo juntamente com as funcionalidades implementadas.

A evolução registrada até o momento é:

`26 testes → 36 testes → 53 testes`

A primeira ampliação acompanhou a inclusão da entidade `PhoneNumber` e do relacionamento **1:N** com `BusinessPartner`.

A evolução de **36 para 53 testes** acompanhou a implementação do CRUD dos telefones e ampliou a cobertura nas três camadas da solução.

A nova cobertura protege comportamentos relacionados a:

- consulta de telefone associado;
- atualização dos dados do telefone;
- remoção de telefone;
- inexistência do telefone solicitado;
- manutenção do relacionamento com o agregado;
- comportamento HTTP das novas operações;
- persistência efetiva da remoção;
- estratégia de remoção da entidade dependente através do Entity Framework Core.

Essa evolução mantém o mesmo princípio adotado desde o início do projeto: novas responsabilidades são acompanhadas por novos testes automatizados antes do avanço para as próximas funcionalidades.

---

## Execução dos Testes

A suíte completa pode ser executada a partir da raiz da solução através de:

```bash
dotnet test
```

O resultado atual é:

```text
53 testes executados
53 testes aprovados
0 testes com falha
0 testes ignorados
```

---

## Resultado

Todos os **53 testes automatizados** implementados até esta etapa foram executados com sucesso.

A suíte valida regras de domínio, casos de uso e contratos HTTP, incluindo atualização cadastral, inativação lógica, relacionamento **1:N** e manutenção dos números de telefone.

A decisão de preservar o Business Partner após sua inativação continua protegida por testes automatizados, garantindo que o registro permaneça disponível para rastreabilidade histórica com:

- `IsActive = false`;
- `DeactivatedAt` preenchido;
- demais dados cadastrais preservados.

A evolução relacionada aos telefones também está protegida pela suíte, garantindo que:

- os números de telefone sejam associados através do agregado `BusinessPartner`;
- múltiplos telefones possam pertencer ao mesmo Business Partner;
- os tipos `Mobile`, `Residential` e `Commercial` sejam representados pelo domínio;
- telefones possam ser consultados individualmente;
- seus dados possam ser atualizados;
- telefones possam ser removidos;
- a remoção seja efetivamente refletida na persistência;
- a API trate corretamente tanto os fluxos positivos quanto recursos inexistentes.

A cobertura continuará evoluindo juntamente com as próximas funcionalidades, mantendo os testes automatizados como parte integrante do processo de desenvolvimento da solução.

**Resultado: 53 testes executados, 53 aprovados e nenhuma falha.**