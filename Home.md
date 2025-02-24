### Este projeto tem como objetivo modelar e desenvolver um site de prestação de serviços. Para isso, o usuário deve se cadastrar ou como cliente ou como prestador. Além disso, há quatro processos modelados abaixo a partir dos diagramas BPMN:

# Processo de Cadastro de Prestadores e Clientes
### Este processo acontece quando um usuário deseja utilizar os serviços do site, tanto como um cliente quanto um prestador. Para isso, este deve inserir suas informações e enviá-las para o sistema, que julgará se o registro é válido. Caso seja, irá submete-lo no banco de dados. Alèm disso, caso o registro não for aprovado, o sistema retorna para a página de cadastro e o usuário terá que se cadastrar novamente.

![diagrama-cadastro](https://github.com/user-attachments/assets/6149b82f-9dc2-49f3-9dcb-40bf13e87568)

***

# Processo de Contratar um Serviço
### Este processo descreve como ocorre a contratação de um serviço. Primeiramente, o cliente seleciona o prestador que considera mais adequado para resolver seu problema e solicita sua contratação. O sistema então recebe a solicitação e a envia ao prestador para verificar sua disponibilidade. Caso o prestador aceite, o agendamento é confirmado. Se o prestador não estiver disponível, o cliente será orientado a selecionar um novo prestador.
![diagrama-contratar](https://github.com/user-attachments/assets/6ba848db-84b5-4901-bcbd-19cd104f5f0d)

***

# Processo de Pagamento
### Este processo modela como funciona o pagamento a partir da contratação. O site cobra uma taxa do cliente assim que a contratação é feita, juntamente com uma parte do valor do serviço. A outra deve ser paga após o serviço ser feito. Assim, o cliente escolhe e insere as informações de pagamento, que depois é enviado para o sistema. Após o cliente inserir as informações de pagamento, o sistema recebe a solicitação e processa os dados enviados. Em seguida, as informações são carregadas e enviadas para um processador de pagamento, que verifica a aprovação da transação. Se a transação for aprovada, o cliente recebe uma confirmação e o prestador do serviço é notificado sobre o pagamento realizado. Assim, o prestador recebe o pagamento e o processo é finalizado. Caso for negada, o cliente pode escolher outra forma de pagamento ou corrigir algum possível erro de dados.
![diagrama-pagamento](https://github.com/user-attachments/assets/1b8fb837-c1da-4699-a6b1-80cadc5c0bb7)

***

# Processo de Avaliação

### Depois que o serviço é realizado, o sistema libera a opção de avaliação para o cliente. Um formulário de feedback é exibido, permitindo que ele compartilhe sua experiência, avalie o atendimento e sugira melhorias.
### Ao enviar a avaliação, o sistema registra as informações e atualiza o histórico de feedbacks do prestador de serviço. Dessa forma, as avaliações ajudam outros usuários a escolherem os profissionais mais bem avaliados do site.

### O prestador recebe uma notificação informando que foi avaliado. Isso possibilita que ele acompanhe seu desempenho e utilize os comentários recebidos para aprimorar seus serviços.
![diagrama-avaliacao](https://github.com/user-attachments/assets/3965ae1a-36ba-424f-9934-7a76febe3d4a)

