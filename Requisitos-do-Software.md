# Requisitos de Software e Protótipos

## Modelo de processo de software
Modelo escolhido: SCRUM
Foi decidido adotar o SCRUM por conta da sua facilidade de adaptação às mudanças solicitadas pelos clientes e da estratégia de desenvolvimento baseada em sprints, que garante o progresso contínuo do projeto. Além disso, a divisão clara de papéis entre Product Owner, Scrum Master e Equipe de Desenvolvimento permite que todos os integrantes compreendam suas responsabilidades, contribuindo para uma organização mais eficiente do projeto. As reuniões diárias e a atualização constante do Sprint Backlog também favorecem uma melhor supervisão e acompanhamento do andamento do projeto, possibilitando ajustes rápidos e melhorias contínuas ao longo do processo.

## Stakeholders

Clientes interessados em achar uma pessoa para resolver algum problema

Prestadores de serviço que desejam expor seus serviços

Equipe de Suporte

Processadores de pagamento: entidades responsáveis por esse processo


## Técnica de coleta de requisitos

A técnica utilizada para elencar os requisitos foi o questionário, pois este método facilita a coleta de informações claras e objetivas, já que através de perguntas específicas fica mais fácil de entender o que é mais importante para os usuários e stakeholders. Além disso, as pessoas envolvidas são dispersas, ou seja várias opiniões são esploradas, assim tendo uma visão mais ampla dos requisitos.

Modelo de questionário: 
https://docs.google.com/forms/d/e/1FAIpQLSdJxZ_mg2nh6MMJjdreLWd1ghxW-slQLgS0sA2ZNNoJTKBsPw/viewform?usp=header

## Requisitos Funcionais

#### Cadastro:

RF01: O sistema deve permitir que clientes e prestadores se cadastrem

RF02: O sistema deve permitir que os prestadores cadastrem seus serviços

RF03: O software deve validar as informações de cadastro do cliente em relação ao nome, email e senha.

RF03: O software deve validar as informações de cadastro do prestador em relação ao nome, email e senha, CPF, categoria e descrição do serviço.

RF04: O sistema deve validar se o serviço cadastrado está em alguma categoria e não possui erros.

RF05: o sistema deve permitir que o cliente e o prestador loguem

#### Contratação:

RF05: O sistema deve mostrar as categorias de serviços

RF06: O sistema deve ter um campo de pesquisa de serviços

RF07: O software deve apresentar uma lista de prestadores de serviços relevantes com base na pesquisa ou categoria

RF08: O cliente deve poder contratar um serviço

RF09: O sistema deve permitir a visualização de detalhes do serviço e das avaliações do prestador

RF10: O sistema deve permitir que haja um chat de interação entre o cliente e o prestador

#### Pagamento:

RF11: O sistema deve permitir que o prestador informe o valor do serviço para o site

RF12: O sistema deve permitir que o cliente faça o pagamento da taxa, junto com o serviço realizado

RF13: O sistema deve gerar um código para o cliente fornecer para o prestador, somente se ele tiver realizado o serviço

RF14: O sistema deve permitir que o prestador receba este código de confirmação

RF15: O sistema deve liberar o pagamento para o prestador somente se o código estiver correto

RF16: O sistema deve reembolsar o cliente caso o prestador de serviço não apareça

RF17: O sistema deve permitir que o cliente cadastre diferentes cartões

RF18: O sistema deve permitir que o cliente pague por PIX, boleto bancário ou cartão.

#### Avaliação:

RF19: O cliente deve ser capaz de avaliar o prestador

RF20: O sistema deve atualizar a avaliação de um prestador quando receber um novo feedback

RF21: O sistema deve calcular e exibir a média de avaliações de cada prestador

RF22: O sistema deve mandar uma notificação para o prestador de serviço quando receber uma avaliação

RF23: O sistema deve enviar notificações pela plataforma quando houver o status de um serviço ou de uma transação.

## Requisitos não funcionais 

#### Performance:
 
RNF01: O tempo de resposta para o cadastro dos clientes, prestadores e serviços deve ser de até 2 segundos

