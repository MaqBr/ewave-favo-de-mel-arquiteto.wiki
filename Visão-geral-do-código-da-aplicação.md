Neste repositório, você encontrará um aplicativo com a arquitetura de microsserviço usando .NET Core e Docker.
O exemplo de domínio de negócios do 'Favo de Mel' é implementado como um aplicativo de vários contêineres. 

Cada contêiner é uma implantação de microsserviço (como o microsserviço de venda, catálogo, e o microsserviço de identidade/autenticação) que é consumido por uma aplicação cliente desenvolvido em ASP.NET MVC Core. 

A imagem abaixo mostra a estrutura da Solution no Visual Studio para esses microsserviços/contêineres e cliente ASP.NET Core MVC.


![](https://github.com/MaqBr/ewave-favo-de-mel-arquiteto/blob/master/docs/SolutionExplorer.png?raw=true)


Descrição das camadas da aplicação:

1) A camada src/BuildingBlocks/EventBus, contém a abstração e implementação do padrão EventBus para o message broker RabbitMQ.

2) A camada src/Microservices/Catalogo, contém o microserviço de catálogo de produtos. Arquitetura em Domain Driven Design (DDD) e MSSQL Server para persistência de dados.

3) Aguarde publicação.

4) Aguarde publicação.

5) Aguarde publicação.

6) Aguarde publicação.

7) Aguarde publicação.

8) A camada src/Presentation/WebApps, contém a camada de apresentação com ASP.NET MVC Web Application.


