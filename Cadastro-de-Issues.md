O cadastro de _issues_ tem como objetivo deixar claro à equipe de desenvolvimento problemas e _bugs_ encontrados durante os testes e em produção. Dessa forma, o cadastro de _issues_ deve seguir o modelo seguinte:

***

## [Funcionalidade] Breve descrição da issue
### Problema: 

Descrição e contexto do problema encontrado. 
### Passos para reprodução: 

Descrição dos passos para reproduzir o problema encontrado. Aqui deve ser descrito as telas acessadas, botões utilizados e valores de campo. 
### Resultado obtido: 

Descrição do que foi obtido ao reproduzir o bug. Aqui deve ser incluídos (se possível) prints da tela com o resultado obtido.
### Resultado esperado: 

Descrição do resultado que era esperado após a reprodução dos passos descritos anteriormente. Aqui pode ser incluído telas de protótipo para ajudar na visualização do esperado.


***

Além disso, as _issues_ também devem ser marcadas com labels que indicam a criticidade dos _bugs_ encontrados. A classificação de um _bug_ em relação à sua criticidade se dá seguinte maneira:

|Criticidade|Descrição|
|---|---|
|Critical|Problemas que tornam a aplicação inutilizável; Vunerabilidades de segurança; Corrupção ou perda de dados|
|Major|Problemas que impedem o uso normal da aplicação; Problemas que tornam uma funcionalidade específica inutilizável|
|Normal|Problemas com impacto isolado no sistema; Problemas que o usuário consegue executar a tarefa de forma alternativa|
|Minor|Problemas que não impedem o uso normal do sistema; Geralmente associados à problemas visuais que não impedem o uso da funcionalidade|

A prioridade de resolução do _bug_ se dá de acordo com sua criticidadade. 