RNF02: O tempo de resposta de busca de um serviço deve ser menor que 2 segundos

RNF03: O tempo de carregamento das páginas de pesquisa, cadastro, LOGIN (FALTA O DIAGRAMA) e avaliação deve ser de até 1 segundo

RNF04: O sistema deve ser capaz de lidar com 1000 usuários simultâneos realizando buscas ou transações sem comprometer a performance  

#### Segurança:

RNF05: Os usuários serão identificados com login e senha

RNF06: As informações de pagamento, senha e cadastro serão criptografadas

RNF07: O sistema deve ser protegido contra ataques externos

#### Disponibilidade:

RNF08: O sistema deve estar disponível 99.9% do tempo

RNF09: Se houver uma falha no sistema, esta deve ser resolvida em até 1 hora pelos time de desenvolvimento

#### Usabilidade:

RNF10: O sistema deve apresentar uma interface 100% responsiva

RNF11: O sistema deve apresentar feedbacks para pagamentos e cadastros finalizados

RNF12: O sistema deve integrar uma forma de pagamento para realizar transações entre cliente e prestador

#### Operacional:

RNF13: O sistema deve ser capaz de crescer facilmente em termos de capacidade de processamento e armazenamento.

#### Interoperabilidade:

RNF14: O sistema deve ter integração com APIs externas para a parte de pagamentos.

## Regras de negócio 

#### Cadastro:

RF01: O sistema deve permitir que clientes e prestadores se cadastrem

Regra de negócio 01: Apenas usuários cadastrados podem contratar ou oferecer serviços.

RF02: O sistema deve permitir que os prestadores cadastrem seus serviços

Regra de negócio 02: Somente prestadores cadastrados e validados podem oferecer serviços.

RF03: O software deve validar as informações de cadastro do cliente em relação ao nome, email e senha.

Regra de negócio 03: O cadastro do cliente deve conter informações válidas e verificáveis.

RF04: O sistema deve validar se o serviço cadastrado está em alguma categoria e não possui erros.

Regra de negócio 04: O sistema deve validar se o serviço cadastrado pertence a uma categoria válida e se todas as informações estão corretas.

#### Contratação:

RF05: O sistema deve mostrar as categorias de serviços

Regra de negócio 05: Todos os serviços disponíveis devem estar organizados em categorias definidas pela plataforma.

RF06: O sistema deve ter um campo de pesquisa de serviços

Regra de negócio 06: O cliente pode buscar prestadores por categoria.

RF07: O software deve apresentar uma lista de prestadores de serviços relevantes com base na pesquisa ou categoria

Regra de negócio 07: A plataforma deve exibir os prestadores mais relevantes para a pesquisa do cliente, considerando avaliações e disponibilidade.

RF08: O cliente deve poder contratar um serviço

Regra de negócio 08: Apenas usuários cadastrados podem contratar serviços.

RF09: O sistema deve permitir a visualização de detalhes do serviço e das avaliações do prestador.

Regra de negócio 09: O cliente tem o direito de acessar informações detalhadas sobre o serviço e as avaliações do prestador antes da contratação.

RF10: O sistema deve permitir que haja um chat de interação entre o cliente e o prestador

Regra de negócio 10: A comunicação entre cliente e prestador deve ser feita exclusivamente pelo chat interno da plataforma.

#### Pagamento:

RF11: O sistema deve permitir que o prestador informe o valor do serviço para o site

Regra de negócio 11: O prestador tem autonomia para definir o valor do serviço dentro dos limites estabelecidos pela plataforma.

RF12: O sistema deve permitir que o cliente faça o pagamento da taxa, junto com o serviço realizado

Regra de negócio 12: O cliente deve efetuar o pagamento da taxa da plataforma e do serviço, no momento da contratação.

RF13: O sistema deve gerar um código para o cliente fornecer para o prestador, somente se ele tiver realizado o serviço

Regra de negócio 13: O pagamento ao prestador só será liberado após a confirmação do cliente por meio de um código único.

RF14: O sistema deve permitir que o prestador receba este código de confirmação

