Este projeto é um exemplo de uma implementação minima para utilização do Spring Security utilizando o método JWT(Json Web Token). 
Para implementação foi utilizado as seguintes especificações:
* Java 8
* Spring boot 2.2.6

## Json Web Token

### Funcionamento do JWT
!["Processo JWT"](https://miro.medium.com/max/1400/1*WrMX8PcUWaRwF00deECtzQ.png)

1. **Cliente** manda uma requisição enviando as credenciais para autenticação (Usuário e senha) 
2. **Aplicação** verifica as credenciais e se for validas, gera um novo token e o envia para o cliente na resposta da requisição
3. **Cliente** armazena o token (local storage , cookies) 
4. **Cliente** envia o token a cada requisição para a aplicação
5. **Aplicação** valida o token e se for valido continua para processar o recurso solicitado. Se for invalido retorna a resposta com o código http _401_


### Dependências 
------
* [spring-boot-starter-security](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-security) - Starter do Spring Boot para seguranca 
* [io.jsonwebtoken](https://mvnrepository.com/artifact/io.jsonwebtoken/jjwt) - Biblioteca usada para gerar o JWT

### Application.properties
------
`jwt.secret` - Propriedade que define o segredo usado pelo algoritmo de hash para criptografia do token

### Classes necessárias
------

* `JwtTokenUtil` - Classe responsável por gerenciar (criar, armazenar e validar) os tokens.

* `UserService` - Classe responsável por procurar o objeto `User`com o email passado como argumento. Deve implementar a interface `UserDetailsService` e o retorno do método `loadUserByUsername` deve retornar um objeto da classe `org.springframework.security.core.userdetails.User` do framework Spring Security.

* `JwtRequestFilter` - Classe responsável por filtrar cada requisição e realizar a autenticação. A autenticação é realizada procurando nos headers da requisição a chave **Authorization**. Caso encontre o token, realiza validação do token e se tudo estiver valido insere a autenticação do usuário no contexto de segurança.

* `JwtAuthenticationEntryPoint` - Classe responsável montar a resposta da requisição quando a autenticação falha (token invalido, sem presença de token).


* `SwaggerConfig` - Classe responsável por configurar o framework Swagger para utilizar autenticação JWT.

* `SecurityConfig` - Classe responsável por configurar o framework Spring Security.

### Referencias
------
[Conceitos JWT](https://medium.com/@ajitdhulam/jwt-json-web-token-in-django-rest-api-3056df2a4dfa)
[Implementando JWT + Spring Security](https://medium.com/rapaduratech/criando-um-token-jwt-para-autenticação-em-spring-boot-371ccb54a093)
[Configurando JWT + Swagger](https://medium.com/@hughjd/auto-inject-oauth-tokens-with-swagger2-and-spring-boot-7d9e71d2248a)
