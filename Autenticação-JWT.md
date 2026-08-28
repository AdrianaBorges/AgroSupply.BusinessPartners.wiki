# Autenticação JWT

A API utiliza autenticação baseada em **JWT (JSON Web Token)** para proteger o acesso aos recursos de parceiros de negócio e relacionamentos comerciais.

O endpoint `POST /api/authentication/login` realiza a autenticação e retorna um token de acesso no formato Bearer.

Os endpoints protegidos utilizam o atributo `[Authorize]`.

## Credenciais para avaliação

Para facilitar a execução e validação da API no ambiente de desenvolvimento, foram disponibilizadas credenciais exclusivas para avaliação técnica:

**Usuário:** `admin`  
**Senha:** `AgroSupply@2026!`

> Estas credenciais são destinadas exclusivamente à execução e avaliação local deste projeto e não representam uma estratégia de armazenamento de credenciais para ambientes produtivos.