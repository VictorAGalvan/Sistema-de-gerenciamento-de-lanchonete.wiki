### Factory Method — `PedidoFactory`
 
**Problema:** um pedido pode ser feito por um cliente autenticado ou anotado por um garçom em uma mesa. As duas situações têm dados quase idênticos (itens, quantidade, observação, ingredientes), diferindo apenas em quem fez o pedido (cliente ou mesa).
 
**Solução:** `PedidoFactory` decide, a partir dos parâmetros recebidos, se instancia `PedidoMesa` ou `PedidoCliente` — duas subclasses de `Pedido`. Isso evita que a View precise conhecer os detalhes de construção de cada tipo de pedido; ela só chama o método certo da fábrica.
 
**Por que não usamos herança/composição direta em `ItensPedido`/`ItensCardapio`:** `ItensPedido` é uma especialização de `ItensCardapio` (herda id, nome, preço, categoria, ingredientes) e acrescenta apenas quantidade e observação. Um `ItensPedido` só existe se houver um `ItensCardapio` correspondente, com os mesmos dados base. Por isso optamos por herança direta ali, em vez de outro padrão — não havia variação de tipo a abstrair, só reaproveitamento de dados.
 
### State — `EstadoPedido` e subclasses
 
**Problema:** um pedido passa por estados sequenciais (Recebido → Na Fila → Em Preparo → Pronto), e cada estado só pode avançar para o seguinte, nunca voltar ou pular. Fazer isso com condicionais (`if estado == "recebido": ...`) cresce em complexidade a cada novo estado.
 
**Solução:** cada estado é uma classe própria, com um método `avancar(pedido)` que sabe para qual próximo estado o pedido deve ir. O objeto `Pedido` guarda uma referência ao estado atual e delega a ele a decisão de avançar. Isso concentra a lógica de transição em um lugar por estado, em vez de espalhar condicionais pelo sistema.
 
### DAO / Repository
 
Já descrito na seção 2.2. Não estava no escopo original da explicação sobre padrões de projeto, mas é um padrão presente e relevante — a interface fixa entre DAO mock e DAO SQL é o que permite duas branches do projeto (com banco e sem banco) compartilharem toda a lógica de Controller e View.