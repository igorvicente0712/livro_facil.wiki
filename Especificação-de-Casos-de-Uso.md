| Identificação 	| UC‐01 Cadastrar 	|
|---	|---	|
| Função 	| Cadastrar a conta no Aplicativo da Livro Facil, assim podendo utilizar o App. 	|
| Atores 	| Cliente 	|
| Pré-condição 	| O usuário deve aceitar os termos de serviço. 	|
| Pós-condição 	| O usuário é cadastrado no sistema e tem acesso à sua conta. 	|
| Fluxo principal 	| 1. O cliente preenche os dados.<br>2. O cliente aceita os termos.<br>3. O sistema cadastra o usuário.<br>4. O sistema envia o usuário para o aplicativo 	|
| Fluxo Alternativo 	| - O cliente já possui conta e é levado para área de login. 	|
| Fluxo Exceção 	| 1. O cliente preenche os dados.<br>2. O cliente nega os termos.<br>3. O sistema barra o cadastro do usuário. 	|
***
| Identificação 	| UC‐02 Logar 	|
|---	|---	|
| Função 	| Entrar na conta no Aplicativo da Livro Facil, assim podendo utilizar o App 	|
| Atores 	| Cliente 	|
| Pré-condição 	| O usuário é autenticado no sistema e tem acesso à sua conta. 	|
| Pós-condição 	| O usuário deve estar cadastrado no sistema da Livro Facil. 	|
| Fluxo principal 	| 1. O cliente preenche os dados.<br>2. O sistema verifica as credenciais do usuário.<br>3. O sistema aceita as credenciais.<br>4. O sistema envia o usuário para o aplicativo 	|
| Fluxo Alternativo 	| - O cliente não possui conta e é levado para área de cadastro. 	|
| Fluxo Exceção 	| 1. O cliente preenche os dados.<br>2. O sistema verifica as credenciais do usuário.<br>3. O sistema nega as credenciais. 	|
***
| Identificação 	| UC‐03 Busca Produtos|
|---	|---	|
| Função 	| Permite a função de catalogar e listar os produtos para uma busca do produto.|
| Atores 	| Cliente	|
| Pré-condição 	| O acesso ao Sistema requer que o usuário esteja logado.|
| Pós-condição 	| O usuário encontra o seu produto e prossegue para o carrinho.|
| Fluxo principal | 1. O cliente abre o catalogo dos produto. <br> 2. O sistema mostra o a disponibilidade dos produtos.|
| Fluxo Alternativo 	| O cliente visualiza produtos não disponiveis .|
| Fluxo Exceção 	| O Sistema pode apresentar erros de disponibilidade, aonde será emitido uma notificação para correção do problema.|
***
| Identificação 	| Fazer Pedido – UC-04 	|
|---	|---	|
| Função 	| Permitir que o cliente possa emitir o pedido. 	|
| Atores 	| Cliente. 	|
| Pré-condição 	| Já tenha um produto escolhido no carrinho. 	|
| Pós-condição 	| O pedido é emitido e entra em fase de separação. 	|
| Fluxo principal 	| 1. O cliente já escolheu os itens e colocou no carrinho.<br>2. O cliente escolheu o método de entrega.<br>3. O cliente o local de entrega.<br>4. O sistema calcula o frete.<br>5. O sistema calcula o preço do pedido.<br>6. O cliente escolhe e preenche o método de pagamento.<br>7. O sistema valida o cartão.<br>8. O sistema valida o pedido com um separador único 	|
| Fluxo Alternativo 	| 1. O cliente já escolheu os itens e colocou no carrinho.<br>2. O cliente escolheu o método de coleta.<br>3. O sistema apresenta os possíveis locais de coleta.<br>5. O sistema calcula o preço do pedido.<br>6. O cliente escolhe e preenche o método de pagamento.<br>7. O sistema valida o cartão.<br>8. O sistema valida o pedido com um separador único 	|
| Fluxo Exceção 	| 1. Caso o local de entrega/coleta seja inválido, deve ser emitido um aviso pelo sistema.<br>2. Caso o pagamento não seja realizado por erro de sistema, o cliente é notificado. 	|
***
| Identificação 	| Enviar Produtos - UC-05 	|
|---	|---	|
| Função 	| Separar os produtos para envio. 	|
| Atores 	| Equipe de Logística. 	|
| Pré-condição 	| Deve existir um pedido em andamento. 	|
| Pós-condição 	| O pedido já foi separado e é enviado para os correios. 	|
| Fluxo principal 	| 1. O sistema emiti a separação dos itens à equipe logística<br>2. O sistema gera um formulário de envio para o correio<br>3. O sistema atualiza o status de rastreio do pedido<br>4. O sistema notifica a confirmação de entrega dos correios<br>5. O sistema solicita a confirmação da entrega vinda do cliente 	|
| Fluxo Alternativo 	|  	|
| Fluxo Exceção 	|	|
***

