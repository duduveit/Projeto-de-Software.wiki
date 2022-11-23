# Cenário Realizar Entrega - Lucas Iudi Corregliano Gallinari

|Identificador|UC003|
| :--- | :--- |
|Nome|Entrega pedido|
|Atores|Entregador (Principal), Cliente(Secundário)|
|Sumário|O Entregador entrega o pedido finalizado para o cliente|
|Complexidade|Alta|
|Regras de Negócio|RN03|
|Pré-Condições|O pedido deve estar pronto, e o pagamento deve ter sido realizado, local de entrega informado.|
|Pós-Condições| O pedido será finalizado e o entregador será dispensado da entrega|
|Pontos de Inclusão|Não há|
|Pontos de Exclusão|Não há|

# Fluxo principal
| Ações do Ator | Ações do Sistema |
| :--- | :--- |
|1. O Entregador aceita a realizar a entrega e recolhe o pedido finalizado e pago, e o armazena no veiculo, que será utilizado para a entrega.| 2. O Sistema informa que o pedido já foi finalizado para o Cliente. 3. O Sistema informa ao Entregador as informações necessárias como: Local de Entrega, nome do Cliente e quais foram os itens pedido.|
|4. O Entregador informa o Sistema que vai iniciar o trajeto.| 5. O Sistema informa o Cliente que o Entregador está a caminho e calcula menor rota entre a franquia e o local de entrega, e informa ao Entregador a rota calculada.|
|6. O Entregador inicia o trajeto entre a franquia e o local de entrega.| 7. O Sistema informa para o Cliente e ao Entregador, o tempo aproximado do trajeto e a distancia do Entregador até o local de entrega.|
|8. O Entregador dirige da franquia até o local de entrega pela rota calculada.|9. O Sistema atualiza as informações de tempo de chegada e distancia entre o entregador e o local de entrega, conforme o entregador se dirige até o local de entrega, e mostra as informações para o Cliente e para o Entregador|
|10. O Entregador avisa ao Sistema, que ele chegou ao destino, e o Entregador aguarda no local.|11. O Sistema avisa ao Cliente que o entregador chegou ao destino, e envia um código de confirmação para o Cliente e para o Entregador.|
|12.Após o Cliente Chegar no local, o Entregador confirma a identidade do Cliente através do código de confirmação enviado para ambos, e o Entregador Finaliza a entrega|13. O Sistema Finaliza o pedido, e libera o Entregador desta Entrega.|


# Fluxo Alternativo - 8 Ocorre atraso no tempo da Entrega.
| Ações do Ator | Ações do Sistema |
|:---|:---|
|No Passo 8:- O Entregador relata que o pedido vai atrasar devido a um imprevisto|9.1 O Sistema atualiza o tempo de chegada e informa ao Cliente que ocorreu um imprevisto.|
|No Passo 8:- O Cliente decide cancelar a entrega durante o trajeto.|9.1 O Sistema informa ao entregador que o pedido foi cancelado, e que o mesmo não vai poder continuar o trajeto.|

# Fluxo Alternativo - 12 Ocorre atraso no tempo da Entrega.
| Ações do Ator | Ações do Sistema |
|:---|:---|
|No Passo 12:- O Entregador verifica que o Cliente não se encontra|13.1 O Sistema avisa o Cliente que o Entregador está esperando, se nenhuma resposta ou uma resposta negativa for recebida, ou seja que o Cliente se encontra ausente portanto não vai conseguir receber o pedido, o pedido é retornado a pizzaria.|
|No Passo 12:- O Entregador verifica que o Cliente não se encontra|13.1 O Sistema avisa o Cliente que o Entregador está esperando, se uma resposta positiva for recebida, ou seja que o Cliente vai ser capaz de receber o pedido, o Entregador aguarda o Cliente.|


# Fluxo de Exceção: Passo 8  - O Entregador sofre algum acidente no caminho
| Ações do Ator | Ações do Sistema |
| :--- | :--- |
||8. O Sistema informa ao cliente do acontecido, e o mesmo receberá atualizações do ocorrido.|
||8.1 Em casos mais graves, o Sistema vai reembolsar o Cliente caso ele tenha pagado.|

# Diagrama de Sequência  
![image](https://user-images.githubusercontent.com/83624858/203448960-15e27827-a75e-41a1-ac1e-ddd20728b76b.png)



![image](https://user-images.githubusercontent.com/83624858/201806299-9d113129-2f7e-4871-bdb1-8f51c6133a7f.png)![image](https://user-images.githubusercontent.com/83624858/201806387-08f14840-f774-4a2f-8eb8-385e3d4c3d89.png)

# Diagrama de Classe de Projeto
![image](https://user-images.githubusercontent.com/83624858/202066596-f38bbfe8-afdc-47c6-b2be-c2e49e43ddfe.png)


# Interface -Passo 2: Sistema Informa que o Pedido foi finalizado
![image](https://user-images.githubusercontent.com/83624858/200965390-7665d2bd-8c0b-487c-95a2-3214fe19347f.png)

# Interface -Passo 5, Passo 7 e Passo 9: Sistema Atualiza o Tempo de Chegada e a Distancia
![image](https://user-images.githubusercontent.com/83624858/193376064-21c26574-eb2b-4792-baaf-6c94bf579057.png)

# Interface -Passo 11: Entregador Chegou no Destino
![image](https://user-images.githubusercontent.com/83624858/203167738-54af8c04-b052-4f1e-9427-e5c127bdbfe7.png)

# Interface -Passo 13: Pedido Finalizado
![image](https://user-images.githubusercontent.com/83624858/200967043-f0f70ad5-50c5-4840-9a32-b44378a80065.png)

