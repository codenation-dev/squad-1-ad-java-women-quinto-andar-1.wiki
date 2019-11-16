# Central de Erros

  Em projetos modernos é cada vez mais comum o uso de arquiteturas baseadas em serviços ou microsserviços. Nestes ambientes complexos, erros podem surgir em diferentes camadas da aplicação (backend, frontend, mobile, desktop) e mesmo em serviços distintos. Desta forma, é muito importante que os desenvolvedores possam centralizar todos os registros de erros em um local, de onde podem monitorar e tomar decisões mais acertadas. Neste projeto vamos implementar um sistema para centralizar registros de erros de aplicações.

## A arquitetura do projeto é formada por:

APIs
  Endpoints foram criados usando Java Spring para:
* Listar usuários (GET /v1/users)
* Salvar novo usuário (POST /v1/users), criptografando a senha
* Listar por id (GET /v1/users/{id})
* Atualizar usuário (PUT /v1/users/{id})
* Deletar usuário (DELETE /v1/users/{id})
* Alterar senha do usuário (PUT /v1/users/changePassword/{id})
* Listar usuário por email (GET /v1/users/getData)
* Recuperar senha (PUT /v1/users/recoverPassword)
* Listar logs (GET /v1/logs)
* Salvar novo log (POST /v1/logs)
* Listar log por id (GET /v1/logs/{id})
* Deletar log (DELETE /v1/logs/{id})
* Autenticar sessão (POST /oauth/token)

Estes endpoints foram conectados ao frontend da Aplicação e podem ser vistos/testados usando o [Swagger](https://github.com/codenation-dev/squad-1-ad-java-women-quinto-andar-1/wiki/Swagger).

