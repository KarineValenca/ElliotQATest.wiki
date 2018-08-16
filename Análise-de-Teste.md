_**TEXTO INFORMANDO QUE NÃO É ADEQUADO TESTAR TUDO SEMPRE**_

De acordo com o incremento de software entregue, deve ser realizado o procedimento de teste adequado. Como não é viável testar tudo sempre que um incremento for entregue, deve haver uma boa estratégia de teste para garantir a qualidade do produto entregue, dentro do tempo e do prazo adequado.

Baseado no [Semantic Versioning](https://semver.org/) podemos considerar 3 tipos de incremento de software (major, minor e patch). Para cada tipo de incremento, um conjunto de testes deve ser realizado. A seguir é apresentado os tipos de incremento, com sua descrição e qual é o conjunto de testes esperado para cada incremento.

|Tipo de incremento|Descrição|Conjunto de testes|
|---|---|---|
|Major|Alterações de API incopatíveis|Regression testing|
|Minor|Adição de funcionalidade|Smoke testing e Sanity Testing|
|Patch|Correções de bugs|Smoke testing e Sanity Testing|

* Regression testing:
* Smoke testing:
* Sanity testing:

**Além disso, sempre que uma release for entregue, deve ser realizado o teste de regressão.**

**Incluir texto falando da necessidade de um ambiente de QA onde versões instáveis do código serão geradas** 

_Todos os problemas e melhorias encontrados durante os testes devem ser registrados. Porém, a resolução de problemas mais simples, que não afetam o uso da funcionalidade (como bugs:minor e melhorias) devem ser discutidas com a equipe de desenvolvimento e a equipe negocial, de forma avaliar se o item deve ser resolvido imediatamente ou ser incluído em entregas futuras._ **Melhorar o texto**