[!Diagrama de Classe](https://github.com/MatheusFarias03/ProjetoPizza/blob/main/DiagramaClasse(1).jpg)

# Dicionário do Diagrama de Classes:

_**Cliente**_
* **id** - identificação do cliente;
* **nome** - nome do cliente;
* **telefone** - telefone do cliente;
* **email** - email do cliente;
* **endereço** - endereço do cliente (onde a pizza será entregue);

_**Pedido**_
* **id** - identificação do pedido;	
* **preco** - preco do pedido;
* **data** - data em que o pedido foi realizado;
* **hora** - horário que o pedido foi realizado;

_**ItemPedido**_
* **quantidade** - a quantidade de um mesmo produto;

_**Produto**_
* **nome** - nome do produto pedido pelo cliente;
* **descricao** - descricao do produto pedido pelo cliente;
* **precoUnitario** - preco do produto;
* **desconto** - quantidade que será descontada do precoUnitario caso haja alguma promoção;

_**Pagamento**_
* metodoPagamento - forma como o cliente irá realizar o pagamento;

_**Pizzaria**_
* **id** - identificador para a pizzaria;
* **telefone** - telefone da pizzaria;
* **endereço** - endereço da pizzaria (de onde o entregador sairá com os pedidos);

_**Entregador**_
* **id** - identificador para o entregador;
* **idCliente** - identifica um cliente específico para ter informações sobre onde o pedido deve ser entregue;
* **idPedido** - identifica um pedido específico, que será entregue para o cliente que possui idCliente;

_**Sistema**_ 
* **idCliente** - identifica um cliente específico;
* **idPizzaria** - identifica a pizzaria que faz parte;
* **idEntregador** - identifica um entregador específico;