Regra de negócio 14: O prestador deve inserir o código de confirmação no sistema para validar a conclusão do serviço.

RF15: O sistema deve liberar o pagamento para o prestador somente se o código estiver correto

Regra de negócio 15: O pagamento ao prestador será efetuado somente após a validação do código correto.

RF16: O sistema deve reembolsar o cliente caso o prestador de serviço não apareça

Regra de negócio 16: O cliente tem direito ao reembolso integral caso o prestador não compareça ao serviço.

RF17: O sistema deve permitir que o cliente cadastre diferentes cartões.

Regra de negócio 17: O cliente pode armazenar múltiplos métodos de pagamento para facilitar futuras transações (PIX, boleto bancário ou cartão).

RF18: O sistema deve permitir que o cliente pague por PIX, boleto bancário ou cartão.

Regra de negócio 18: Os pagamentos devem ser processados por meios autorizados e seguros.

#### Avaliação:

RF19: O cliente deve ser capaz de avaliar o prestador

Regra de negócio 19: Somente clientes que concluíram um serviço podem avaliar o prestador.

RF20: O sistema deve atualizar a avaliação de um prestador quando receber um novo feedback

Regra de negócio 20: As avaliações dos prestadores devem ser atualizadas em tempo real conforme novos feedbacks são recebidos.

RF21: O sistema deve calcular e exibir a média de avaliações de cada prestador

Regra de negócio 21: A média de avaliações dos prestadores deve ser calculada com base nas avaliações verificadas dos clientes.

RF22: O sistema deve mandar uma notificação para o prestador de serviço quando receber uma avaliação

Regra de negócio 22: O prestador deve ser notificado sempre que receber uma nova avaliação.

RF23: O sistema deve enviar notificações pela plataforma quando houver o status de um serviço ou de uma transação  

Regra de negócio 23: O usuário deve receber notificações sobre mudanças no status do serviço contratado ou transações realizadas.

## Interfaces gráficas

### link para acessar as interfaces: https://www.figma.com/design/aWxF3FqVtjkNqtK5XZZgw6/Proj.-Sof.?node-id=0-1&t=5V9HIF5e95mYqe7Y-1

## Histórias de usuário

#### Cadastro:

RF01: O sistema deve permitir que clientes e prestadores se cadastrem

História de usuário 01: Como cliente/prestador, eu quero poder me cadastrar na plataforma, porque quero ter acesso aos recursos de contratação/prestação.

RF02: O sistema deve permitir que os prestadores cadastrem seus serviços

História de usuário 02: Como prestador de serviços, eu quero poder cadastrar os serviços que ofereço porque quero que os usuários possam contratar e visualizar meus serviços.

RF03: O software deve validar as informações de cadastro do cliente em relação ao nome, email e senha.

História de usuário 03: Como cliente ou prestador, eu quero que o sistema valide minhas informações (nome, e-mail e senha) ao me cadastrar porque quero garantir que estou fornecendo dados corretos e seguros.

RF04: O sistema deve validar se o serviço cadastrado está em alguma categoria e não possui erros.

História de usuário 04: Como prestador, eu quero que meu serviços sejam cadastrados em categorias válidas e sem erros porque preciso que meus serviços estejam visíveis e categorizados corretamente.


#### Contratação:

RF05: O sistema deve mostrar as categorias de serviços

História de usuário 05: Como cliente, eu quero poder visualizar as categorias de serviço, porque eu quero facilitar minha busca por serviços específicos.

RF06: O sistema deve ter um campo de pesquisa de serviços

História de usuário 06: Como cliente, eu quero um campo de pesquisa de serviços, porque quero economizar tempo de busca e facilitar a navegação na plataforma.

RF07: O software deve apresentar uma lista de prestadores de serviços relevantes com base na pesquisa ou categoria

História de usuário 07: Como cliente, eu quero que o sistema me mostre uma lista de prestadores de serviços relevantes com base na minha pesquisa ou na categoria que selecionei, porque desejo encontrar rapidamente o que procuro.

RF08: O cliente deve poder contratar um serviço

