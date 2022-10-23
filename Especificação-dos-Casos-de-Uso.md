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
Fluxo de Eventos | 1. Cliente busca por opções e seleciona aquilo que deseja pedir 
-| 2. Sistema adiciona o item ao carrinho e mostra para o cliente todos os itens previamente selecionados 
-| 3. Cliente pode então adicionar novos itens (repetindo itens 1 e 2), ou avançar para o pagamento 
-| 4. Sistema solicita dados para login do cliente
-| 5. Cliente preenche com as informações da conta
-| 6. Sistema valida as informações e exibe na tela os métodos de pagamento (dinheiro, cartão de crédito ou pix)
-| 7. Cliente seleciona o método de pagamento
-| 8. Sistema pergunta ao cliente se o endereço cadastrado é o correto para o envio do pedido
-| 9. Cliente confirma que o endereço está correto
-| 10. Sistema atualiza o estado do cliente para “Pedido realizado”
Fluxo de Eventos Alternativo | 4. Cliente não possui uma conta cadastrada
-| 4.1 Sistema pede para que o cliente preencha um formulário com informações como: nome, número de telefone, endereço para entrega e e-mail
-| 4.2 Cliente preenche o formulário
-| 4.3 Sistema exibe uma tela com a mensagem "Conta criada com sucesso"
-| 4.4 Sistema retorna para o passo 4 pedindo para o cliente efetuar o login  
-| 7.1 Cliente seleciona método de pagamento por dinheiro (acontecerá no momento da entrega)
-| 7.1.1 Sistema adiciona o estado “Aguardando Pagamento” ao pedido que indica que o entregador deverá receber o pagamento no momento da entrega
-| 7.1.2 Sistema segue para o passo 8
-| 7.2 Cliente seleciona método de pagamento através do sistema (cartão de crédito)
-| 7.2.1 Sistema exibe um formulário com as informações que o cliente precisa preencher
-| 7.2.2 Cliente preenche com as informações do cartão
-| 7.2.3 Sistema valida as informações
-| 7.2.4 Sistema segue para o passo 8
-| 7.3 Cliente seleciona método de pagamento através do sistema (pix)
-| 7.3.1 Sistema exibe na tela um QR code juntamente com uma chave para o caso de o cliente preferir copiá-la
-| 7.3.2 Cliente efetua o pagamento
-| 7.3.3 Sistema segue para o passo 8
-| 8. Endereço cadastrado não é o correto
-| 8.1 Sistema exibe todas as informações da conta do cliente
-| 8.2 Cliente altera o endereço para entrega
-| 8.3 Sistema atualiza o endereço da conta
-| 8.4 Sistema volta ao passo 8
Fluxo de Exceção | 2. Pedido contém um ou mais itens indisponíveis ou que não podem atender as quantidades exigidas pelo cliente
-| 2.2 Sistema destaca os itens que não estão dísponiveis e mostra algumas sugestões que podem substituí-los
-| 2.3 Cliente seleciona se deseja substituir os itens por outros que estejam disponíveis ou se deseja removê-los do pedido
-| 2.4 Sistema faz as devidas adaptações ao pedido do cliente
-| 2.5 Sistema volta ao passo 2 e verifica se não existem outros itens gerando conflitos
-| 6. Dados inválidos ou não informados pelo cliente   
-| 6.1 Sistema evidencia os campos no formulário que foram escritos incorretamente ou deixados em branco e solicita que o cliente responda corretamente
-| 6.2 Cliente preenche os campos destacados
-| 6.3 Sistema volta ao passo 6
-| 7. Cliente seleciona um método de pagamento indisponível naquele momento
-| 7.1 Sistema evidencia a marcação do cliente e solicita para que ele selecione uma opção válida
-| 7.2 Sistema volta novamente para o passo 7
Ponto de Inclusão | Não há
Ponto de Extensão | Não há

</div></b><!--EndFragment-->
</body>
</html>

# Matheus Farias de Oliveira Matsumoto
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-1f0e77a1-7fff-a2b4-424e-52d6a0d1aa06"><div dir="ltr" style="margin-left:0pt;" align="left">

Elementos de Formulário | Descrição
-- | --
Nome | Entregar Pedido
Ator(es) | Entregador (principal), Cliente (secundário)
Sumário | A pizza é enviada ao entregador e é informado ao sistema que a pizza está a caminho, sendo esse processo completado com o recebimento da pizza pelo cliente e a confirmação da entrega tanto pelo entregador quanto pelo cliente.
Pré-Condição | O pedido deve ser previamente preparado pela pizzaria e entregue ao entregador, estado do sistema passa a ser “Pedido a caminho”
Pós-Condição | Entregador deve entregar o pedido ao cliente e tanto o cliente quanto o entregador devem confirmar a entrega no sistema.
Fluxo de Eventos | 1. O entregador recebe o pedido e checa os itens desse pedido. Uma página de confirmação é apresentada na tela do dispositivo do entregador. Caso tudo esteja correto, ele confirma. Caso o contrário, devolve o pedido à pizzaria e espera até que o pedido seja montado da maneira correta.
-| 2. A rota do entregador até o destino é exibida na tela do dispositivo do entregador com um botão de "Iniciar Entrega". Quando o botão é clicado, inicia o contador de tempo de entrega. 
-| 3. Enquanto a pizza não for entregue, o sistema atualiza as informações sobre a localização do entregador e quanto tempo resta para que a pizza chegue ao seu destino.
-| 4. Quando o entregador se aproximar do destino, a tela do dispositvo do entregador dá um zoom na sua posição no mapa da rota de entrega e apresenta um botão de "Entregador chegou!". Quando o entregador clicar nesse botão, o sistema informa ao dispositivo do cliente que a entrega chegou no endereço solicitado e está esperando que o cliente a receba.
-| 5. Uma mensagem de confirmação de entrega é mostrada para o cliente e para o entregador.
-| 6. Tanto o entregador quanto o cliente confirmam para o sistema que a pizza foi entregue. 
-| 7. Por fim, o sistema atualiza o estado do pedido para “Pedido entregue”.
Fluxo de Eventos Alternativo | 4. Pizza não chegou ao destino em menos de 1 hora
-| 4.1 O sistema informa ao cliente e à pizzaria o tempo decorrido e pergunta ao cliente se deseja cancelar a entrega.
-| 4.2.1 Cliente deseja cancelar a entrega
-| 4.2.1.1 O sistema informa à pizzaria e ao próprio cliente que a entrega foi cancelada e efetuará um reembolso ao cliente se o pagamento tiver sido realizado;
-| 4.2.1.2 Sistema cancela o pedido e atualiza o estado do pedido para “Pedido cancelado”.
-| 4.2.2 Cliente opta por esperar a entrega
-| 4.2.2.1 Sistema segue para o passo 3 
-| 6. Uma das partes não confirmou a entrega da pizza.
-| 6.1 Sistema verifica qual usuário não confirmou a entrega.
-| 6.2. A parte que não confirmou recebe uma notificação que o pedido foi entregue, pedindo novamente a confirmação. 
-| 6.3 Se há uma resposta de que a pizza não foi entregue, o sistema encaminha o contato da pizzaria a parte que não confirmou, para que esta contate o suporte.
-| 6.4 Se há a confirmação da parte faltante, segue para o passo 5.
Ponto de Inclusão | Não há
Ponto de Extensão | Não há

</div></b><!--EndFragment-->
</body>
</html>