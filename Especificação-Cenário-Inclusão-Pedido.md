# Cenário Inclusão Pedido - Leonardo Biagiotti Beloti

|Identificador|UC001|
| :---| :---|
|Nome|Inclusão Pedido|
|Atores|Cliente e Franquia|
|Sumário|O cliente realiza um pedido e é encaminhado para a franquia mais próxima.|
|Complexidade|Alta|
|Regras de Negócio|Não utiliza|
|Pré-Condições|Cliente foi cadastrado e está logado, pizzaria está aberta|
|Pós-Condições|O pedido foi realizado e enviado a franquia selecionada|
|Pontos de Inclusão|Localizar franquia|
|Pontos de Exclusão|Não há|

# Fluxo principal
| Ações do Ator | Ações do Sistema |
| :--- | :--- |
|1. Cliente entra no aplicativo e seleciona a opção “Realizar pedido”.| 2. O sistema exibe o cardápio completo.|
|3. Cliente define o tamanho da pizza e o tipo de borda, depois pode escolher o(s) sabor(es). Depois pode selecionar bebidas e então sobremesas. Todos os itens tem quantidades selecionáveis.| 5. Sistema salva o pedido do cliente.|
|4. O cliente adiciona o pedido ao carrinho.|
|6. Cliente seleciona a opção “Finalizar pedido”.|7. Sistema pergunta qual o endereço de entrega do pedido. |
|8. Cliente informa o endereço de entrega.|9. Sistema salva o endereço inserido.|
||10. Sistema utiliza o endereço do cliente para localizar a franquia mais próxima e/ou menos sobrecarregada. |
||11. Sistema salva a franquia escolhida.|
||12. Sistema pergunta qual será a forma de pagamento: dinheiro ou cartão.|
|13. Cliente informa o pagamento preferido.|14. Sistema salva a forma de pagamento escolhida.|
||15. Sistema gera e salva um resumo do pedido com itens, valor total, estimativa de tempo de entrega, endereço de entrega e método de pagamento.|
||16. Sistema exibe o resumo do pedido ao cliente.|
|17. Cliente seleciona a opção “Concluir pedido”.|18. Sistema converte o resumo do pedido em uma ordem de pedido.|
||19. Sistema envia a ordem de pedido a franquia escolhida.|
||20. Sistema informa ao cliente “Seu pedido foi concluído e enviado para a unidade mais próxima!”|

# Fluxo Alternativo – Passo 3 - Sugestão de compra.
| Ações do Ator | Ações do Sistema |
|:---|:---|
|3. Cliente adiciona apenas a pizza ao carrinho. Sem bebidas ou sobremesas. |4. Sistema pergunta se o cliente não gostaria de pedir uma bebida ou sobremesa para acompanhar o pedido.|
|5. Cliente nega a sugestão. |6. Sistema salva o pedido do cliente.|

# Fluxo Alternativo – Passo 8 - Endereço de entrega inválido.
| Ações do Ator | Ações do Sistema |
|:---|:---|
|8. Cliente informa o endereço de entrega. |9. Sistema salva o endereço inserido.|
||10. Sistema utiliza o endereço do cliente para localizar a franquia mais próxima e/ou menos sobrecarregada.|
||11. Sistema constata que o endereço informado não existe ou está incompleto.|
||12. Sistema informa que houve um problema com o endereço e pede ao cliente para inseri-lo novamente.|

# Fluxo Alternativo – Passo 13 - Pagamento em dinheiro.
| Ações do Ator | Ações do Sistema |
|:---|:---|
|13. Cliente informa que o pagamento será em dinheiro.|14. Sistema pergunta se troco é necessário. |
|15. Cliente informa se é necessário ou não, e, em caso afirmativo, quanto. |16. Sistema salva a forma de pagamento escolhida.|

# Interface - Inclusão Pedido
![image](https://user-images.githubusercontent.com/83614505/193378264-f9d82450-035b-4e8d-bdb8-69d645f965ab.png)


