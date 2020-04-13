Este projeto é um exemplo de uma implementação minima para utilização do String Security utilizando o método JWT(Json Web Token). 

## Json Web Token

### Workflow
!["Processo JWT"](https://miro.medium.com/max/1400/1*WrMX8PcUWaRwF00deECtzQ.png)

### Dependencias 
------
* [spring-boot-starter-security](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-security) - Starter do Spring Boot para seguranca 
* [io.jsonwebtoken](https://mvnrepository.com/artifact/io.jsonwebtoken/jjwt) - Biblioteca usada para gerar o JWT

### Application.properties
------
`jwt.secret` - Propriedade que define o segredo usado pelo algoritmo de hash para criptografia do token

### Classes necessarias
------

* `JwtTokenUtil` - Classe responsável por gerenciar (criar, armazenar e validar) os tokens.

* `UserService` - Classe responsável por procurar o objeto `User`com o email passado como argumento. Deve implementar a interface `UserDetailsService` e o retorno do metodo `loadUserByUsername` deve retornar um objeto da classe `org.springframework.security.core.userdetails.User` do framework Spring Security.

* `JwtRequestFilter` - Classe responsável por filtrar cada requisição e realizar a autenticação. A autenticação é realizada procurando nos headers da requisição a chave **Authorization**. Caso encontre o token, realiza validação do token e se tudo estiver valido insere a autenticação do usuário no contexto de segurança.

* `JwtAuthenticationEntryPoint` - Classe responsável montar a resposta da requisição quando a autenticação falha (token invalido, sem presença de token).


* `SwaggerConfig` - Classe responsável por configurar o framework Swagger para utilizar autenticação JWT.

* `SecurityConfig` - Classe responsável por configurar o framework Spring Security.
