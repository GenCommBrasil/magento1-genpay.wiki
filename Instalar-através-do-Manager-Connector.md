**ATENÇÃO!** "_Recomenda-se que seja feito o backup da sua loja Magento antes de realizar qualquer instalação ou atualização de módulos._"


1. Caso você utilize a compilação do Magento, desative-a e limpe-a: Sistema → Ferramentas → Compilação; 
   + [Saiba Mais Sobre compilação Magento](https://www.comunidademagento.com.br/compilacao-no-magento-como-funciona-e-porque-usar/)

2. [Clique aqui](https://github.com/RakutenBrasil/magento1-rakuten-pay/releases/latest) e baixe a última versão do módulo Rakuten Connector
    + _Neste exemplo, iremos utilizar o arquivo com a extensão "**.tgz**"_

3. Na área administrativa do seu Magento, acesse na barra de menu em "**_Sistema/System → Magento Connect → Magento Connect Manager_**"

4. **Caso seja uma reinstalação ou atualização**, desinstale o módulo Rakuten Pay antes de prosseguir ou poderão ocorrer erros

5. Faça o upload do plugin através do _Magento Connect_ Manager usando a opção de "_Direct package file upload_", informando o arquivo compactado do módulo que foi baixado anteriormente.
   ![Direct Package File Upload](https://suporte.rakutenpay.com.br/hc/article_attachments/360008210631/m1.png)

6. Caso utilize a compilação, volte para a área administrativa do Magento, ative-a e execute-a novamente

7. Ao finalizar o processo o módulo do Rakuten Connector estará instalado. Pode-se confirmar se a instalação foi bem sucedida ao observar o novo item no menu administrativo “Rakuten Connector”, como pode ser observado na figura a seguir.
![RakutenConnector](https://suporte.rakutenpay.com.br/hc/article_attachments/360012829951/Rakuten_Connector.png)
-------------------------------------------
### Observações

Alguns passos adicionais podem ser tomados caso o plugin tenha sido instalado com sucesso mas o item no menu administrativo não se torne disponível:

* Deslogar e logar novamente no painel administrativo, para que as dependências possam ser corretamente atualizadas;

* Fazer a limpeza de cache através do menu _**System → Cache Management**_ e selecionando a ação de “_refresh_” nos módulos inválidos

* Fazer a atualização de índices através do menu em _**System → Index Management**_ e selecionando a ação de “_refresh_” nos índices inválidos

--------------------------------------------

Processo de configuração -> [Acesse aqui]()