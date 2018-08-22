A escrita dos casos de teste utilizou a técnica BDD (_Behavior Driven Development_). Para cada feature do sistema, um conjunto de cenários de teste foram escritos. A ferramenta Calaba.sh foi utilizada para fazer a escrita dos casos de teste e também da automatização desses casos de teste. 

**Outras considerações:**
* O caso de teste "Depositar dinheiro na Elliot" engloba apenas a geração de um boleto com o valor selecionado, uma vez que o processo de pagamento do boleto deve ser externo à Elliot.

* O caso de teste "Depositar bitcoin via QR Code" engloba apenas a geração do QR Code com o valor selecionado, uma vez que o processo de depósito de bitcoin pela leitura do QR Code deve ser externo à Elliot.