# Documentação da API — Swagger e OpenAPI

Esta página documenta a estratégia adotada para disponibilização e manutenção da documentação técnica da API do projeto **AgroSupply.BusinessPartners**.

A API utiliza **Swagger/OpenAPI** para expor de forma padronizada seus endpoints, contratos de entrada, códigos de resposta e schemas.

---

## Swagger UI

Durante a execução da aplicação em ambiente de desenvolvimento, a documentação interativa pode ser acessada através de:

`/swagger`

A interface permite visualizar e testar os endpoints disponibilizados pela API.

Atualmente são expostas as seguintes operações:

| Método | Endpoint | Finalidade |
| --- | --- | --- |
| POST | `/api/BusinessPartners` | Criação de Business Partner |
| GET | `/api/BusinessPartners` | Listagem de Business Partners |
| GET | `/api/BusinessPartners/{id}` | Consulta por identificador |
| PUT | `/api/BusinessPartners/{id}` | Atualização cadastral |
| DELETE | `/api/BusinessPartners/{id}` | Inativação lógica |
| POST | `/api/BusinessPartners/{id}/phone-numbers` | Associação de telefone ao Business Partner |

### Evidência

> Inserir aqui a evidência geral do Swagger contendo os endpoints documentados.

---

## Documento OpenAPI

Além da interface gráfica, a aplicação disponibiliza o documento OpenAPI gerado automaticamente em:

`/swagger/v1/swagger.json`

Esse documento representa o contrato técnico da API em formato JSON e pode ser utilizado por ferramentas de integração, geração de clientes, testes e documentação.

A geração do documento é realizada pelo **Swashbuckle.AspNetCore**.

---

## XML Documentation

A geração de documentação XML está habilitada no projeto da API através da configuração:

```xml
<GenerateDocumentationFile>true</GenerateDocumentationFile>
<NoWarn>$(NoWarn);1591</NoWarn>