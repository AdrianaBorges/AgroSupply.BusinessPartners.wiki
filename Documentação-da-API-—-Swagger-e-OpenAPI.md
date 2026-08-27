# Documentação da API — Swagger e OpenAPI

Esta página documenta a estratégia adotada para disponibilização e manutenção da documentação técnica da API do projeto **AgroSupply.BusinessPartners**.

A API utiliza **Swagger/OpenAPI** para expor de forma padronizada seus endpoints, contratos de entrada, códigos de resposta e schemas.

A documentação técnica é gerada a partir da própria aplicação e evolui juntamente com os contratos disponibilizados pela API.

---

## Swagger UI

Durante a execução da aplicação em ambiente de desenvolvimento, a documentação interativa pode ser acessada através de:

`/swagger`

A interface permite visualizar e testar os endpoints disponibilizados pela API.

Atualmente são expostas **9 operações REST**:

| Método | Endpoint | Finalidade |
| --- | --- | --- |
| POST | `/api/BusinessPartners` | Criação de Business Partner |
| GET | `/api/BusinessPartners` | Listagem de Business Partners |
| GET | `/api/BusinessPartners/{id}` | Consulta por identificador |
| PUT | `/api/BusinessPartners/{id}` | Atualização cadastral |
| DELETE | `/api/BusinessPartners/{id}` | Inativação lógica |
| POST | `/api/BusinessPartners/{id}/phone-numbers` | Associação de telefone |
| GET | `/api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}` | Consulta de telefone |
| PUT | `/api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}` | Atualização de telefone |
| DELETE | `/api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}` | Remoção de telefone |

As rotas de `PhoneNumber` permanecem subordinadas ao `BusinessPartner`, refletindo o relacionamento **1:N** e a modelagem adotada para o agregado.

---

## Evidência Geral do Swagger

A visão geral do Swagger permite visualizar em um único ponto os endpoints disponibilizados pela aplicação e os schemas utilizados pelos contratos HTTP.

> **INSERIR AQUI A NOVA EVIDÊNCIA DO SWAGGER COM AS 9 OPERAÇÕES**

A evidência deve apresentar as operações de Business Partner e o CRUD completo de `PhoneNumber`.

---

## Evidência da Documentação do Endpoint

O endpoint de criação demonstra a integração entre os comentários XML, os contratos da API e os códigos de resposta documentados.

A operação:

`POST /api/BusinessPartners`

apresenta:

- descrição da finalidade da operação;
- descrição dos dados de entrada;
- schema da requisição;
- código `201 Created`;
- código `400 Bad Request`.

<img width="900" alt="Evidência da documentação do endpoint de criação de Business Partner no Swagger, apresentando contrato de entrada e respostas HTTP 201 Created e 400 Bad Request" src="https://github.com/user-attachments/assets/342b2d18-0d45-4c7e-b2e9-79666627920c" />

---

## Documento OpenAPI

Além da interface gráfica, a aplicação disponibiliza o documento OpenAPI gerado automaticamente em:

`/swagger/v1/swagger.json`

Esse documento representa o contrato técnico da API em formato JSON e pode ser utilizado por ferramentas de:

- integração;
- geração de clientes;
- testes;
- documentação;
- inspeção dos contratos disponibilizados pela aplicação.

A geração do documento é realizada pelo **Swashbuckle.AspNetCore**.

Com a evolução do CRUD de telefones, o documento OpenAPI também passou a representar as operações:

```text
GET    /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
PUT    /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
DELETE /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

---

## XML Documentation

A geração de documentação XML está habilitada no projeto da API através da configuração:

```xml
<GenerateDocumentationFile>true</GenerateDocumentationFile>
<NoWarn>$(NoWarn);1591</NoWarn>
```

O arquivo XML é gerado durante o processo de build e incorporado à configuração do Swagger.

```csharp
builder.Services.AddSwaggerGen(options =>
{
    var xmlFile = $"{typeof(Program).Assembly.GetName().Name}.xml";
    var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);

    options.IncludeXmlComments(xmlPath);
});
```

Dessa forma, os comentários XML presentes nos controllers passam a compor automaticamente a documentação OpenAPI.

---

## Documentação dos Endpoints

Os endpoints possuem comentários XML diretamente associados às respectivas operações.

Exemplo:

```csharp
/// <summary>
/// Creates a new Business Partner.
/// </summary>
/// <param name="request">Business Partner data.</param>
/// <returns>The created Business Partner.</returns>
```

As operações relacionadas aos telefones seguem o mesmo padrão.

Exemplo:

```csharp
/// <summary>
/// Updates a phone number from an existing Business Partner.
/// </summary>
/// <param name="id">Business Partner identifier.</param>
/// <param name="phoneNumberId">Phone number identifier.</param>
/// <param name="request">Updated phone number data.</param>
/// <returns>The updated phone number.</returns>
```

A documentação permanece próxima ao código que representa o contrato HTTP, reduzindo o risco de divergência entre implementação e documentação.

---

## Contratos Documentados

Os contratos de entrada utilizados pela API são apresentados automaticamente pelo Swagger através dos schemas OpenAPI.

Atualmente são utilizados:

```text
CreateBusinessPartnerRequest
UpdateBusinessPartnerRequest
AddPhoneNumberRequest
UpdatePhoneNumberRequest
```

O novo contrato:

`UpdatePhoneNumberRequest`

é utilizado pelo endpoint:

```http
PUT /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

Exemplo:

