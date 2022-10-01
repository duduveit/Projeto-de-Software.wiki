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