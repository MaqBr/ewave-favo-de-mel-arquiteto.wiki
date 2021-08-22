# Perfil Garçom:

### Credenciais do perfil:
    - Gerenciar comandas: visualizar, abrir, fechar, cancelar e enviar para cozinha 
    - Gerencia itens da comandas (produtos): adicionar, atualizar, excluir

### Informações adicionais
 - É obrigatório escolher a mesa informado o código alfanumérico de identificação para criar uma comanda (início do processo)
 - Somente o perfil de garçom tem a função de fechar a comanda (término do processo)
 - Caso o cozinheiro cancele a comanda, o mesmo deverá fecha-la para liberar a mesa

## Autenticação:

 - Perfil Garçom
   - Usuário: garcom@teste.com
   - Senha: Teste@123

![](https://github.com/MaqBr/ewave-favo-de-mel-arquiteto/blob/master/docs/perfil-garcom-login.png?raw=true)

## Mesas disponíveis para abertura de comanda:

![](https://github.com/MaqBr/ewave-favo-de-mel-arquiteto/blob/master/docs/perfil-garcom-dashboard-mesas.PNG?raw=true)

## Abertura de comanda:

![](https://github.com/MaqBr/ewave-favo-de-mel-arquiteto/blob/master/docs/perfil-garcom-abertura-comanda.PNG?raw=true)

#### Após a abertura das comadas, as mesas mudam para o estado de 'OCUPADO' e não é possível abrir novas comandas até que as mesmas sejam fechadas ou canceladas:

![](https://github.com/MaqBr/ewave-favo-de-mel-arquiteto/blob/master/docs/perfil-garcom-dashboard-mesas-ocupadas.PNG?raw=true)

## Vitrine de produtos para adicionar itens na comanda:

![](https://github.com/MaqBr/ewave-favo-de-mel-arquiteto/blob/master/docs/perfil-garcom-adicionar-itens-comanda.PNG?raw=true)
![](https://github.com/MaqBr/ewave-favo-de-mel-arquiteto/blob/master/docs/perfil-garcom-adicionar-itens-comanda-detalhe-produto.PNG?raw=true)

## Painel de visualização (dashboard):
### Situação: INICIADO
#### Comandas enviadas para cozinha

![](https://github.com/MaqBr/ewave-favo-de-mel-arquiteto/blob/master/docs/perfil-garcom-dashboard-comandas-iniciadas.PNG?raw=true)

## Detalhes da comanda:
### Ações disponíveis na comanda
    - Adicionar itens (redireciona para a vitrine)
    - Enviar para a cozinha 
    - Fechar comanda 
    - Cancelar comanda

### Ações disponíveis nos itens da comanda
    - Atualizar quantidade 
    - Excluir item 

![](https://github.com/MaqBr/ewave-favo-de-mel-arquiteto/blob/master/docs/perfil-garcom-detalhes-comanda-opcoes-menu.PNG?raw=true)

# Perfil Cozinha:
### Credenciais do perfil:
    - Visualizar comandas iniciadas (enviadas para cozinha): visualizar, cancelar e enviar para o atendimento (garçom) 
    - Gerencia itens da comandas (produtos): atualizar a situação dos itens da comanda (EM PREPARO, PRONTO OU CANCELADO)

## Autenticação:
 - Perfil Cozinha
   - Usuário: cozinha@teste.com
   - Senha: Teste@123  

![](https://github.com/MaqBr/ewave-favo-de-mel-arquiteto/blob/master/docs/perfil-cozinha-login.png?raw=true)

## Painel de visualização (dashboard):
### Situação: INICIADO
#### Comandas enviadas para cozinha pelo garçom

![](https://github.com/MaqBr/ewave-favo-de-mel-arquiteto/blob/master/docs/perfil-cozinha-dashboard-comandas-iniciadas.PNG?raw=true)

## Detalhes da comanda:
### Ações disponíveis na comanda
    - Enviar para o garçom (altera a situação da comada para ENTREGUE)
    - Cancelar comanda

### Ações disponíveis nos itens da comanda
    - Atualizar a situação dos itens (EM PREPARO, PRONTO OU CANCELADO) 

![](https://github.com/MaqBr/ewave-favo-de-mel-arquiteto/blob/master/docs/perfil-cozinha-atualizar-situacao-produto.png?raw=true)

