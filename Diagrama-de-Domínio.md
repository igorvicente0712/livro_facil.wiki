
![image](https://github.com/igorvicente0712/livro_facil/assets/81196129/dba7aa4f-aab5-491d-80df-de8c649a22b2)




[Dicionário]

| Classe	| Descrição 	|
|---	|---	|
| Cliente	| Representa um usuário que realiza compras no sistema. Possui informações específicas, como documentos e telefone. A classe cliente se relaciona com o Pedido 1,* , a classe Endereço 1,* |
| Produtos | Representa um item disponível para venda ou empréstimo no sistema. Contém informações como ISBN, título, autor e disponibilidade. A classe Produtos se relaciona com pedido 1,*	|
| Pedido	|  Representa uma compra ou solicitação realizada no sistema. Que Contém informações do número do pedido, data, status, tipo de entrega e o identificador. A classe Pedido se relaciona com Endereço *,1 , a classe Produtos relação 1,* e o a classe pagamento 1,1 , A classe Reembolso 1,* e a classe Avaliação 1,*	|
| Endereço	| Representa um endereço, com informações como cidade, CEP, rua e número. A classe Endereço relaciona 1,0 com o Cliente e se relaciona a classe pedido 0,1|
| Avaliação	| Representa a avaliação de um pedido por um Cliente, incluindo a avaliação do pedido em si, da entrega e comentários adicionais. A classe avaliação se relaciona com a classe Pedidos relação 0,1	|
| Reembolso | Representa o processo de Reembolso de um produto de um pedido. A classe Reembolso se relaciona com a classe Pedidos relação 0,*	|
| Pagamento	| Representa um pagamento realizado, com informações sobre o método de pagamento, status (pendente, aprovado, cancelado) e valor. A classe Pagamento se relaciona com a classe Pedidos relação 1,1	|

