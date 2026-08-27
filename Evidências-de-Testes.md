## Cenário 10 — Consulta Individual de PhoneNumber

### Endpoint

```http
GET /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

### Objetivo

Validar a recuperação individual de um telefone pertencente ao Business Partner, utilizando os identificadores do parceiro e do telefone associado.

### Identificadores utilizados

```text
BusinessPartnerId = 9163C6B9-39D6-461B-B177-3F0B9C645E5E
PhoneNumberId     = 5535E839-B980-4D3F-A3C1-082651274195
```

### Resultado esperado

- retorno HTTP `200 OK`;
- recuperação do telefone correto;
- preservação de `Id`, `Type` e `Number`;
- vínculo da operação ao Business Partner informado.

### Evidência — Consulta via Swagger

<!-- INSERIR AQUI A URL DA EVIDÊNCIA DO GET 200 -->

### Resultado obtido

A requisição retornou HTTP `200 OK`.

O telefone foi recuperado com os seguintes dados:

```text
Id     = 5535E839-B980-4D3F-A3C1-082651274195
Type   = 1
Number = 21999999999
```

O resultado confirmou que o endpoint recupera corretamente um `PhoneNumber` pertencente ao Business Partner informado.

**Resultado: consulta individual de PhoneNumber validada com sucesso.**

---

## Cenário 11 — Atualização de PhoneNumber

### Endpoint

```http
PUT /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

### Objetivo

Validar a alteração do tipo e do número de um telefone existente, preservando seu identificador e confirmando a persistência das alterações no SQL Server.

### Identificadores utilizados

```text
BusinessPartnerId = 9163C6B9-39D6-461B-B177-3F0B9C645E5E
PhoneNumberId     = 5535E839-B980-4D3F-A3C1-082651274195
```

### Dados utilizados

```json
{
  "type": 2,
  "number": "2133334444"
}
```

O valor `2` corresponde a:

```text
Residential
```

### Resultado esperado

- retorno HTTP `200 OK`;
- preservação do identificador do telefone;
- atualização de `Type`;
- atualização de `Number`;
- manutenção da associação com o Business Partner;
- persistência das alterações no SQL Server.

### Evidência — Atualização via Swagger

<!-- INSERIR AQUI A URL DA EVIDÊNCIA DO PUT 200 -->

### Resultado obtido

A operação retornou HTTP `200 OK`.

O identificador do telefone foi preservado e os dados passaram de:

```text
Antes
Type   = 1
Number = 21999999999
```

para:

```text
Depois
Type   = 2
Number = 2133334444
```

### Evidência — Persistência no SQL Server

A persistência da alteração foi validada através da consulta:

```sql
SELECT
    Id,
    Type,
    Number,
    BusinessPartnerId
FROM dbo.PhoneNumbers
WHERE Id = '5535E839-B980-4D3F-A3C1-082651274195';
```

<img width="900" alt="Evidência da persistência da atualização de PhoneNumber no SQL Server" src="https://github.com/user-attachments/assets/830072a3-92a5-4435-ba31-a12d0d46109a" />

A consulta confirmou:

```text
Id                = 5535E839-B980-4D3F-A3C1-082651274195
Type              = 2
Number            = 2133334444
BusinessPartnerId = 9163C6B9-39D6-461B-B177-3F0B9C645E5E
```

O `PhoneNumberId` e o `BusinessPartnerId` permaneceram inalterados, confirmando que a operação atualizou os dados do telefone sem alterar sua identidade ou associação.

**Resultado: atualização de PhoneNumber validada com sucesso de ponta a ponta.**

---

## Cenário 12 — Remoção de PhoneNumber

### Endpoint

```http
DELETE /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

### Objetivo

Validar a remoção física de um telefone pertencente ao Business Partner e confirmar que o registro deixa de estar disponível tanto através da API quanto no SQL Server.

Diferentemente do `BusinessPartner`, que utiliza inativação lógica, a remoção de `PhoneNumber` representa exclusão física da entidade dependente.

### Identificadores utilizados

```text
BusinessPartnerId = 9163C6B9-39D6-461B-B177-3F0B9C645E5E
PhoneNumberId     = 5535E839-B980-4D3F-A3C1-082651274195
```

### Resultado esperado

- retorno HTTP `204 No Content`;
- remoção do telefone da coleção do Business Partner;
- exclusão física do registro da tabela `PhoneNumbers`;
- consulta posterior através da API retornando `404 Not Found`;
- consulta posterior no SQL Server sem retornar registros.

### Evidência — Remoção via Swagger

<img width="900" alt="Evidência da remoção de PhoneNumber via Swagger com retorno HTTP 204 No Content" src="https://github.com/user-attachments/assets/9352a44c-a312-4be4-872b-96ff889b4b6f" />

### Resultado obtido

A operação retornou:

```text
204 No Content
```

confirmando que a solicitação de remoção foi processada com sucesso.

### Evidência — Consulta após a remoção

Após o `DELETE`, foi realizada uma nova consulta utilizando exatamente os mesmos identificadores:

```http
GET /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

