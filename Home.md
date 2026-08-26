# AgroSupply.BusinessPartners

API REST desenvolvida em .NET 8 para gerenciamento de parceiros de negócios em um contexto B2B, aplicando princípios de DDD, Clean Architecture e testes automatizados.

## Objetivo

O projeto tem como objetivo demonstrar a construção incremental de uma API para gestão de parceiros de negócios, mantendo separação clara de responsabilidades entre domínio, aplicação, infraestrutura e apresentação.

## Arquitetura

A solução está organizada nas seguintes camadas:

- **Domain** — entidades e regras de negócio.
- **Application** — casos de uso e abstrações.
- **Infrastructure** — persistência e integrações técnicas.
- **API** — exposição dos recursos através de endpoints REST.
- **Tests** — testes automatizados de domínio e aplicação.

## Tecnologias

- .NET 8
- ASP.NET Core Web API
- Entity Framework Core 8
- SQL Server / LocalDB
- xUnit
- Swagger / OpenAPI

## Status atual

Atualmente estão implementados e validados:

- Criação de Business Partner.
- Consulta de Business Partner por identificador.
- Persistência com Entity Framework Core.
- Migration inicial do banco de dados.
- Integração com SQL Server.
- Documentação da API através do Swagger/OpenAPI.
- Testes automatizados de domínio e aplicação.

## Validação

O primeiro fluxo vertical da aplicação foi validado ponta a ponta:

`POST → Application → Repository → EF Core → SQL Server → GET`

As evidências de execução e persistência serão mantidas na seção específica de testes e validações.

## Documentação

Esta Wiki será evoluída juntamente com o projeto, registrando arquitetura, decisões técnicas, contratos da API, modelo de dados e evidências de testes.
