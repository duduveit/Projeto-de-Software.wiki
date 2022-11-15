# Cenário Acompanhamento Pedido - Eduardo Veit Ferrão
|Identificador|UC002|
| :---| :---|
|Nome|Acompanhamento Pedido|
|Atores|Cliente (Principal)|
|Sumário|Permitir o cliente solicitar o acompanhamento dos pedidos realizados na plataforma da ComeBem Pizzaria|
|Complexidade|Alta|
|Regras de Negócio|RN01|
|Pré-Condições|Cliente com login válido, cliente com pedidos em andamento ou pedidos anteriores entregues|
|Pós-Condições|Informações do pedido do cliente exibidas: número do pedido, entrega prevista, produtos pedidos, valor total, andamento da entrega, rota de entrega.|
|Pontos de Inclusão|Busca Pedido|
|Pontos de Exclusão|Não há|

# Fluxo principal
| Ações do Ator | Ações do Sistema |
| :---| :--- |
|1. No menu principal, o cliente seleciona a opção Pedidos. | 2. O sistema realiza uma busca de todos os pedidos filtrado pelo cliente logado|
||3. O Sistema exibe uma interface listando os pedidos em andamento ou concluídos do cliente. Na interface, cada pedido contém: número do pedido, etapa do processo, data.|
|4. O cliente seleciona um pedido específico. | 5. Sistema busca o id do pedido especificado pelo cliente e exibe um menu de opções ao pedido em andamento do cliente: acompanhar pedido, cancelar pedido ou alterar pedido.|
|5. Cliente seleciona a opção acompanhar pedido. | 7. Sistema exibe informações do pedido selecionado pelo cliente: número do pedido,  entrega prevista, produtos pedidos, valor total, andamento da entrega, rota de entrega e o caso de uso termina.|

# Fluxo alternativo - Passo 2 - Não há pedidos realizados
| Ações do Ator | Ações do Sistema |
| :---| :--- |
||2. O sistema informa que não existem pedidos a serem consultados e retorna ao menu principal|

# Fluxo alternativo - Passo 4 - Pedido cancelado
| Ações do Ator | Ações do Sistema |
| :---| :--- |
||4. O sistema informa que o pedido está cancelado e retorna ao passo 3.|

# Diagrama de sequência
![image](https://user-images.githubusercontent.com/84543379/202026298-306443b8-6ae6-4c9d-8d13-5f5b31876bdf.png)

# Diagrama de classe de projeto
![image](https://user-images.githubusercontent.com/84543379/202027676-c84e0bdd-9237-4713-9ac4-f605c3be7905.png)

# Interface - Cliente no menu principal
![image](https://user-images.githubusercontent.com/84543379/200939748-6f74ac9f-d742-478a-a3ca-03bc801bafcd.png)
# Interface - Pedidos realizados pelo cliente
![image](https://user-images.githubusercontent.com/84543379/200941892-18968fb6-3423-4b96-b5e5-42c81bd06991.png)
# Interface - Opções do cliente ao escolher um pedido
![image](https://user-images.githubusercontent.com/84543379/200941003-e285dac2-cece-4616-8b1a-955fa570e68a.png)
# Interface - Detalhes do pedido ao escolher a opção acompanhar pedido
![image](https://user-images.githubusercontent.com/84543379/193375834-2c13c2a6-ef5d-40d4-bada-8f9a0ab4893e.png)





