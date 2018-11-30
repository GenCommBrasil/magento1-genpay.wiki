# Rakuten Connector

**Aviso!** - "_Antes de iniciar a configuração do plugin é necessário estar em posse das credenciais de acesso para o ambiente Rakuten Pay. Estas credenciais podem ser obtidas entrando em contato com o suporte da Rakuten._"

> As credenciais de acesso que serão fornecidas são **API KEY** e **SIGNATURE KEY**.  Somente esta chaves possibilitaram/permitiram os envios de transações de pagamento de forma segura para o ambiente Rakuten Pay.


## Apresentação

O Rakuten Pay possui dois ambientes distintos:
+ **Sandbox**: Utilizado para testes internos, onde as transações realizadas não terá de fato nenhum significado financeiro real. Lembre de ativar o ambiente de Sandbox, apenas no ambientes internos de homologação da sua loja, pois do contrário, se o ambiente de produção for ativado/configurado em modo Sandbox, os meios de pagamento do Rakuten Pay poderão ser utilizados por clientes reais do seu site.

+ **Produção**: As transações criadas neste ambiente são validas financeiramente. Logo, é recomendado ativar o módulo neste ambiente, somente após testá-lo integrado ao seu sistema. Assim, poderemos evitar conflitos que possam ocorrer entre outros módulos/plugins que já foram instalado anteriormente em sua loja. ; se ativo em ambiente de produção em modo sandbox, os meios de pagamento do Rakuten Pay poderão ser utilizados por clientes reais do sistema.

-------------------------------------

![Painel Principal](https://suporte.rakutenpay.com.br/hc/article_attachments/360008210671/m3.png)

##### Legenda

 * **Ambiente**: Selecione “_Sandbox_” para testes ou “_Produção_” para o sistema em produção;
 * **CNPJ**: Documento (document) cadastrado na Rakuten;
 * **API key**: Chave de API informada pelo suporte Rakuten;
 * **Signature key**: Chave que será utilizada para assinatura de todos os _requests_ enviados para a Rakuten;
 * **E-mail**: E-mail da loja cadastrado na Rakuten;
 * **Ativar Log**: "Sim/Não"  - Recomendado deixar ativo;
 * **Arquivo**: Caminho do arquivo de Logs. Recomenda-se deixar em branco para que o caminho padrão seja utilizado;
 * **Download**: É possível fazer o download do arquivo de logs para debug de problemas com o plugin.

##### Formas de Pagamento

###### Cartão de crédito
  * **Ativo/Inativo**: Opção para habilita/desabilita essa forma de pagamento no checkout
  * **Nome de exibição**: Texto que será exibido no Checkout e em compras que utilizares este meio de pagamento
  * **Listar parcelamento**: Opção que habilita/desabilita a exibição de uma tabela com os parcelamentos possíveis para um 
    produto direto na tela de detalhes de produto.
  * **Valor mínimo de parcela**: Valor mínimo sobre o qual o cálculo de parcelas será realizado

   ![CheckoutCreditCard](https://suporte.rakutenpay.com.br/hc/article_attachments/360008169152/m4.png)

###### Boleto
  * **Ativo/Inativo**: Opção para habilita/desabilita essa forma de pagamento no checkout
  * **Nome de exibição**: Texto que será exibido no Checkout e em compras que utilizares este meio de pagamento
  * **Dias até o vencimento do boleto**: Define a data de vencimento do boleto a partir da data de geração


-------------------------------------

## Campos Obrigatórios

  "_Além das configurações no menu específico do plugin, é necessário alterar algumas configurações internas direto no Admin do seu site Magento_." 

 * **Name and Address Options**:
    No menu acesse _**System → Customers → Customer Configuration → Name and Address Options**_ 

    [Imagem]

    Nesta tela, deveremos marcar a opção "_Show Date of Birth_" com o valor igual a  “_**Required**_”.