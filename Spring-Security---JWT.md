Este projeto eh um exemplo de uma implementação minima para utilização do String Security utilizando o método JWT(Json Web Token). 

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



