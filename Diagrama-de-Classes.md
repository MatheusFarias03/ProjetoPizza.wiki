![Diagrama de Classe](https://github.com/MatheusFarias03/ProjetoPizza/blob/main/DiagramaClasse(4).png?raw=true)

# Dicionário do Diagrama de Classes:

* **Cliente**: A classe Cliente possui todas as informações pessoais que o cliente fornece para o sistema para que seja possível realizar o pedido, essas informações incluem: id(usado pelo sistema para identificar o cliente), nome, telefone, email, cpf e endereço. 

* **Pedido**: A classe Pedido contém todas as informações sobre o pedido que o cliente realizou, sendo elas: o código do pedido (id), o preço gasto pelo cliente, juntamente com a data e hora em que o pedido foi realizado, o estado do pedido, por meio deste é possível identificar como está o andamento do preparo ou da entrega do pedido, além também da avaliação que o cliente irá realizar a respeito do pedido.

* **ItemPedido**: A classe ItemPedido contém especificações a respeito da quantidade que determinado item foi pedido pelo cliente.
* **Individual** e **Combo**: As classes Individual e Combo são filhas da classe ItemPedido e indicam se o item é vendido separadamente ou em conjunto com outros itens.

* **Produto**: A classe Produto contém informações sobre os diferentes produtos que o cliente pediu, sendo elas: nome do produto, uma breve descrição do mesmo, seu preço unitário e em caso de promoções, possui também o desconto.
* **Seção**: A classe Seção está relacionada a qual parte do cardápio determinado produto selecionado pelo cliente pertence (ex.: entradas, bebidas, pizzas, sobremesas, etc.)
* **Cardápio**: A classe Cardápio possui todas as informações a respeito de todos os produtos da pizzaria, contém todas as seções
* **Pizza**, **Bebida** e **Sobremesa**: As classes Pizza, Bebida e Sobremesa são filhas da classe Produto e contém a categoria do produto, facilitando sua diferenciação no cardápio.

* **MetodoPagamento**: A classe MetodoPagamento guarda a informação sobre o método de pagamento que o cliente selecionou na hora de fazer sua compra.

* **Pagamento**: A classe Pagamento armazena informações como valor pego, data e hora do pagamento.

* **Pizzaria**: A classe Pizzaria contém informações a respeito da mesma que tanto o sistema quanto o cliente podem vir a necessitar, entre elas estão: id, telefone e endereço.
* **Franquia**: A classe Franquia contém a localização de todas as unidades franqueadas.

* **Entregador**: A classe Entregador possui informações a respeito do funcionário que vai entregar o pedido, como id e localização, além de informações a respeito do próprio pedido, como o id do pedido, o id de quem vai receber o pedido (cliente) e uma avaliação feita pelo cliente a respeito do entregador e da entrega.

* **Entrega**: A classe Entrega contém o código da entrega juntamente com o estado que indica se a entrega foi realizada, ou está a caminho.

* **Avaliação**: A classe Avaliação possui a nota dada pelo cliente juntamente com uma descrição que seriam comentários bons ou ruins do cliente a respeito da entrega.