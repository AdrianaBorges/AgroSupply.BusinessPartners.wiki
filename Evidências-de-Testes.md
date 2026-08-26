# Evidências de Testes

Esta página reúne as evidências de validação do projeto **AgroSupply.BusinessPartners**, contemplando testes automatizados e testes funcionais executados sobre a API.

O objetivo é registrar a evolução do projeto e demonstrar que os fluxos implementados foram validados desde a camada de domínio até a persistência dos dados.

---

## Estratégia de Validação

A validação do projeto é realizada em duas frentes:

- **Testes automatizados** — validação das regras de domínio e dos casos de uso da aplicação.
- **Testes funcionais** — validação dos endpoints da API, integração com o Entity Framework Core e persistência no SQL Server.

O primeiro fluxo vertical foi validado ponta a ponta:

`POST → Application → Repository → EF Core → SQL Server → GET`

---

## Testes Automatizados

Os testes automatizados acompanham a evolução incremental da solução e validam principalmente:

- criação de Business Partner;
- regras da entidade de domínio;
- casos de uso da camada Application;
- comportamento esperado independentemente da infraestrutura.

Os testes são implementados com **xUnit**.

---

## Validação Funcional da API

### Cenário 1 — Criação de Business Partner
<img width="1227" height="487" alt="image" src="https://github.com/user-attachments/assets/c2796c83-4dce-4826-a159-54991ce8ef2d" />

![alt](<img width="1227" height="487" alt="image" src="https://github.com/user-attachments/assets/c2796c83-4dce-4826-a159-54991ce8ef2d" />)
**Endpoint**

`POST /api/BusinessPartners`

**Objetivo**

Validar a criação de um novo Business Partner através da API e sua persistência no banco de dados.

**Dados utilizados**

```json
{
  "name": "Campo Verde Distribuidora Ltda",
  "cpf": "98765432100",
  "birthDate": "1985-10-20T00:00:00"
}