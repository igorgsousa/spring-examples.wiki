Este projeto é um exemplo de uma implementação minima para utilização do Swagger2 para documentação automatizada para aplicações Rest. 
Para implementação foi utilizado as seguintes especificações:
* Java 8
* Spring boot 2.2.6

## Swagger2

Swagger2 é um framework para geração e manutenção de documentação automatizada para aplicações Rest. 


### Como funciona?

Em todo novo processo de _build_ da aplicação o serviço do swagger é invocado. Ele procura os Endpoint's da da aplicação e então gera uma nova documentação atualizada.

### Como Acesso?

A documentação gerada pode ser acessada quando a aplicação estiver executando na seguinte url:
<http://url_da_aplicacao:porta_da_aplicacao/swagger-ui.html/>
ex:_http://localhost:8080/swagger-ui.html_

### Como fica a seguranca?

Caso o projeto implemente alguma estrategia de seguranca, o framework fornece métodos para configuração da autenticação. 
Esses métodos variam conforme a estrategia de seguranca. Para a estrategia JWT de uma olhada em :

* [spring-security-jwt](https://github.com/igorgsousa/spring-examples/wiki/Spring-Security---JWT) - Implementacao minima do Spring Security utilizando o metodo JWT.

### Dependências 
------
* [spring-boot-starter-web](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-web) - Starter do Spring Boot para aplicações web 
* [springfox-swagger2](https://mvnrepository.com/artifact/io.springfox/springfox-swagger2) - Biblioteca usada para gerar a documentacao Swagger
* [springfox-swagger-ui](https://mvnrepository.com/artifact/io.springfox/springfox-swagger-ui/) - Biblioteca usada para gerar a interface de usuário do Swagger


### Classes necessárias
------

* `SwaggerConfig` - Classe responsável por configurar a utilização do Swagger na aplicação.


