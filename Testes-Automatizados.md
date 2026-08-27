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

A suíte também acompanha as evoluções funcionais incorporadas ao projeto. Além da atualização cadastral e da inativação lógica de Business Partners, a cobertura passou a contemplar a associação de números de telefone e o relacionamento **1:N** entre `BusinessPartner` e `PhoneNumber`.

---

## Cobertura Atual

Na etapa atual, os testes estão distribuídos da seguinte forma:

| Projeto de Testes | Testes | Resultado |
| --- | ---: | --- |
| Domain.Tests | 17 | Aprovados |
| Application.Tests | 10 | Aprovados |
| Api.Tests | 9 | Aprovados |
| **Total** | **36** | **36 aprovados** |

A execução completa apresenta:

- **36 testes executados**
- **36 testes aprovados**
- **0 testes com falha**
- **0 testes ignorados**

### Evidência da execução

<img width="900" alt="Evidência da execução automatizada com 36 testes aprovados e nenhuma falha" src="https://github.com/user-attachments/assets/083ee4bd-cb6c-4bca-a3fb-92eb4392f033" />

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
- preservação do tipo e número do telefone associado.

### Aplicação

Os testes da camada de aplicação validam os casos de uso implementados para:

- criação de Business Partner;
- consulta por identificador;
- listagem de Business Partners;
- atualização cadastral;
- inativação lógica;
- inclusão de telefone em Business Partner existente;
- tratamento de identificadores inexistentes nos fluxos aplicáveis;
- orquestração entre as regras de domínio e a persistência.

### API

Os testes da API validam os principais contratos HTTP disponibilizados pela aplicação, incluindo:

- criação de Business Partner;
- recuperação por identificador;
- listagem;
- atualização;
- inativação;
- inclusão de telefone;
- retorno `404 Not Found` para registros inexistentes;
- recuperação dos telefones associados ao Business Partner;
- preservação do registro após a inativação lógica.

Entre os fluxos validados está a criação seguida da recuperação do mesmo registro:

`POST → 201 Created → ID → GET → 200 OK`

A inativação também é validada de ponta a ponta:

`DELETE → 204 No Content → GET → 200 OK → IsActive = false → DeactivatedAt preenchido`

Esse cenário confirma que a operação não realiza exclusão física do Business Partner.

A associação de telefone também passou a fazer parte da cobertura automatizada:

`POST PhoneNumber → 200 OK → PhoneNumber associado ao BusinessPartner`

O fluxo contempla tanto a inclusão de telefone em um Business Partner existente quanto o retorno `404 Not Found` quando o identificador informado não corresponde a um registro existente.

---

## Evolução da Cobertura

A inclusão da entidade `PhoneNumber` e do relacionamento **1:N** com `BusinessPartner` ampliou a cobertura automatizada nas camadas de domínio, aplicação e API.

A suíte evoluiu de:

`26 testes → 36 testes`

A nova cobertura protege comportamentos relacionados a:

- criação e validação de PhoneNumber;
- associação de telefones ao agregado `BusinessPartner`;
- associação de múltiplos telefones;
- caso de uso de inclusão de telefone;
- fluxo positivo da inclusão através da API;
- tratamento de Business Partner inexistente.

Essa evolução mantém o mesmo princípio adotado desde o início do projeto: novas responsabilidades são acompanhadas por novos testes automatizados antes do avanço para as próximas funcionalidades.

---

## Resultado

Todos os **36 testes automatizados** implementados até esta etapa foram executados com sucesso.

A suíte atual valida não apenas os retornos HTTP, mas também regras de negócio importantes da solução, incluindo atualização cadastral, inativação lógica e associação de números de telefone.

A decisão de preservar o Business Partner após sua inativação continua protegida por testes automatizados, garantindo que o registro permaneça disponível para rastreabilidade histórica com:

- `IsActive = false`;
- `DeactivatedAt` preenchido;
- demais dados cadastrais preservados.

A evolução relacionada aos telefones também está protegida pela suíte, garantindo que:

- os números de telefone sejam associados através do agregado `BusinessPartner`;
- múltiplos telefones possam pertencer ao mesmo Business Partner;
- os dados do telefone sejam preservados;
- a API trate corretamente tanto o fluxo positivo quanto a inexistência do Business Partner.

A cobertura continuará evoluindo juntamente com as próximas funcionalidades, mantendo os testes automatizados como parte integrante do processo de desenvolvimento da solução.

**Resultado: 36 testes executados, 36 aprovados e nenhuma falha.**