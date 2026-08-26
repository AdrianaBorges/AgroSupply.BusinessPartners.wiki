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

Atualmente, a suíte também cobre as evoluções relacionadas à atualização cadastral e à inativação lógica de Business Partners.

---

## Cobertura Atual

Na etapa atual, os testes estão distribuídos da seguinte forma:

| Projeto de Testes | Testes | Resultado |
| --- | ---: | --- |
| Domain.Tests | 11 | Aprovados |
| Application.Tests | 8 | Aprovados |
| Api.Tests | 7 | Aprovados |
| **Total** | **26** | **26 aprovados** |

A execução completa apresenta:

- **26 testes executados**
- **26 testes aprovados**
- **0 testes com falha**
- **0 testes ignorados**

### Evidência da execução

<img width="900" alt="Evidência da execução automatizada com 26 testes aprovados e nenhuma falha" src="https://github.com/user-attachments/assets/c4985d6f-16c3-43cb-aa2a-9e74fd83177f" />

---

## Cenários Cobertos

A suíte automatizada valida atualmente comportamentos nas três camadas da solução.

### Domínio

Os testes de domínio verificam regras e comportamentos da entidade `BusinessPartner`, incluindo:

- criação da entidade;
- validações obrigatórias;
- atualização dos dados cadastrais;
- inativação lógica;
- alteração de `IsActive`;
- registro de `DeactivatedAt`.

### Aplicação

Os testes da camada de aplicação validam os casos de uso implementados para:

- criação de Business Partner;
- consulta por identificador;
- listagem de Business Partners;
- atualização cadastral;
- inativação lógica;
- tratamento de identificadores inexistentes nos fluxos aplicáveis.

### API

Os testes da API validam os principais contratos HTTP disponibilizados pela aplicação, incluindo:

- criação de Business Partner;
- recuperação por identificador;
- listagem;
- atualização;
- inativação;
- retorno `404 Not Found` para registros inexistentes;
- preservação do registro após a inativação lógica.

Entre os fluxos validados está a criação seguida da recuperação do mesmo registro:

`POST → 201 Created → ID → GET → 200 OK`

A inativação também é validada de ponta a ponta:

`DELETE → 204 No Content → GET → 200 OK → IsActive = false → DeactivatedAt preenchido`

Esse cenário confirma que a operação não realiza exclusão física do Business Partner.

---

## Resultado

Todos os **26 testes automatizados** implementados até esta etapa foram executados com sucesso.

A suíte atual valida não apenas os retornos HTTP, mas também regras de negócio importantes da solução, incluindo atualização cadastral e inativação lógica.

A decisão de preservar o Business Partner após sua inativação também está protegida por testes automatizados, garantindo que o registro permaneça disponível para rastreabilidade histórica com:

- `IsActive = false`;
- `DeactivatedAt` preenchido;
- demais dados cadastrais preservados.

A cobertura continuará evoluindo juntamente com as próximas funcionalidades, mantendo os testes automatizados como parte integrante do processo de desenvolvimento da solução.