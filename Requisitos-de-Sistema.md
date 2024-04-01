# Requisitos Funcionais

### Cadastro

RF01 - O sistema deve apresentar os termos de uso

RF02 - O sistema permitir o cadastro do cliente

[//]: # (RF03 - O sistema deve mostrar que o cadastro foi realizado com êxito)


### Login

RF03 - O sistema deve permitir o login do cliente

[//]: # (RF05 - O sistema deve mostrar que o o login foi realizado com êxito)


### Aluguel de livros

RF04 - O sistema deve listar os livros no catálogo

RF05 - O sistema deve permitir que os clientes visualizem informações detalhadas sobre cada livro

RF06 - O sistema deve verificar a disponibilidade dos livros

RF07 - O sistema deve permitir que os usuários adicionem livros ao carrinho

RF08 - O sistema deve permitir que o cliente escolha entre entrega e resgate

RF09 - O sistema deve calcular o custo total do aluguel com base nos livros selecionados

RF10 - O sistema deve calcular o frete caso seja entrega

RF11 - O sistema deve deve listar os locais de coleta disponíveis caso seja resgate

RF12 - O sistema deve cobrar o pedido de um cartão de crédito ou débito

RF13 - O sistema deve checar a validade do cartão

RF14 - O sistema deve registrar a solicitação com um identificador único

[//]: # (RF14 - O sistema deve notificar a confirmação do pedido)


### Entrega

RF15 - O sistema deve emitir a separação dos itens à equipe logística

RF16 - O sistema deve gerar um formulário de envio para o correio

RF17 - O sistema deve enviar aos correios o formulário gerado sobre o pedido

RF18 - O sistema deve atualizar o status de rastreio do pedido

RF19 - O sistema deve notificar a confirmação de entrega dos correios

RF20 - O sistema deve solicitar a confirmação da entrega vinda do cliente


### Devolução

RF21 - O sistema deve notificar o prazo de devolução

RF22 - O sistema deve registrar a devolução dos itens

RF23 - O sistema deve solicitar a avaliação do pedido ao cliente


### Reembolso/Troca

RF24 - O sistema deve permitir que os usuários solicitem reembolsos para pedidos dentro de um prazo especificado após a entrega

RF25 - O sistema deve registrar a solicitação de reembolso/troca com um indentificador

RF26 - O sistema deve apresentar a confirmação da solicitação ao cliente

RF27 - O sistema deve registrar se a solicitação foi aprovada ou negada

RF28 - O sistema deve apresentar o endereço de devolução dos itens a serem reembolsados ou trocados

RF29 - O sistema deve notificar o setor financeiro sobre o estorno, caso tenha sido escolhido pelo cliente

RF30 - O sistema deve notificar a equipe da troca, caso tenha sido escolhido pelo cliente

RF31 - O sistema deve listar os itens para a troca

# Requisitos Não Funcionais

### Qualidade

RNF01 - O sistema deve ser capaz de lidar com um grande volume de tráfego simultâneo durante períodos de pico, tendo um tempo de resposta abaixo de 2 segundos para cada requisição do cliente

RNF02 - O catálogo de livros deve ser organizado através de categorias e, dentro delas, os livros devem ser organizados por popularidade para facilitar a exploração dos produtos

RNF03 - O sistema deve adotar práticas de segurança robustas para proteger os dados dos clientes seguindo as normas da LGPD

RNF04 - A equipe logística deve ser capaz de utilizar o sistema e verificar quais produtos devem ser separados com apenas 2 horas de treinamento, com uma taxa de erro menor que 5 produtos errados ao mês

### Técnica

RNF05 - O sistema deve ser compatível com uma variedade de dispositivos e plataformas, incluindo navegadores da web e dispositivos móveis

RNF06 - A arquitetura do sistema deve ser projetada para escalar para cima ou para baixo dependendo da necessidade do servidor dentro de 5 minutos

RNF07 - O código e a infraestrutura do sistema devem ser organizados e documentados através de padrões internos previamente estabelecidos

[//]: # (, facilitando a manutenção contínua, atualizações e implementação de novos recursos)

RNF08 - O sistema deve ser capaz de integrar-se de forma segura e confiável com sistemas de pagamento online, como PayPal, para transações financeiras durante o aluguel e solicitações de reembolso/troca