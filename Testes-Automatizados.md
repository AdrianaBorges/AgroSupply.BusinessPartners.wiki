# Testes Automatizados

Esta página documenta a estratégia de testes automatizados adotada no projeto **AgroSupply.BusinessPartners** e acompanha sua evolução ao longo da implementação da solução.

Os testes são desenvolvidos de forma incremental, juntamente com as funcionalidades e camadas da aplicação, permitindo que cada etapa da evolução do projeto seja validada antes do avanço para a próxima.

---

## Estratégia de Testes

A estratégia de qualidade acompanha a própria arquitetura da solução.

Atualmente, os testes estão distribuídos entre:

- **Domain.Tests** — valida entidades, regras e comportamentos do domínio.
- **Application.Tests** — valida os casos de uso e a orquestração da camada de aplicação.
- **Api.Tests** — valida o comportamento exposto através dos endpoints HTTP.

Os testes não são tratados como uma etapa posterior à implementação. À medida que novas responsabilidades são incorporadas à solução, os respectivos testes são adicionados e passam a fazer parte da validação contínua do projeto.

---

## Evolução da Suíte de Testes

A suíte de testes evolui juntamente com a arquitetura e com as funcionalidades implementadas no projeto.

A construção iniciou pela camada de domínio, onde as primeiras regras de negócio foram definidas e validadas através do **Domain.Tests**.

Com a evolução da solução para os casos de uso, foi incorporado o **Application.Tests**, mantendo a validação automatizada da camada de aplicação.

Ao disponibilizar os primeiros endpoints REST, a estratégia foi novamente ampliada com o **Api.Tests**, permitindo validar também o comportamento da aplicação através da interface HTTP.

Essa evolução pode ser representada da seguinte forma:

`Domain → Domain.Tests → Application → Application.Tests → API → Api.Tests`

### Execução Atual

Na etapa atual, a suíte possui:

| Projeto de Testes | Testes | Resultado |
| --- | ---: | --- |
| Domain.Tests | 8 | Aprovados |
| Application.Tests | 6 | Aprovados |
| Api.Tests | 5 | Aprovados |
| **Total** | **19** | **19 aprovados** |

A execução completa foi concluída com:

- **19 testes executados**
- **19 testes aprovados**
- **0 testes com falha**
- **0 testes ignorados**

<img width="900" alt="Execução da suíte automatizada com 19 testes aprovados" src="https://github.com/user-attachments/assets/06bb6067-eeb4-46d2-9cb8-f3e5d3df6100" />

### Resultado

Todos os testes automatizados implementados até esta etapa da evolução da solução foram executados com sucesso.

Nesta evolução, a camada de API passou a contar também com a validação automatizada do fluxo positivo completo de criação e recuperação de um Business Partner:

`POST → 201 Created → ID → GET → 200 OK`

A evolução da suíte acompanha diretamente a evolução funcional da aplicação.

Nesta etapa, a implementação da atualização de Business Partners ampliou a cobertura automatizada nas camadas de domínio, aplicação e API, incluindo a alteração dos dados da entidade, o tratamento de Business Partner inexistente e os comportamentos HTTP `200 OK` e `404 Not Found`.

Os testes continuam sendo incorporados durante o desenvolvimento das funcionalidades, mantendo a validação automatizada como parte do processo de construção da solução.