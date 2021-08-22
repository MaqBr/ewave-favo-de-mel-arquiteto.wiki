Neste repositório, você encontrará um aplicativo com a arquitetura de microsserviço usando .NET Core e Docker.
O exemplo de domínio de negócios do 'Favo de Mel' é implementado como um aplicativo de vários contêineres. 

Cada contêiner é uma implantação de microsserviço (como o microsserviço de venda, catálogo, e o microsserviço de identidade/autenticação) que é consumido por uma aplicação cliente desenvolvido em ASP.NET MVC Core. 

A imagem abaixo mostra a estrutura da Solution no Visual Studio para esses microsserviços/contêineres e cliente ASP.NET Core MVC.


![](https://github.com/MaqBr/ewave-favo-de-mel-arquiteto/blob/master/docs/SolutionExplorer.png?raw=true)


