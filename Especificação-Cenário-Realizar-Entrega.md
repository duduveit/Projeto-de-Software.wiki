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
|1. O Entregador recolhe o pedido finalizado, e o armazena no veiculo, que será para a entrega.| 2. O Sistema informa que o pedido já foi finalizado para o Cliente  
||3. O Sistema procura menor rota entre a franquia e o local de entrega, e informa para o Entregador o caminho.| 
||4. O Sistema informa ao Entregador as informações necessárias como: Endereço, nome do Cliente, quais foram os itens pedido, e se será necessário troco ou uma maquina de cartão.|
|5. O Entregador informa o Sistema que vai iniciar o trajeto.| 6. O Sistema informa o Cliente que o Entregador está a caminho.|
|7. O Entregador inicia o trajeto entre a franquia e o local de entrega.| 8. O Sistema informa para o Cliente e ao Entregador, o tempo aproximado do trajeto e a distancia do Entregador até a chegada do Entregador no local de entrega.|
|9. O Entregador dirige da franquia até o local de entrega pela rota calculada.|10. O Sistema atualiza as informações de tempo de chegada e distancia entre o entregador e o local de entrega, conforme o entregador se dirige até o local de entrega|
|11. O Entregador avisa ao Cliente e ao Sistema, que ele já chegou ao destino, e o entregador aguarda no local.|12. O Sistema avisa ao Cliente que o entregador chegou ao destino.|
|13. O Entregador verifica as informações repassadas anteriormente, para verificar a veracidade do Cliente, e o Cliente confirma as informações passadas para ele pelo Entregador, e o Cliente realiza o pagamento.|14. O Sistema verifica se o pagamento foi realizado com sucesso.  |
|15. O Entregador passa ao cliente o pedido de acordo com os itens selecionados Anteriormente|16. O Sistema espera por informações extras|
|17. O Entregador informa informações extras e que o pedido foi finalizado para o Sistema.|18. O Sistema Finaliza o pedido.|


# Fluxo Alternativo – Passo 1 - Cliente decide mudar o destino da entrega.
| Ações do Ator | Ações do Sistema |
|:---|:---|
|No Passo 7:- O Entregador relata que o pedido vai atrasar devido a um imprevisto|8.1 O Sistema atualiza o tempo de chegada e informa ao Cliente que ocorreu um imprevisto.|
|No Passo 7:- O Cliente decide cancelar a entrega durante o trajeto.|8.1 O Sistema informa ao entregador que o pedido foi cancelado, e que o mesmo não vai poder continuar o trajeto.|
|No Passo 14:- Cliente decide entregar uma gorjeta.| 15. 1 O Sistema deve ser informado que foi recebido gorjeta.|

# Fluxo de Exceção: Passo 7  - O Entregador sofre algum acidente no caminho
| Ações do Ator | Ações do Sistema |
| :--- | :--- |
||8. O Sistema informa ao cliente do acontecido, e o mesmo receberá atualizações do ocorrido.|
||8.1 Em casos mais graves, o Sistema vai reembolsar o Cliente caso ele tenha pagado.|


# Interface - Realizar Entrega
![image](https://user-images.githubusercontent.com/83624858/193376064-21c26574-eb2b-4792-baaf-6c94bf579057.png)

