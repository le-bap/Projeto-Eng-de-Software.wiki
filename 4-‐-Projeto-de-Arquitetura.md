# Objetivo

Este documento tem como propósito apresentar de forma estruturada a arquitetura de software do nosso projeto. Nele, são descritas as decisões que tomamos para organizar e dividir o sistema em estruturas bem definidas, com o intuito de facilitar o desenvolvimento da aplicação. Além disso, aqui mostramos os componentes principais do sistema, como eles se relacionam entre si, os padrões arquiteturais adotados e os requisitos não funcionais que garantem um bom desempenho, segurança e qualidade do sistema como um todo.

# Padrões Arquiteturais
Para organizar nosso sistema de forma clara e funcional, escolhemos usar dois modelos: o padrão MVC (Model-View-Controller) e a arquitetura em três camadas.

Optamos pelo MVC porque ele nos ajuda a separar bem as responsabilidades dentro do sistema. Com ele, conseguimos dividir o que o usuário vê (a interface), o que o sistema faz (as regras de negócio) e como os dados são armazenados e acessados. Isso facilita muito tanto na hora de desenvolver quanto quando for preciso corrigir ou melhorar algo no futuro.

Além disso, adotamos a arquitetura em três camadas — apresentação, aplicação e dados — porque ela oferece uma estrutura mais sólida e organizada para o sistema. Cada camada tem um papel bem definido: a camada de apresentação cuida da interação com o usuário, a de aplicação lida com a lógica e os processos do sistema, e a de dados é responsável por armazenar e recuperar as informações.

Um dos maiores benefícios dessa separação é que cada camada pode ser desenvolvida de forma independente, com equipes diferentes trabalhando em paralelo, cada uma focada na sua especialidade. Isso agiliza o desenvolvimento, melhora a comunicação entre as partes do sistema e torna o projeto mais escalável e fácil de manter ao longo do tempo.
# Projeto de Arquitetura 


# Requisitos Não Funcionais