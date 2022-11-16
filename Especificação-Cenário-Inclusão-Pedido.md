# Cenário Inclusão Pedido - Leonardo Biagiotti Beloti

|Identificador|UC001|
| :---| :---|
|Nome|Inclusão Pedido|
|Atores|Cliente e Franquia|
|Sumário|O cliente realiza um pedido e é encaminhado para a franquia mais próxima.|
|Complexidade|Alta|
|Regras de Negócio|Não utiliza|
|Pré-Condições|Cliente foi cadastrado e está logado, franquia está aberta, existe um cardápio publicado|
|Pós-Condições|O pedido foi realizado e enviado a franquia selecionada|
|Pontos de Inclusão|Localizar franquia|
|Pontos de Exclusão|Não há|

# Fluxo principal
| Ações do Ator | Ações do Sistema |
| :--- | :--- |
|1. Cliente entra no aplicativo e seleciona a opção “Realizar pedido”.| 2. Sistema exibe um menu de opções para realizar um pedido: pizza, bebida e sobremesa.|
|3. Cliente escolhe a opção pizza e define se ela será doce ou salgada, o seu tamanho e se será de um único sabor ou 2 sabores.|4. Sistema salva a opção inserida.|
||5. Sistema exibe os sabores de pizza correspondentes com a escolha anterior.|
|6. Cliente seleciona o(s) sabor(es) de pizza que deseja.|10. Sistema salva o pedido inserido.|
|7. Cliente seleciona a quantidade de pizzas iguais a essa que deseja pedir (1 ou +).||
|8. Cliente seleciona se deseja pedir bebidas ou sobremesas e suas quantidades.||
|9. O cliente adiciona o pedido ao carrinho.||
|11. Cliente seleciona a opção “Finalizar Pedido”.|12. Sistema pergunta qual o endereço de entrega do pedido.|
|13. Cliente informa o endereço de entrega.|14. Sistema salva o endereço inserido.|
||15. Sistema utiliza o endereço do cliente para localizar a franquia mais próxima e/ou menos sobrecarregada.|
||16. Sistema salva a franquia escolhida.|
||17. Sistema pergunta qual será a forma de pagamento na entrega: dinheiro, cartão ou PIX.|
|18. Cliente escolhe a forma de pagamento.|19. Sistema salva a forma de pagamento escolhida.|
||20. Sistema gera e salva um resumo do pedido com itens, valor total, estimativa de tempo de entrega, endereço de entrega e método de pagamento a ser utilizado na entrega.|
||21. Sistema exibe o resumo do pedido ao cliente.|
|22. Cliente seleciona a opção “Concluir pedido”.|23. Sistema converte o resumo do pedido em uma ordem de pedido.|
||24. Sistema envia a ordem de pedido a franquia escolhida.|
||25. Sistema informa ao cliente “Seu pedido foi concluído e enviado para a unidade mais próxima! Para mais informações, acesse a aba Acompanhar Pedido”|

# Fluxo Alternativo – Passo 9 - Sugestão de compra.
| Ações do Ator | Ações do Sistema |
|:---|:---|
|9. Cliente adiciona apenas a pizza ao carrinho. Sem bebidas ou sobremesas. |10. Sistema pergunta se o cliente não gostaria de pedir uma bebida ou sobremesa para acompanhar o pedido.|
|11. Cliente nega a sugestão. |12. Sistema salva o pedido do cliente.|

# Fluxo Alternativo – Passo 13 - Endereço de entrega inválido.
| Ações do Ator | Ações do Sistema |
|:---|:---|
|13. Cliente informa o endereço de entrega. |14. Sistema salva o endereço inserido.|
||15. Sistema utiliza o endereço do cliente para localizar a franquia mais próxima e/ou menos sobrecarregada.|
||16. Sistema constata que o endereço informado não existe ou está incompleto.|
||17. Sistema informa que houve um problema com o endereço e pede ao cliente para inseri-lo novamente.|

# Fluxo Alternativo – Passo 18 - Pagamento em dinheiro.
| Ações do Ator | Ações do Sistema |
|:---|:---|
|18. Cliente informa que o pagamento será em dinheiro.|19. Sistema pergunta se troco é necessário. |
|20. Cliente informa se é necessário ou não, e, em caso afirmativo, quanto. |21. Sistema salva a forma de pagamento escolhida.|

# Diagrama de Sequência
![dia seq](https://user-images.githubusercontent.com/83614505/202071748-4f882962-389a-479f-ba3a-4d402147bbc1.png)

# Diagrama de Classe de Projeto
![dia proj](https://user-images.githubusercontent.com/83614505/202071826-f5c42059-64d4-4b98-aee2-93b742cd4b09.png)

# Interface - Menu principal
![image](https://user-images.githubusercontent.com/83614505/200988265-81a8621c-d2b7-47bf-899d-65fb5450902e.png)
# Interface - Escolha do tipo de pizza
![image](https://user-images.githubusercontent.com/83614505/200988368-2b2d849b-14d4-4233-8fe4-8fc7cf109d0f.png)
# Interface - Escolha do sabor da pizza
![image](https://user-images.githubusercontent.com/83614505/200988471-fd73f575-6387-4a14-8787-ae3df629b212.png)
# Interface - Carrinho do pedido
![image](https://user-images.githubusercontent.com/83614505/200988551-01479678-91a3-4c1a-8339-ee7f7212878d.png)
# Interface - Endereço de entrega e método de pagamento
![image](https://user-images.githubusercontent.com/83614505/200988682-d5a786d6-99f7-498a-9b46-7162f11c8971.png)
# Interface - Resumo do pedido e seus dados
![image](https://user-images.githubusercontent.com/83614505/200988765-2019f287-a82d-4911-a30a-013795046638.png)
# Interface - Mensagem pós compra
![image](https://user-images.githubusercontent.com/83614505/200988840-c893ccd0-9ff8-40f2-857d-5132f33e69a4.png)

