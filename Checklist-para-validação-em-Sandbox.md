# Extensões

### Magento 1

1. Após ter instalado a versão mais recente do módulo/extensão _Rakuten Connector_ na seguindo os guias de instalação para  [Magento 1](https://github.com/luizhfs94/magento1-rakuten-pay/wiki/Instalar-atrav%C3%A9s-do-Manager-Connector)
   * Escolha o ambiente Sandbox
   * Preencha os [campos](https://github.com/luizhfs94/magento1-rakuten-pay/wiki/Configurar-Rakuten-Connector#legenda) obrigatórios
   * Insira as credenciais enviadas pelo nosso time (**API KEY ** e **SIGNATURE KEY**)

1. Faça uma compra com **cartão de crédito** com as seguintes informações:
   * **Valor inteiro**, exemplo: R$ 100,00
   * **Número do Cartão**: 4111 1111 1111 1111
   * **Nome**: Qualquer nome
   * **CPF**: 123.456.789-09
   * **Data de validade/vencimento**: Qualquer data, posterior ao dia atual
   * **CVV**: 123

1. Faça um estorno na seção administrativa da plataforma, de acordo com os guias para as [plataformas](https://github.com/luizhfs94/magento1-rakuten-pay/wiki#4-guia-de-utiliza%C3%A7%C3%A3o)

1. Faça uma nova transação utilizando a forma de pagamento em **boleto bancário**

-----------------------------------------------------------

1. Acesse o Dashboard do Rakuten Pay e veja o histórico de transações.

1. Ao completar estes passos a Loja estará apta à oferecer o Rakuten Pay como meio de pagamento direto no ambiente de Produção. 
   Siga os seguinte procedimento:
   * **Crie um chamado no [suporte da Rakuten Pay](https://suporte.rakutenpay.com.br/hc/pt-br)** ("_caso não saiba a senha siga o procedimento de recuperação da senha_").
   * **Insira no assunto**: Habilitação do Rakuten Pay em Produção.
   * **Insira na descrição**: "Solicito a habilitação do Rakuten Pay em produção."