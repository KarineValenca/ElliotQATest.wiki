A escrita dos casos de teste utilizou a técnica BDD (_Behavior Driven Development_). Para cada feature do sistema, um conjunto de cenários de teste foram escritos. A ferramenta Calaba.sh foi utilizada para fazer a escrita dos casos de teste e também da automatização desses casos de teste.

Os links a seguir apresentam os casos de teste para cada uma das funcionalidades da Elliot:
* [Fazer login](https://github.com/KarineValenca/ElliotQATest/blob/master/features/login.feature)

* [Fazer logout](https://github.com/KarineValenca/ElliotQATest/blob/master/features/logout.feature)

* [Alterar informações cadastrais](https://github.com/KarineValenca/ElliotQATest/blob/master/features/change_registration_information.feature)

* [Alterar senha](https://github.com/KarineValenca/ElliotQATest/blob/master/features/change_password.feature)

* [Enviar feedback](https://github.com/KarineValenca/ElliotQATest/blob/master/features/send_feedback.feature)

* [Comprar Bitcoins](https://github.com/KarineValenca/ElliotQATest/blob/master/features/buy_bitcoin.feature)

* [Vender Bitcoins](https://github.com/KarineValenca/ElliotQATest/blob/master/features/sell_bitcoin.feature)

* [Depositar dinheiro na conta Elliot](https://github.com/KarineValenca/ElliotQATest/blob/master/features/cash_deposit_into_elliot.feature)

* [Visualizar grafico de Bitcoins](https://github.com/KarineValenca/ElliotQATest/blob/master/features/bitcoin_chart.feature)

* [Depositar Bitcoins via QR Code](https://github.com/KarineValenca/ElliotQATest/blob/master/features/bitcoin_deposit.feature)

**Outras considerações:**
* Os casos de teste foram escritos em inglês.

* O caso de teste "Depositar dinheiro na Elliot" engloba apenas a geração de um boleto com o valor selecionado, uma vez que o processo de pagamento do boleto deve ser externo à Elliot.

* O caso de teste "Depositar bitcoin via QR Code" engloba apenas a geração do QR Code com o valor selecionado, uma vez que o processo de depósito de bitcoin pela leitura do QR Code deve ser externo à Elliot.