| Identificação | UC‐06 Atualizar o status dos livros |
| --- | --- |
| Função | Permitir que a equipe de logística e o cliente atualizem o status do pedido. |
| Atores | CLiente, Equipe de Logistica |
| Pré-condição | O pedido é separado e despachado. |
| Pós-condição | Ambos os lados confirmam e o pedido foi entregue. |
| Fluxo principal | 1. O sistema atualiza status de pedido <br> 2. O sistema confirma a checa a entrega dos pedidos <br> 3. O cliente confirma e está ciente da situação e prazos do pedido <br> .4 O sistema registra o pedido 
| Fluxo Alternativo 	| 	|
| Fluxo Exceção |1. O cliente não recebeu a compra , aonde foi estornado qual o sistema notifica novamente a tentativa de entrega 	|
***
| Identificação 	| UC-07 – Avaliar estado dos livros 	|
|---	|---	|
| Função 	| O estado dos livros de um pedido deve ser avaliado e registrado no sistema após sua devolução em uma das unidades de recolhimento de livros para finalizar o pedido. 	|
| Atores 	| Equipe de Logistica 	|
| Pré-condição 	| Os livros de um pedido devem ter sido devolvidos por parte do cliente e registrado pela unidade de recolhimento. 	|
| Pós-condição 	| O sistema deve estar preenchido com a condição dos livros; o cliente deve estar informado da avaliação. 	|
| Fluxo principal 	|  1. O sistema notifica a equipe sobre a devolução dos livros. <br> 2. O sistema deve listar os livros referentes ao pedido <br> 3. A equipe seleciona realizar a avaliação <br> 4. O sistema mostra o formulário de avaliação <br>5. A equipe preenche a avaliação. <br>6. O sistema registra o resultado. 	|
| Fluxo Alternativo 	|  	|
| Fluxo Exceção 	| 1. Caso a equipe não receba os livros por conta de atraso, o sistema deve notificar o cliente da multa. <br> 2. Caso a equipe não seja notificada por falta de registro na unidade de recolhimento, o sistema deve listar os contatos das unidades de recolhimento para a equipe de logística entrar em contato; e deve ser registrado no sistema. 	|
***
| Identificação 	| UC-08 – Avaliar Pedido	|
|---	|---	|
| Função 	| Permissão que o cliente possa realizar a avaliação do pedido.|
| Atores 	| Cliente	|
| Pré-condição 	| O serviço oferecido para cliente já esteja no fim de prazo.|
| Pós-condição 	| O Sistema Possui a avaliação do cliente qual classifica nossos serviços .|
| Fluxo principal | 1. O Sistema disponibiliza o Formulario da avaliação do pedido. <br> 2. O Cliente avalia o Pedido. <br> 3. O sistema Registra o formulário de avaliação. |
| Fluxo Alternativo 	| |
| Fluxo Exceção 	| 1. Caso o cliente não recebe seus pedidos por imprevisos. O sistema deve notificar o cliente e do atraso. <br> 2. Caso o cliente cancele o pedido, a avaliação do pedido deve ser anulada. <br> 3. O Cliente não preenche a avaliação; qual o sistema pede novamente pela avaliação. |
***
| Identificação 	| UC‐09 Solicitar Reembolso/Troca	|
|---	|---	|
| Função 	| Permite que o cliente emita um pedido de reembolso/troca.|
| Atores 	| Cliente	|
| Pré-condição 	| O pedido do cliente ja foi entregue ou se arrependeu da compra .|
| Pós-condição 	| A solicitação do reembolso/troca foi avaliada e segue de acordo com a resposta da equipe responsável .|
| Fluxo principal | 1. O cliente solicita reembolso/troca. <br> 2. O sistema Registra a solicitação de reembolso/troca como um identificador. <br> 3. A equipe avalia a solicitação. <br>4 .O sistema registra a solicitação como aprovada ou negada. |
| Fluxo Alternativo 	| 1. A solicitação pode ser cancelada pelo cliente. <br> 2. O prazo de solicitação atingiu tempo limite após a entrega.|
| Fluxo Exceção 	| Caso o cliente não preencheu ou deixou incompleta para a solicitação o sistema anula o a solicitação de reembolso/troca.|
***
| Identificação 	| UC-10 – Realizar o reembolso/troca 	|
|---	|---	|
| Função 	| Caso um cliente realize a solicitação de reembolso/troca, a mesma deve ser avaliada, realizada e registrada no sistema. 	|
| Atores 	| Equipe financeira 	|
| Pré-condição 	| O cliente deve ter realizado a solicitação de reembolso/troca através do formulário apresentado no aplicativo. 	|
| Pós-condição 	| - Deve ser registrado no sistema a situação final da solicitação. <br>- O cliente deve receber seu dinheiro de volta ou a equipe logística deve ser notificada do envio de um novo livro para troca. 	|
| Fluxo principal 	| 1. A equipe financeira é notificada com a solicitação do cliente.<br>2. O sistema lista as informações do pedido para a avaliação.<br>3. O sistema apresenta os dados do cliente necessários para a realização do reembolso, caso esse seja o caso.<br>4. A equipe logística é notificada em caso de troca.<br>5. A equipe registra no sistema o resultado da avaliação da solicitação.<br> 	|
| Fluxo Alternativo 	| 1. A equipe pode procurar as informações de contato do cliente para pedir mais detalhes para realizar a avaliação, dentro do sistema. 	|
| Fluxo Exceção 	| 1. Caso a solicitação seja inválida, a mesma deve ser registrada como tal no sistema.<br>2. Caso o pagamento não seja realizado por erro de sistema, a equipe financeira é notificada novamente. 	|

