# Objetivo

Este documento tem como propósito apresentar de forma estruturada a arquitetura de software do nosso projeto. Nele, são descritas as decisões que tomamos para organizar e dividir o sistema em estruturas bem definidas, com o intuito de facilitar o desenvolvimento da aplicação. Além disso, aqui mostramos os componentes principais do sistema, como eles se relacionam entre si, os padrões arquiteturais adotados e os requisitos não funcionais que garantem um bom desempenho, segurança e qualidade do sistema como um todo.

# Padrões Arquiteturais
Para organizar nosso sistema de forma clara e funcional, escolhemos usar dois modelos: o padrão MVC (Model-View-Controller) e a arquitetura em três camadas.

Optamos pelo MVC porque ele nos ajuda a separar bem as responsabilidades dentro do sistema. Com ele, conseguimos dividir o que o usuário vê (a interface), o que o sistema faz (as regras de negócio) e como os dados são armazenados e acessados. Isso facilita muito tanto na hora de desenvolver quanto quando for preciso corrigir ou melhorar algo no futuro.

Além disso, adotamos a arquitetura em três camadas — apresentação, aplicação e dados — porque ela oferece uma estrutura mais sólida e organizada para o sistema. Cada camada tem um papel bem definido: a camada de apresentação cuida da interação com o usuário, a de aplicação lida com a lógica e os processos do sistema, e a de dados é responsável por armazenar e recuperar as informações.

Um dos maiores benefícios dessa separação é que cada camada pode ser desenvolvida de forma independente, com equipes diferentes trabalhando em paralelo, cada uma focada na sua especialidade. Isso agiliza o desenvolvimento, melhora a comunicação entre as partes do sistema e torna o projeto mais escalável e fácil de manter ao longo do tempo.

# Projeto de Arquitetura 

## Arquitetura 3 camadas

![3camadas](https://github.com/user-attachments/assets/630135c5-442b-43a8-9933-921cc386a6c9)


## MVC - ModelViewController

![MVC](https://github.com/user-attachments/assets/e16b9b96-b882-4f21-9efd-24989cce78b7)

# Requisitos Não Funcionais

## Performance (RNF01 a RNF04)
--> A separação clara entre a lógica de aplicação e a camada de dados permite respostas mais rápidas.

--> O uso de controladores e serviços especializados reduz erros e melhora o tempo de resposta.

--> A escalabilidade da arquitetura permite lidar com alta carga de usuários simultâneos.

## Segurança (RNF05 a RNF07)

--> A autenticação está centralizada no LoginController, que valida credenciais e fornece o acesso ao usuario.

--> Informações críticas como senhas e dados de pagamento são armazenadas criptografadas e manipuladas apenas na camada de dados, reduzindo o risco de vazamento.

--> O isolamento entre as camadas dificulta ataques diretos à base de dados e facilita a implementação de validações.

## Disponibilidade (RNF08, RNF09)

--> A arquitetura modular facilita manutenções rápidas sem afetar outras partes do sistema.

--> Em caso de falhas, componentes isolados podem ser reiniciados sem derrubar toda a aplicação.

## Usabilidade (RNF10 a RNF12)

--> A camada de apresentação foi pensada para ser responsiva e adaptável a diferentes dispositivos.

--> A separação da lógica de interface da lógica de negócios permite mensagens de feedback rápidas e confiáveis.

## Operacional e Interoperabilidade (RNF13, RNF14)

--> A arquitetura em três camadas permite que o sistema seja escalado tanto vertical quanto horizontalmente, aumentando a capacidade de processamento e armazenamento conforme a base de usuários cresce.

--> A integração com APIs externas (como sistemas de pagamento) é realizada por serviços específicos da camada de aplicação, facilitando manutenção e testes.

