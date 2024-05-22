

![DIagrama de Dominio drawio (2)](https://github.com/igorvicente0712/livro_facil/assets/81196129/72213ed5-e121-4618-bba9-9915635ba07c)


[Dicionário]

| Classe	| Descrição 	|
|---	|---	|
| Usuário	| Representa qualquer pessoa que interage com o sistema, podendo ser um Cliente ou um Funcionário, qual armazena informações do usuário, como nome, cpf e outros  	|
| Cliente	| Representa um usuário que realiza compras no sistema. Possui informações específicas, como documentos e telefone.	|
| Funcionário	| Representa um membro da equipe do sistema, com um identificador único, nome, cargo e departamento.	|
| Livro	| Representa um item disponível para venda ou empréstimo no sistema. Contém informações como ISBN, título, autor e disponibilidade.	|
| Pedido	|  Representa uma compra ou solicitação realizada no sistema. Que Contém informações do número do pedido, data, status, tipo de entrega e o identificador.	|
| Endereço	| Representa um endereço, com informações como cidade, CEP, rua e número.|
| Avaliação	| Representa a avaliação de um pedido por um Cliente, incluindo a avaliação do pedido em si, da entrega e comentários adicionais.	|
| AvaliaçãoProdutos	| Representa a avaliação dos produtos devolvidos em um pedido, feita pela equipe de Logística.	|
| Devolução	| Representa o processo de devolução de um pedido. 	|
| Pagamento	| Representa um pagamento realizado, com informações sobre o método de pagamento, status (pendente, aprovado, cancelado) e valor.	|
| Logística	| Representa a entidade responsável pelo processo de logística, com um identificador único e o nome do responsável.|
| Financeira	| Representa o departamento financeiro do sistema, com o nome do gestor e o nome do departamento.	|