```json
{
  "type": 2,
  "number": "2133334444"
}
```

---

## PhoneNumberType

O Swagger também representa o enum utilizado para classificação dos telefones:

`PhoneNumberType`

Os valores suportados são:

| Valor | Tipo | Representação funcional |
| ---: | --- | --- |
| `1` | `Mobile` | Celular |
| `2` | `Residential` | Residencial |
| `3` | `Commercial` | Comercial |

A nomenclatura técnica permanece em inglês, seguindo o padrão adotado para código e contratos da API.

---

## Códigos de Resposta

Os principais códigos HTTP são declarados explicitamente através de `ProducesResponseType`.

Exemplo:

```csharp
[ProducesResponseType(StatusCodes.Status201Created)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
```

Entre os códigos utilizados pela API estão:

| Código | Significado | Aplicação |
| ---: | --- | --- |
| `200` | OK | Consultas, atualizações e associação de telefone |
| `201` | Created | Criação de Business Partner |
| `204` | No Content | Inativação de Business Partner e remoção de telefone |
| `400` | Bad Request | Requisição inválida |
| `404` | Not Found | Business Partner ou PhoneNumber não encontrado |

Essa declaração permite que o documento OpenAPI represente corretamente os possíveis resultados de cada operação.

---

## CRUD de PhoneNumber no Swagger

A evolução mais recente da API completou as operações disponibilizadas para `PhoneNumber`.

### Inclusão

```http
POST /api/BusinessPartners/{id}/phone-numbers
```

Retornos documentados:

```text
200 OK
400 Bad Request
404 Not Found
```

### Consulta

```http
GET /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

Retornos documentados:

```text
200 OK
404 Not Found
```

### Atualização

```http
PUT /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

Retornos documentados:

```text
200 OK
400 Bad Request
404 Not Found
```

### Remoção

```http
DELETE /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

Retornos documentados:

```text
204 No Content
404 Not Found
```

Com essa evolução, o Swagger passou a representar o CRUD das duas entidades principais da solução.

---

## Semântica das Operações DELETE

Embora ambos utilizem o verbo HTTP `DELETE`, as duas operações possuem comportamentos de domínio diferentes.

### BusinessPartner

```http
DELETE /api/BusinessPartners/{id}
```

Representa uma **inativação lógica**:

```text
IsActive = false
DeactivatedAt = data/hora da inativação
```

Retorno de sucesso:

```text
204 No Content
```

### PhoneNumber

```http
DELETE /api/BusinessPartners/{id}/phone-numbers/{phoneNumberId}
```

Representa a **remoção física do telefone** pertencente ao agregado.

Retorno de sucesso:

```text
204 No Content
```

Essa diferença é documentada funcionalmente na Wiki, enquanto o Swagger permanece responsável pela documentação do contrato HTTP.

---

## Padrão de Idioma

Foi adotada uma separação entre a documentação técnica diretamente associada ao código e a documentação explicativa do projeto.

Os elementos técnicos permanecem em **inglês**, incluindo:

- código-fonte;
- classes, métodos e propriedades;
- endpoints e contratos;
- XML Documentation Comments;
- descrições apresentadas pelo Swagger;
- documento OpenAPI.

A documentação destinada à apresentação e compreensão do projeto permanece em **português (pt-BR)**, incluindo:

- README;
- Wiki;
- arquitetura;
- decisões técnicas;
- instruções de execução;
- evidências de testes.

Mensagens de negócio destinadas ao consumidor da aplicação também permanecem em **português (pt-BR)**.

Essa decisão mantém consistência na nomenclatura técnica da solução sem comprometer a clareza da documentação do projeto.

---

## Integração com a Evolução da Aplicação

A documentação OpenAPI acompanha a própria evolução funcional da solução.

O fluxo adotado pode ser representado por:

```text
Nova operação
      ↓
Controller
      ↓
XML Documentation
      ↓
ProducesResponseType
      ↓
Build
      ↓
Swagger / OpenAPI
```

Dessa forma, alterações nos contratos técnicos permanecem próximas à implementação que representam.

A evolução do CRUD de `PhoneNumber` foi incorporada seguindo o mesmo padrão já utilizado para os endpoints de `BusinessPartner`.

---

## Testes Relacionados aos Contratos HTTP

Os endpoints documentados no Swagger possuem cobertura automatizada através do projeto:

`AgroSupply.BusinessPartners.Api.Tests`

Atualmente são **15 testes de API**.

A suíte completa da solução possui:

```text
53 testes executados
53 testes aprovados
0 falhas
```

Entre os cenários relacionados aos novos endpoints estão:

- consulta de telefone existente;
- consulta de telefone inexistente;
- atualização de telefone;
- atualização de telefone inexistente;
- remoção de telefone;
- remoção de telefone inexistente.

---

## Resultado

A documentação Swagger/OpenAPI encontra-se integrada ao processo de build e à própria implementação da API.

Com a evolução atual, a solução disponibiliza:

- documentação interativa de **9 operações REST**;
- contrato OpenAPI em formato JSON;
- descrição das operações;
- documentação dos parâmetros;
- schemas dos contratos;
- códigos HTTP esperados;
- documentação do CRUD completo de `PhoneNumber`;
- possibilidade de execução das operações diretamente pelo Swagger UI.

A documentação técnica evolui juntamente com a implementação da API, mantendo o contrato publicado alinhado ao comportamento da aplicação.

**Estado atual: 9 operações REST documentadas, 15 testes de API e 53 testes automatizados aprovados na solução.**