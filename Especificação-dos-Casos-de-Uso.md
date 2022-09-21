# Leonardo Pinheiro de Souza
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-1f0e77a1-7fff-a2b4-424e-52d6a0d1aa06"><div dir="ltr" style="margin-left:0pt;" align="left">

Elementos de Formulário | Descrição
-- | --
Nome | Realizar Pedido
Ator(es) | Cliente (principal), Pizzaria (secundário)
Sumário | Permitir que o cliente realize um pedido para a pizzaria
Pré-Condição | Sistema da pizzaria mostrando o cardápio de opções para o cliente
Pós-Condição | Pedido computado pelo sistema e recebido pela pizzaria
Fluxo de Eventos | 1. Cliente seleciona aquilo que deseja pedir 
-| 2. O sistema exibe para o cliente tudo aquilo que está computado no pedido 
-| 3. O cliente pode então adicionar novos itens (repetindo itens 1 e 2), ou avançar para o pagamento 
-| 4. Sistema solicita informações pessoais do cliente, como nome, email, número de telefone, cpf e endereço para o qual o pedido será enviado 
-| 5. Cliente preenche o formulário 
-| 6. Sistema valida as informações e exibe na tela os métodos de pagamento 
-| 7. Cliente seleciona o método de pagamento que deseja e se necessário fornece as devidas informações 
-| 8. Caso o pagamento já tenha sido realizado através do sistema, este irá validar esse pagamento
-| 9. Sistema atualiza o estado do cliente para “Pedido realizado” e encaminha o pedido para a pizzaria
Fluxo de Eventos Alternativo | 6. Dados inválidos ou não informados pelo cliente   
-| 6.1 Sistema evidencia os campos no formulário que foram escritos incorretamente ou deixados em branco e solicita que o cliente responda corretamente
-| 6.2 Sistema continua do passo 5
-| 7. Cliente seleciona um método de pagamento indisponível naquele momento
-| 7.1 Sistema evidencia a marcação do cliente e solicita para que ele selecione uma opção válida
-| 7.2 Sistema volta novamente para o passo 7
-| 8. Para o caso do pagamento ser juntamente da entrega
-| 8.1 Sistema adiciona o estado “Aguardando Pagamento” ao pedido que indica que o entregador deverá receber o pagamento no momento da entrega
-| 8.2 Sistema segue para o passo 9
Ponto de Inclusão | Não há
Ponto de Extensão | Não há

</div></b><!--EndFragment-->
</body>
</html>

# Matheus Farias de Oliveira Matsumoto

![Entregar Pedido](https://github.com/MatheusFarias03/ProjetoPizza/blob/main/CasoDeUsoEntregarPedido(1).jpg)