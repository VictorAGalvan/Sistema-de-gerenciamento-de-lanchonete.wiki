### Ver Cardápio → Fazer Pedido
 
1. A tela `Cardapio` solicita ao `CardapioViewController` os itens do cardápio marcado como ativo.
2. O usuário escolhe quantidade de cada item, com botões "+" e "-".
3. Ao clicar em "Info", abre-se `ItensDetail`, onde o usuário marca quais ingredientes quer manter, define a quantidade de cada ingrediente e escreve uma observação.
4. Ao clicar em "Fazer Pedido":
   - Se o acesso for de admin/garçom, o sistema pede o número da mesa.
   - Se o acesso for de cliente autenticado, o sistema usa o cliente logado, sem pedir mesa.
5. Ingredientes e observações podem ser personalizados enquanto o pedido está no carrinho. Depois de criado, o pedido não pode mais ser editado.
6. O `PedidoDAO` confere e desconta do estoque a quantidade de cada ingrediente multiplicada pelo número de porções do item, na mesma transação que grava o pedido. Se faltar estoque, o pedido não é criado.
7. O `CardapioViewController` usa a `PedidoFactory` para instanciar `PedidoMesa` ou `PedidoCliente`, e o `PedidoControler` delega a gravação ao `PedidoDAO`.

Na tela de ingredientes, "Reabastecer" soma uma quantidade inteira positiva ao estoque atual; editar o cadastro do ingrediente altera apenas o nome e a unidade. A quantidade por ingrediente é configurada em cada item do pedido e seu total é descontado do estoque conforme o número de porções.

### Ver Pedidos → Avançar estado
 
1. A tela `Pedidos` lista, via `PedidoControler`, todos os pedidos cujo estado ainda não é "Pronto".
2. Cada linha tem um botão "Detalhes" (mostra os itens do pedido) e um botão "Avançar" (só visível/habilitado para o admin).
3. Ao clicar em "Avançar", o pedido chama `estado.avancar(pedido)`. O objeto de estado atual decide qual é o próximo estado e troca `pedido.estado` por uma nova instância.
4. Quando o pedido chega a "Pronto", o botão "Avançar" é removido da tela.

### Editar Cardápio
 
1. A tela `ListaCardapios` mostra todos os cardápios (versões) cadastrados, com a versão ativa marcada.
2. O admin pode marcar outro cardápio como ativo (`tornar_ativo`), o que desmarca automaticamente o anterior.
3. Ao editar um cardápio, o admin vê a lista de itens daquela versão específica, podendo editar nome/preço/categoria, adicionar item novo, ou remover.