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