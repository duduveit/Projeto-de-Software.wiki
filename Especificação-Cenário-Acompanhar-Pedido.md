# Cenário Acompanhamento Pedido - Eduardo Veit Ferrão
|Identificador|UC002|
| :---  | :---|
|Nome|Acompanhamento Pedido|
|Atores|Cliente (Principal)|
|Sumário|Permitir o cliente solicitar o acompanhamento dos pedidos realizados na plataforma da ComeBem Pizzaria|
|Complexidade|Alta|
|Regras de Negócio|Não há|
|Pré-Condições|Cliente com login válido, cliente com pedidos em andamento ou pedidos anteriores entregues|
|Pós-Condições|Informações do pedido do cliente exibidas: número do pedido, entrega prevista, produtos pedidos, valor total, andamento da entrega, rota de entrega.|
|Pontos de Inclusão|Busca Pedido|
|Pontos de Exclusão|Não há|

# Fluxo principal
| Ações do Ator | Ações do Sistema |
| :---| :--- |
|1. O cliente solicita ao sistema o acompanhamento do pedido.| 2. O sistema realiza uma busca de todos os pedidos realizados pelo cliente|
||3. O Sistema exibe uma interface listando os pedidos realizados pelo cliente.|
|4. O cliente seleciona um pedido específico para acompanhar. | 5. Sistema exibe informações do pedido selecionado pelo cliente: número do pedido,  entrega prevista, produtos pedidos, valor total, andamento da entrega, rota de entrega e o caso de uso termina.|

# Fluxo alternativo - Passo 2 - Não há pedidos realizados
| Ações do Ator | Ações do Sistema |
| :---| :--- |
||2. O sistema informa que não existem pedidos a serem consultados; caso de uso encerrado|

# Fluxo alternativo - Passo 4 - Pedido cancelado
| Ações do Ator | Ações do Sistema |
| :---| :--- |
||4. O sistema informa que o pedido está cancelado e retorna ao passo 3.|

# Interface - Informações do pedido selecionado pelo cliente
![image](https://user-images.githubusercontent.com/84543379/193375764-756745c3-7491-4892-9a75-9e0c4be119df.png)





