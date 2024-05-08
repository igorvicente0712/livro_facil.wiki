 # Especificação de Casos de Uso

| Identificação | UC‐01 Cadastrar |
| --- | --- |
| Função | Cadastrar a conta no Aplicativo da Livro Facil, assim podendo utilizar o App. |
| Atores | Cliente |
| Pré-condição | O usuário deve aceitar os termos de serviço. |
| Pós-condição | O usuário é cadastrado no sistema e tem acesso à sua conta. |

| Identificação | UC‐02 Logar |
| --- | --- |
| Função | Entrar na conta no Aplicativo da Livro Facil, assim podendo utilizar o App |
| Atores | Cliente |
| Pré-condição | O usuário deve estar cadastrado no sistema da Livro Facil. |
| Pós-condição | O usuário é autenticado no sistema e tem acesso à sua conta. |

| Identificação | UC‐03 Buscar Produtos|
| --- | --- |
| Função | Permitir que Clientes procurem produtos no Aplicativo do Livro Facil |
| Atores | Cliente |
| Pré-condição | O acesso ao Sistema requer que o usuário esteja logado |
| Pós-condição | O usuário encontra o seu produto e prossegue para o carrinho. |

| Identificação | UC‐04 Fazer Pedido|
| --- | --- |
| Função | Permitir que os clientes realizem o pedido. |
| Atores | Cliente |
| Pré-condição | O carrinho deve conter pelo menos um livro. |
| Pós-condição | O pedido foi bem-sucedido e o processo de envio começa. |

| Identificação | UC‐06 Atualizar o status dos livros |
| --- | --- |
| Função | Permitir que a equipe de logística e o cliente atualizem o status do pedido. |
| Atores | CLiente, Equipe de Logistica |
| Pré-condição | O pedido é separado e despachado. |
| Pós-condição | Ambos os lados confirmam e o pedido foi entregue. |

| Identificação     | UC-07 – Avaliar estado dos livros                                                                                                                                                                                                                                                                                                                   |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Função            | O estado dos livros de um pedido deve ser avaliado e registrado no sistema após sua devolução em uma das unidades de recolhimento de livros para finalizar o pedido.                                                                                                                                                                                |
| Atores            | Equipe de Logistica                                                                                                                                                                                                                                                                                                                                 |
| Pré-condição      | Os livros de um pedido devem ter sido devolvidos por parte do cliente e registrado pela unidade de recolhimento.                                                                                                                                                                                                                                    |
| Pós-condição      | O sistema deve estar preenchido com a condição dos livros; o cliente deve estar informado da avaliação.                                                                                                                                                                                                                                             |
| Fluxo principal   |  1. O sistema notifica a equipe sobre a devolução dos livros. </br> 2. O sistema deve listar os livros referentes ao pedido </br> 3. A equipe seleciona realizar a avaliação </br> 4. O sistema mostra o formulário de avaliação </br>5. A equipe preenche a avaliação. </br>6. O sistema registra o resultado.                                     |
| Fluxo Alternativo |                                                                                                                                                                                                                                                                                                                                                     |
| Fluxo Exceção     | 1. Caso a equipe não receba os livros por conta de atraso, o sistema deve notificar o cliente da multa. </br> 2. Caso a equipe não seja notificada por falta de registro na unidade de recolhimento, o sistema deve listar os contatos das unidades de recolhimento para a equipe de logística entrar em contato; e deve ser registrado no sistema. |

| Identificação | UC‐08 Avaliar Pedido |
| --- | --- |
| Função | Permitir que o cliente avalie o pedido. |
| Atores | Cliente |
| Pré-condição | O pedido foi entregue. |
| Pós-condição | O pedido é avaliado e o feedback é recebido. |

| Identificação | UC‐09 Solicitar Reembolso/Troca |
| --- | --- |
| Função | Permitir que o cliente emita um pedido de reembolso/troca. |
| Atores | Cliente |
| Pré-condição | O pedido foi entregue. |
| Pós-condição | O pedido de reembolso/troca é avaliado e segue de acordo com a resposta da equipe. |

-->

