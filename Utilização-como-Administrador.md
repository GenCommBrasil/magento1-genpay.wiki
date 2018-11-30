# Tela de detalhes de venda

Na tela de detalhes de venda é possível verificar informações relacionadas ao tipo de pagamento Rakuten Pay utilizado. O plugin utiliza alguns estados específicos de pedido para fazer o gerenciamento corretamente e, portanto, recomenda-se não fazer a mudança de estado de pedido através desta tela para evitar transtornos.

Os boletos de pedidos por boleto bancário poderão ser abertos através desta tela:

![img01](https://suporte.rakutenpay.com.br/hc/article_attachments/360008210611/m9.png)


# Estornos de pedido

Como administrador, a principal função que poderá ser utilizada será a de estornos de pedido, que pode ser acessada utilizando o menu _**Rakuten Connector > Estorno**_.

* Para iniciar o estorno, primeiramente deve-se pesquisar os pedidos passíveis de estorno, utilizando o botão pesquisar. Podem ser estornados pedidos que já foram pagos ou estão parcialmente estornados.

![img02](https://suporte.rakutenpay.com.br/hc/article_attachments/360008169132/m10.png)


Ao usar a opção estornar um popup será exibido informando que a ação de estorno é **irreversível**. No caso de estornos de boleto devem ser informados além do valor do estorno e do seu motivo os dados bancários para o depósito do dinheiro para o consumidor.

* Há dois tipos de estornos "**Estorno Parcial** e o **Estorno Total**"
  * Quando aplicado um estorno do tipo Total, o pedido será cancelado assim que o estorno for realizado.
  * Quando aplicado um estorno parciail, o pedido não será cancelado e novos estornos poderão ser realizados sobre o mesmo pedido (_Até o limite do valor pago pelo cliente_)