História de usuário 08: Como cliente, eu quero contratar um serviço, porque quero resolver meu problema de forma mais fácil e segura.

RF09: O sistema deve permitir a visualização de detalhes do serviço e das avaliações do prestador

História de usuário 09: Como cliente, eu quero poder visualizar os detalhes do serviço e das avaliações dos prestadores, porque quero contratar alguém confiável que resolva meu problema.

RF10: O sistema deve permitir que haja um chat de interação entre o cliente e o prestador

História de usuário 10: Como cliente ou prestador, eu quero poder interagir com a outra parte, porque quero alinhar as expectativas do que precisa ser feito e do valor. 

#### Pagamento:

RF11: O sistema deve permitir que o prestador informe o valor do serviço para o site

História de usuário 11: Como prestador, eu quero poder informar o valor do meu serviço, porque quero facilitar o processo de pagamento do serviço para o cliente.
 
RF12: O sistema deve permitir que o cliente faça o pagamento da taxa, junto com o serviço realizado

História de usuário 12: Como cliente, eu quero poder pagar a taxa do serviço junto com o valor do serviço realizado, porque irá facilitar o processo de pagamento e não será necessário fazer transações separadas.

RF13: O sistema deve gerar um código para o cliente fornecer para o prestador, somente se ele tiver realizado o serviço

História de usuário 13: Como cliente, eu quero que o sistema gere um código para fornecer ao prestador, porque em termos de pagamento torna o negócio mais seguro para ambas as partes.

RF14: O sistema deve permitir que o prestador insira um código de confirmação fornecido pelo cliente após o serviço

História de usuário 14: Como prestador, eu quero cadastrar o código de confirmação fornecido pelo cliente, porque tenho o direito de resgatar o dinheiro da transação feita.

RF15: O sistema deve liberar o pagamento para o prestador somente se o código estiver correto

História de usuário 15: Como prestador, eu quero que o cliente me forneça o código corretamente, porque preciso resgatar o pagamento do serviço realizado.

RF16: O sistema deve reembolsar o cliente caso o prestador de serviço não apareça

História de usuário 16: Como cliente, eu quero ser reembolsado caso o prestador de serviço não apareça, porque tenho o direito de estorno do dinheiro. 

RF17: O sistema deve permitir que o cliente cadastre diferentes cartões

História de usuário 17: Como cliente, eu quero cadastrar diferentes cartões, porque quero facilitar o processo de pagamento e ter meus cartões disponíveis com fácil acesso.

RF18: O sistema deve permitir que o cliente pague por PIX, boleto bancário ou cartão.

História de usuário 18: Como cliente, eu quero poder ter diferentes opções de pagamento, porque posso escolher aquela que será mais conveniente para mim.

#### Avaliação:

RF19: O cliente deve ser capaz de avaliar o prestador

História de usuário 19: Como cliente, eu quero poder avaliar os prestadores de serviço que contratei, porque quero compartilhar minha experiência com outros usuários e fornecer feedbacks ao prestador.

RF20: O sistema deve atualizar a avaliação de um prestador quando receber um novo feedback

História de usuário 20: Como prestador, quero que o sistema atualize as avaliações quando receber um novo feedback, porque gostaria que os usuários saibam de como é meu trabalho atualmente.

RF21: O sistema deve calcular e exibir a média de avaliações de cada prestador

História de usuário 21: Como cliente, eu quero poder ver a média das avaliações de cada prestador de serviços porque gostaria de tomar decisões mais informadas sobre a contratação.

RF22: O sistema deve mandar uma notificação para o prestador de serviço quando receber uma avaliação

História de usuário 22: Como prestador de serviços, eu quero ser notificado sempre que receber uma nova avaliação de um cliente porque desejo acompanhar o feedback e melhorar meu serviço.

RF23: O sistema deve enviar notificações pela plataforma quando houver o status de um serviço ou de uma transação

História de usuário 23: Como cliente ou prestador, quero receber notificações sobre o status do serviço ou transação, porque desejo acompanhar o andamento e estar sempre informado sobre o processo.


