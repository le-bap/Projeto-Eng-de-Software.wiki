# SOS Conecta

# Introdução

### Este projeto tem como objetivo modelar e desenvolver um site de prestação de serviços, conectando clientes a profissionais. A plataforma permitirá que os usuários se cadastrem como clientes, para contratar serviços, ou como prestadores, para oferecer seus trabalhos.

### Escolhemos este tema porque acreditamos que, atualmente, uma plataforma que conecte clientes a profissionais torna o processo mais prático e acessível. Além disso, buscamos adotar processos ágeis para estruturar o site, facilitando a busca por soluções para os problemas dos clientes.

### Para organizar o funcionamento do sistema, modelamos processos principais utilizando diagramas BPMN:

# Processo de Cadastro de Prestadores e Clientes
### Este processo acontece quando um usuário deseja utilizar os serviços do site, tanto como um cliente quanto um prestador. Para isso, este deve inserir suas informações e enviá-las para o sistema, que julgará se o registro é válido. Caso seja, irá submete-lo no banco de dados. Alèm disso, caso o registro não for aprovado, o sistema retorna para a página de cadastro e o usuário terá que se cadastrar novamente.

![diagrama-cadastro](https://github.com/user-attachments/assets/88df747e-64e5-4143-8416-ce3d8e227551)



***

# Processo de Contratar um Serviço
### Este processo descreve como ocorre a contratação de um serviço. Primeiramente, o cliente seleciona o prestador que considera mais adequado para resolver seu problema e solicita sua contratação. O sistema então recebe a solicitação e abre um chat para que o prestador e o cliente combinem o valor e a data do serviço. Após combinarem a data e o valor, uma tela é exibida ao prestador para que ele coloque as informações, e o cliente proceda com o pagamento.
![diagrama-contratar](https://github.com/user-attachments/assets/e463b279-36bb-4cd8-83fb-36f34184c416)
***

# Processo de Pagamento
### Este processo modela como funciona o pagamento a partir da contratação. O site cobra uma taxa do cliente assim que a contratação é feita, juntamente com o valor do serviço. Assim, o cliente escolhe e insere as informações de pagamento, que depois é enviado para o sistema. Após o cliente inserir as informações de pagamento, o sistema recebe a solicitação e processa os dados enviados. Em seguida, as informações são carregadas e enviadas para um processador de pagamento, que verifica a aprovação da transação. Se a transação for aprovada, o cliente recebe uma confirmação e o prestador do serviço é notificado sobre o pagamento realizado. Assim, o prestador recebe o pagamento somente após o cliente confirmar que o serviço for feito e o processo é finalizado. Caso for negada, o cliente pode escolher outra forma de pagamento ou corrigir algum possível erro de dados.

![pagamento](https://github.com/user-attachments/assets/7aed15e7-b472-4246-8fc1-616db141a529)

***

# Processo de Reembolso
### Quando o cliente deseja solicitar um reembolso, ele acessa seu perfil e clica na opção correspondente. Em seguida, preenche um formulário com as informações do serviço contratado e envia a solicitação.

### O sistema processa o pedido e exibe uma tela de confirmação, informando que a solicitação foi enviada e permitindo que o cliente acompanhe o andamento.

### Enquanto isso, o prestador de serviço deve inserir o código fornecido pelo cliente para confirmar que o serviço foi realizado. O sistema avalia essa informação e determina se o reembolso será aprovado ou recusado.

### Se o código do prestador for enviado corretamente, o reembolso é recusado e o cliente é informado. Caso contrário, o sistema aprova o reembolso e exibe a tela correspondente.

![image](https://github.com/user-attachments/assets/f0ffabc8-4e41-4fa2-a7ba-64bb0f54a268)


***

# Processo de Avaliação

### Depois que o serviço é realizado, o sistema libera a opção de avaliação para o cliente. Um formulário de feedback é exibido, permitindo que ele compartilhe sua experiência, avalie o atendimento e sugira melhorias.
### Ao enviar a avaliação, o sistema registra as informações e atualiza o histórico de feedbacks do prestador de serviço. Dessa forma, as avaliações ajudam outros usuários a escolherem os profissionais mais bem avaliados do site.

### O prestador recebe uma notificação informando que foi avaliado. Isso possibilita que ele acompanhe seu desempenho e utilize os comentários recebidos para aprimorar seus serviços.
![diagrama-avaliacao](https://github.com/user-attachments/assets/0dc7e2c2-8e44-4d90-96c4-6f26f3ecd8c4)


# Conclusão

### O desenvolvimento deste projeto permitiu a modelagem de um site de prestação de serviços eficiente, conectando clientes a profissionais de maneira prática e organizada. Através da estruturação dos processos utilizando BPMN, conseguimos detalhar o fluxo de interações entre os usuários e o sistema, os atores do processo e as tarefas. 

### A implementação de processos ágeis foi essencial para tornar a plataforma intuitiva e funcional, facilitando a contratação de serviços e proporcionando uma melhor experiência para os usuários. Além disso, a modelagem contribuiu para a confiabilidade do sistema, permitindo que tanto clientes quanto prestadores se beneficiem de um ambiente bem planejado.

### Por fim, este projeto reforça a importância da modelagem de processos de negócio na criação de soluções digitais eficientes, demonstrando como um planejamento bem definido impacta diretamente a qualidade e o sucesso do projeto.