![](https://raw.githubusercontent.com/ThePlano/Projeto-CC5511---ENGENHARIA-DE-SOFTWARE/db8fa041c5427380f2a502425894bfcfc47157f3/modelo-dominio.png)






| Classe                                      | Descrição                                                                                                              |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Prestador de Serviço** <br>| A classe Prestador de Serviço é responsável por armazenar os dados, nome, genero, disponibilidade e localização. O prestador de serviço realiza o login, recebe um contrato e o faturamento.|
|**Cliente** <br>| A classe Cliente é responsável por armazenar os dados, nome, idade, gênero, deficiência e localização. O cliente realiza o login, o contrato e a avaliação.|
|**Contrato** <br>| A classe Contrato é responsável por armazenar o código de serviço, a proposta, a data e o valor do serviço. O contrato é realizado pelo cliente, é direcionado para o prestador de serviço, nele contém o resumo que gera pagamento.|
|**Resumo** <br>| A classe resumo é responsável por guardar o serviço e o valor. O resumo é derivado do contrato e gera o pagamento. |                                                   |
| **Pagamento** |A classe Pagamento é responsável por armazenar os dados do cartão e a nota fiscal. O pagamento está contido no contrato e gera a avaliação e o faturamento. |
| **Avaliação**<br> | A classe Avaliação é responsável por armazenar o cliente, o prestador de serviço, a opinião e a data. A avaliação é gerada após o pagamento, é realizada pelo cliente e disponibiliza o faturamento.|    
| **Faturamento**<br> | A classe Faturamento é responsável por armazenar a avaliação que foi realizada pelo cliente, a data e o valor total dos serviços.|      
| **Empresa**<br> | A classe Empresa é responsável por armazenar o CNPJ da empresa e os dados da conta bancária para receber o faturamento.|   
| **Login**<br> | A classe Login é responsável por armazenar o email e a senha no qual são acessados pelos clientes e pelos prestadores de serviço.|   