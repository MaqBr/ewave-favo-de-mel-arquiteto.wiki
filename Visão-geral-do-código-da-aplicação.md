Neste repositório, você encontrará um aplicativo com a arquitetura de microsserviço usando .NET Core e Docker.
O exemplo de domínio de negócios do 'Favo de Mel' é implementado como um aplicativo de vários contêineres. 

Cada contêiner é uma implantação de microsserviço (como o microsserviço de venda, catálogo, e o microsserviço de identidade/autenticação) que é consumido por uma aplicação cliente desenvolvido em ASP.NET MVC Core. 

A imagem abaixo mostra a estrutura da Solution no Visual Studio para esses microsserviços/contêineres e cliente ASP.NET Core MVC.


![](https://github.com/MaqBr/ewave-favo-de-mel-arquiteto/blob/11f78eab04f5db983d0e827eb424ba9910aa66de/docs/SolutionExplorer.png?raw=true)


Descrição das camadas da aplicação:

1) A camada BuildingBlocks -> src/BuildingBlocks/EventBus, contém a abstração e implementação do padrão EventBus para o message broker RabbitMQ.  Foi implementado conexões resilientes com o componente Polly para retentativas de conexão com o RabbitMQ.

  1.1) A camada BuildingBlocks -> src/BuildingBlocks/EventSourcing, contém a abstração e implementação do padrão EventSourcing para o banco de dados NoSQL EventStore.

  1.2) A camada BuildingBlocks -> src/BuildingBlocks/WebHostCustomization, contém a implementação de customização de migração de dados do EntityFramework Core para os microserviços de catálogo, vendas e identidade.  Foi implementado nessa camada conexões SQL resilientes com o Entity Framework Core para retentativas de carga de dados nos contâiners.

2) A camada src/Microservices/Catalogo, contém o microserviço de catálogo de produtos. Arquitetura em Domain Driven Design (DDD), CQRS com MediatR e MSSQL Server para persistência de dados.  Foram implementados testes de unidade e funcionais com banco de dados em memória com o migration do EntityFramework Core.

3) A camada src/Microservices/Core, contém os modelos, eventos e serviços de domínio.  Esta camada serve como núcleo (core) para os eventos de integração com os microserviços e demais recursos. Esta camada também possui a implementação de leitura e escrita de eventos do padrão EventSourcing.

4) A camada src/Microservices/Identity, contém o microserviço de identidade (autenticação e autorização) de usuários. É uma implementação do ASP.NET Identity Core com o padrão JWT e autorização via Claims. 

5) A camada src/Microservices/Infrastructure, contém os registros do padrão DI (injeção de dependência) / IoC (Inversão de Controle) nativo do .NET Core para servir os microserviços.

6) A camada src/Microservices/Venda, contém o microserviço de vendas(pedidos/comandas). Arquitetura em Domain Driven Design (DDD), CQRS com MediatR e MSSQL Server para persistência de dados.  Foram implementados testes de unidade e funcionais com banco de dados em memória com o migration do EntityFramework Core.

7) A camada src/Microservices/WebStatus, contém o microserviço de monitoramento da saúde (Health Checks) dos microserviços, banco de dados (vendas, catálogo e identidade), Bus RabbitMQ e aplicação MVC. Foi implementado ASP.NET Health Checks com o projeto open source Xabaril/AspNetCore.DiagnosticsHealthChecks.

8) A camada src/Presentation/WebApps, contém a camada de apresentação com ASP.NET MVC Web Application.