<img width="900" alt="Evidência da consulta de PhoneNumber após remoção com retorno HTTP 404 Not Found" src="https://github.com/user-attachments/assets/cc11d387-60be-4292-b255-9353de980322" />

A API retornou:

```text
404 Not Found
```

confirmando que o telefone removido não pode mais ser recuperado através do endpoint.

### Evidência — Exclusão física no SQL Server

A remoção também foi validada diretamente no banco de dados através da consulta:

```sql
SELECT
    Id,
    Type,
    Number,
    BusinessPartnerId
FROM dbo.PhoneNumbers
WHERE Id = '5535E839-B980-4D3F-A3C1-082651274195';
```

<img width="900" alt="Evidência no SQL Server confirmando a exclusão física do PhoneNumber com zero registros retornados" src="https://github.com/user-attachments/assets/306d4415-2216-487a-a9e1-ccbef9a06657" />

A consulta não retornou registros para o identificador informado.

```text
0 rows
```

Isso confirma que o `PhoneNumber` foi fisicamente removido da tabela `PhoneNumbers`.

### Validação adicional — Atualização após remoção

Como validação complementar, foi realizada uma tentativa de atualização do mesmo telefone após sua remoção:

```http
PUT /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

A operação retornou:

```text
404 Not Found
```

### Evidência — Tentativa de atualização após remoção

<img width="900" alt="Evidência da tentativa de atualização de PhoneNumber após remoção com retorno HTTP 404 Not Found" src="https://github.com/user-attachments/assets/720e5b39-d194-4c2e-9df1-c4003865b291" />

O resultado confirma que um `PhoneNumber` removido também não pode ser posteriormente atualizado.

### Fluxo validado

```text
PhoneNumber existente
        │
        ▼
GET
        │
        └── 200 OK
        │
        ▼
PUT
        │
        └── 200 OK
        │
        ▼
SQL Server
        │
        └── alteração persistida
        │
        ▼
DELETE
        │
        └── 204 No Content
        │
        ▼
GET
        │
        └── 404 Not Found
        │
        ▼
PUT
        │
        └── 404 Not Found
        │
        ▼
SQL Server
        │
        └── 0 rows
```

**Resultado: remoção física de PhoneNumber validada com sucesso de ponta a ponta.**

---

## Validação Automatizada da Remoção

Durante a implementação do `DELETE` de telefone, o teste automatizado identificou um comportamento importante na persistência.

A configuração inicial:

```csharp
DeleteBehavior.Restrict
```

não permitia que o Entity Framework Core persistisse corretamente a remoção de uma entidade dependente pertencente a uma relação obrigatória.

O teste expôs a falha durante `SaveChangesAsync`.

Após a análise, o relacionamento foi ajustado para:

```csharp
DeleteBehavior.ClientCascade
```

A suíte completa foi executada novamente após a alteração:

```text
53 testes executados
53 testes aprovados
0 falhas
```

A decisão técnica está documentada em detalhes na página **Decisões Técnicas — Persistência e Remoção de Telefones**.

---

## Resultado Geral da Validação

Os fluxos funcionais documentados comprovam:

```text
BusinessPartner
      │
      ├── POST
      ├── GET
      ├── GET All
      ├── PUT
      └── DELETE → inativação lógica

PhoneNumber
      │
      ├── POST
      ├── GET
      ├── PUT
      └── DELETE → remoção física
```

As validações realizadas confirmam:

- criação e persistência de Business Partner;
- consulta por identificador;
- listagem;
- atualização cadastral;
- inativação lógica;
- preservação histórica após a inativação;
- relacionamento **1:N** entre `BusinessPartner` e `PhoneNumber`;
- inclusão e persistência de telefone;
- recuperação dos telefones associados;
- consulta individual de `PhoneNumber`;
- atualização de `PhoneNumber`;
- persistência das alterações no SQL Server;
- remoção física de `PhoneNumber`;
- retorno `404 Not Found` após sua remoção;
- confirmação da exclusão física através do SQL Server;
- retorno `404 Not Found` na tentativa de atualização após a remoção;
- tratamento de operações sobre telefone inexistente;
- integração entre API, Application, Domain, Infrastructure e SQL Server.

A suíte completa encontra-se atualmente em:

```text
53 testes executados
53 testes aprovados
0 falhas
0 ignorados
```



Com a conclusão dos cenários funcionais de consulta, atualização e remoção de `PhoneNumber`, o CRUD atualmente implementado para telefones encontra-se validado tanto por **testes automatizados** quanto por **evidências funcionais de ponta a ponta**.

**Resultado geral: 53 testes automatizados aprovados e fluxos funcionais do BusinessPartner e PhoneNumber validados com sucesso.**