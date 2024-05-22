
![Diagrama_de_Dominio drawio](https://github.com/igorvicente0712/livro_facil/assets/81196129/2130aa8a-fab9-4cb9-803e-0765723b0279)




| Classe	| Descrição 	|
|---	|---	|
| Usuário	| Representa um usuário no sistema, que pode ser um cliente ou um funcionário. Armazena informações básicas do usuário. 	|
| Cliente	| Representa um cliente no sistema, contendo informações específicas como documentos e telefone.	|
| Funcionário	| Representa um funcionário do sistema, com um identificador único, nome, cargo e departamento ao qual pertence.	|
| Livro	| Representa um livro do sistema, com informações como ISBN, título, autor e disponibilidade para empréstimo.	|
| Pedido	|  Representa um pedido realizado, com informações como o número do pedido, data, status, tipo de entrega e o identificador do usuário que o realizou.	|
| Endereço	| Representa um endereço, com informações como cidade, CEP, rua e número.|
| Avaliação	| Representa uma avaliação realizada por um cliente sobre um pedido, incluindo a avaliação do pedido em si, da entrega e comentários adicionais.	|
| AvaliaçãoProdutos	| Representa a avaliação dos produtos devolvidos em um pedido, feita pela equipe de logística.	|
| Devolução	| Representa uma devolução de um pedido, com informações como o identificador da devolução, o identificador do pedido, o status, a data da requisição e a data da conclusão.	|
| Pagamento	|Representa um pagamento realizado, com informações sobre o método de pagamento, o status (pendente, aprovado, cancelado) e o valor.	|
| Logística	| Representa uma entidade responsável pelo processo de logística, com um identificador único e o nome do responsável.	|
| Financeira	| Representa o departamento financeiro do sistema, com o nome do gestor e o nome do departamento.	|
