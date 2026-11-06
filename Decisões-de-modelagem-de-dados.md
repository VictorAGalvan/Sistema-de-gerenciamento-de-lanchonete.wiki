### Cardápio ativo
 
A tabela `cardapios` tem uma coluna `ativo` (booleano). Apenas um cardápio pode estar ativo por vez — essa regra é garantida pelo `CardapioDAO.set_ativo()`, que desmarca todos os cardápios antes de marcar o escolhido. É a versão ativa que aparece para o cliente na tela "Ver Cardápio".
 
### Item de cardápio pertence a um único cardápio
 
A chave estrangeira está em `itensCardapio.idcardapio` (não o inverso). Isso significa que cada versão do cardápio tem sua própria cópia de cada item — o "X-Burguer" da versão 1.0 e o "X-Burguer" da versão 3.0 são registros diferentes no banco, mesmo tendo o mesmo nome. Essa decisão evita que editar um item em uma versão do cardápio afete outras versões.
 
### Duas tabelas de junção para ingredientes
 
- `itemIngredienteCardapio`: liga um item do cardápio aos ingredientes da receita padrão.
- `itemIngredienteItensPedido`: liga um item de um pedido específico aos ingredientes que o cliente escolheu manter naquele pedido.
Essa separação existe porque a personalização feita por um cliente em um pedido (por exemplo, remover cebola) não pode alterar a receita padrão do prato no cardápio.