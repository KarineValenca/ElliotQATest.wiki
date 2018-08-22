## Conjunto de testes por incremento

De acordo com o incremento de software entregue, deve ser realizado o procedimento de teste adequado. Como não é viável testar tudo sempre que um incremento for entregue, deve haver uma boa estratégia de teste para garantir a qualidade do produto entregue, dentro do tempo estimado.

Baseado no [Semantic Versioning](https://semver.org/) podemos considerar 3 tipos de incremento de software (major, minor e patch). Para cada tipo de incremento, um conjunto de testes deve ser realizado. A seguir é apresentado os tipos de incremento, com sua descrição e qual é o conjunto de testes que deve ser executado para cada incremento.

|Tipo de incremento|Descrição|Conjunto de testes|
|---|---|---|
|Major|Alterações de API incompatíveis|Regression testing|
|Minor|Adição de funcionalidade|Smoke testing e Sanity Testing|
|Patch|Correções de bugs|Smoke testing e Sanity Testing|

Descrição de cada tipo de teste:
* Regression testing: Teste usado para garantir o funcionamento correto de todo o sistema.
* Smoke testing: Teste que garante que as principais funcionalidades do sistema estão funcionando adequadamente. Os casos de teste incluídos como smoke test, no aplicativo da Elliot, são: Login/logout, Compra e venda de bitcoins, depósito de dinheiro na conta Elliot, depósito de bitcoins via QRCode.
* Sanity testing: Teste utilizado para garantir que uma funcionalidade específica tem o funcionamento esperado. Sempre que uma funcionalidade nova ou uma correção de bug for feita, a execução desse tipo de teste vai permitir a verificação do funcionamento correto da funcionalidade. A execução desse teste pode cobrir mais de uma funcionalidade por vez. 

Desta forma, sempre que uma grande mudança for realizada no sistema, como por exemplo, uma mudança de arquitetura, deve ser feito o teste de regressão. Além disso, o teste de regressão também deve ser feito sempre antes de uma release ser entregue, para garantir que a junção das funcionalidade implementadas na release não estão afetando uma às outras. O smoke testing e o sanity testing serão feitos na correção de bugs e na implementação de novas funcionalidades, permitindo assim assegurar o funcionamento correto da funcionalidade alterada e o funcionamentos das principais funcionalidades do sistema.

## Reporte e correção dos problemas
_Todos os problemas e melhorias encontrados durante os testes devem ser registrados. Porém, a resolução de problemas mais simples, que não afetam o uso da funcionalidade (como bugs:minor e melhorias) devem ser discutidas com a equipe de desenvolvimento e a equipe negocial, de forma avaliar se o item deve ser resolvido imediatamente ou ser incluído em entregas futuras._ **Melhorar o texto**

## Ambiente de testes
Para a melhor execução dos testes, é interessante a criação de um ambiente de testes. Nesse ambiente, será feito o _deploy_ das funcionalidades a serem testadas. Esse ambiente, deve ter características semelhantes ao ambiente de produção, de forma a prevenir que erros não identificados no ambiente de testes apareçam no ambiente de produção.

Esse ambiente também deve ser separado do ambiente de desenvolvimento, uma vez que a massa de dados utilizados pelos desenvolvedores durante a implementação, pode interferir na execução dos testes. Além disso, no ambiente de desenvolvimento, funcionalidades "quebradas" são constantemente incluídas, o que pode atrapalhar no processo de teste.  Outro fator importante para o ambiente de teste, é que os dados inseridos nele possam ser excluídos a qualquer momento 
e que seja um ambiente passível de erros, ou seja, esse ambiente não deve ser utilizado para demonstrações do sistema. 

### Organização de _branchs_:
 ** aqui fazer um desenho do processo de teste, testar na própria branch e então mergear no branch qa, no final da release testar toda o branch de qa e entao liberar a release.

Para auxiliar no processo de teste e agilizar a entrega das releases, é interessante que haja uma organização apropriada de _branchs_. 

_ colocar imagem do fluxo de branchs aqui_

Master contém a versão estável do sistema que está em produção