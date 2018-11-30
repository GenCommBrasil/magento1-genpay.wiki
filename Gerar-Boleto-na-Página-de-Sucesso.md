# Botão de Gerar Boleto na Página de Sucesso

A página de sucesso do Rakuten Pay usa a mesma pagina de _Default_ disponível na plataforma do Magento.

Entretanto, caso você não estiver utilizando essa pagina  _default_ do Magento e quiser utilizar o Botão para imprimir o boleto, basta  que seja implementado a linha abaixo na chamado do seu _XML_.

`<block type="page/html" name="direct" template="rakuten/rakutenpay/direct/success.phtml"/>`



* Referêncie a linha acima, logo abaixo da linha em que você faz a chamada do seu "**_success_**" personalizado. Desta forma, o botão será implementado "automaticamente".

Exemplo de implementação no XML

![Exemplo01](https://suporte.rakutenpay.com.br/hc/article_attachments/360009906372/Screen_Shot_2018-08-24_at_17.33.28.png)