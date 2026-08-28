# AgroSupply.BusinessPartners

API REST desenvolvida em **.NET 8** para gerenciamento de parceiros de negócios e relacionamentos comerciais em um contexto B2B, aplicando princípios de **DDD**, **Clean Architecture**, persistência com **Entity Framework Core**, documentação **Swagger/OpenAPI** e testes automatizados.

O projeto foi desenvolvido de forma incremental, mantendo separação clara de responsabilidades entre domínio, aplicação, infraestrutura e apresentação.

---

## Objetivo

O objetivo do **AgroSupply.BusinessPartners** é disponibilizar uma API para gerenciamento de parceiros de negócios, seus números de telefone e seus relacionamentos comerciais B2B, demonstrando uma implementação simples, testável, documentada e preparada para evolução.

A solução contempla atualmente três conceitos principais:

```text
BusinessPartner
      │
      │ 1:N
      ▼
PhoneNumber

BusinessPartner (Supplier)
      │
      │ B2B
      ▼
BusinessPartner (Buyer)