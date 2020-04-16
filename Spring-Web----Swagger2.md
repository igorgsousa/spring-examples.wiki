Este projeto é um exemplo de uma implementação minima para utilização do Swagger2 para documentação automatizada para aplicações Rest. 
Para implementação foi utilizado as seguintes especificações:
* Java 8
* Spring boot 2.2.6

## Swagger2

Swagger2 é um framework para geração e manutenção de documentação automatizada para aplicações Rest. 


### Como funciona?

Toda vez que e executado um novo _build_ no projeto o serviço do swagger e invocado. Ele procura os Endpoint's da da aplicação e então gera uma nova documentacao atualizada.

### Como Acesso?

A documentacao gerada pode ser acessada quando a aplicacao estiver executando na url
<http://url_da_aplicacao:porta_da_aplicacao/swagger-ui.html/>