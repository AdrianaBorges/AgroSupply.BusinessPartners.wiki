# Evidências Funcionais - B2B

Esta página reúne as evidências funcionais da evolução B2B do projeto, demonstrando a criação, persistência e consulta de relacionamentos comerciais entre parceiros de negócio.

## 1. Criação do relacionamento comercial

O endpoint `POST /api/business-relationships` permite estabelecer uma relação comercial entre dois parceiros ativos, representando os papéis de fornecedor (`Supplier`) e comprador (`Buyer`).

**Resultado esperado:** `201 Created`

<img width="900" alt="Criação de relacionamento B2B - 201 Created" src="https://github.com/user-attachments/assets/4a4641ba-d773-4303-adb4-0ebcaab88ad0" />

---

## 2. Persistência no banco de dados

Após a criação, o relacionamento é persistido na tabela `BusinessRelationships`, mantendo os identificadores do fornecedor e comprador, status e datas de controle.

<img width="900" alt="Persistência do relacionamento B2B" src="https://github.com/user-attachments/assets/9383251e-e6c9-4f62-88ad-9e14e2251dc2" />

---

## 3. Consulta do relacionamento

O endpoint `GET /api/business-relationships/{id}` permite recuperar um relacionamento comercial existente.

**Resultado esperado:** `200 OK`

<img width="900" alt="Consulta de relacionamento B2B - 200 OK" src="https://github.com/user-attachments/assets/04ec503f-5bb3-41c9-8e9e-1aa4613d7000" />

---

## 4. Consulta de relacionamento inexistente

Quando o identificador informado não corresponde a um relacionamento existente, a API retorna corretamente:

**Resultado esperado:** `404 Not Found`

<img width="900" alt="Relacionamento B2B inexistente - 404 Not Found" src="https://github.com/user-attachments/assets/bfee9a56-7cda-4795-aa0b-fe4fc9f18e48" />

---

## 5. Desativação do relacionamento comercial

O endpoint `DELETE /api/business-relationships/{id}` realiza a desativação lógica do relacionamento comercial, preservando seu histórico no banco de dados.

**Resultado esperado:** `204 No Content`

<img width="900" alt="Desativação de relacionamento B2B - 204 No Content" src="https://github.com/user-attachments/assets/53829999-f3fa-4c97-8d7e-f2a40c28bc2e" />

Após a desativação, o relacionamento permanece disponível para consulta, porém com status `Inactive` (`2`) e `DeactivatedAt` preenchido.

**Resultado da consulta:** `200 OK`

<img width="900" alt="Relacionamento B2B após desativação - Status Inactive" src="https://github.com/user-attachments/assets/5e51b3ba-2e70-4b35-a8b3-d8e7df3bcf0b" />

---

## 6. Validação de autorrelacionamento

A API impede que um parceiro de negócio estabeleça uma relação comercial consigo mesmo.

Quando o mesmo identificador é informado como fornecedor (`Supplier`) e comprador (`Buyer`), a requisição é rejeitada.

**Resultado esperado:** `400 Bad Request`

**Mensagem retornada:**  
`Um parceiro de negócio não pode estabelecer uma relação comercial consigo mesmo.`

<img width="900" alt="Validação de autorrelacionamento B2B - 400 Bad Request" src="https://github.com/user-attachments/assets/76b3b8bb-d8bc-4e86-ab68-bf5e98018224" />

---

## 7. Validação de fornecedor inexistente

A API valida a existência do parceiro informado como fornecedor (`Supplier`) antes de criar o relacionamento comercial.

Quando o identificador do fornecedor não corresponde a um parceiro cadastrado, o relacionamento não é criado.

**Resultado esperado:** `404 Not Found`

<img width="900" alt="Validação de fornecedor inexistente B2B - 404 Not Found" src="https://github.com/user-attachments/assets/4441a2bd-f3f8-422e-a6d5-8af25dbef206" />

---

## 8. Validação de comprador inexistente

A API valida a existência do parceiro informado como comprador (`Buyer`) antes de criar o relacionamento comercial.

Quando o identificador do comprador não corresponde a um parceiro cadastrado, o relacionamento não é criado.

**Resultado esperado:** `404 Not Found`

<img width="900" alt="Validação de comprador inexistente B2B - 404 Not Found" src="https://github.com/user-attachments/assets/0ba4a31f-febf-4a29-9e57-e26426b8db8f" />

---

## 9. Validação de fornecedor inativo

A API valida se o parceiro informado como fornecedor (`Supplier`) está ativo antes de criar o relacionamento comercial.

Quando o fornecedor está inativo, o relacionamento não é criado.

**Resultado esperado:** `404 Not Found`

<img width="900" alt="Validação de fornecedor inativo B2B - 404 Not Found" src="https://github.com/user-attachments/assets/37076819-3746-4759-b152-106f235990c3" />

---

## 10. Validação de relacionamento comercial duplicado

A API impede a criação de um novo relacionamento comercial quando já existe um relacionamento ativo entre o mesmo fornecedor (`Supplier`) e comprador (`Buyer`).

Ao tentar cadastrar novamente a mesma relação comercial ativa, a operação é rejeitada.

**Resultado esperado:** `409 Conflict`

**Mensagem:** `Já existe um relacionamento comercial ativo entre os parceiros informados.`

<img width="900" alt="Validação de relacionamento comercial duplicado B2B - 409 Conflict" src="https://github.com/user-attachments/assets/f3b47a73-d55c-465b-991f-0f9d7d3f862c" />

## 11. Validação do logging estruturado

A API utiliza `ILogger<T>` para registrar eventos relevantes dos fluxos de negócio por meio de logging estruturado.

No cenário abaixo, foi realizada uma nova tentativa de criação de um relacionamento comercial já existente entre o mesmo fornecedor (`Supplier`) e comprador (`Buyer`).

**Resultado esperado:** registro do conflito no log da aplicação com nível `Warning`.

**Mensagem:** `Já existe um relacionamento comercial ativo entre os parceiros informados.`

O log registra os identificadores técnicos envolvidos na operação e evita a exposição de dados pessoais sensíveis, como CPF, nome e telefone.

<img width="900" alt="Validação do logging estruturado - conflito de relacionamento B2B" src="https://github.com/user-attachments/assets/1cace4ea-a9b4-4deb-9a7f-723dbde57a6b" />
