# Metodologia

## Introdução
Como vemos na disciplina de Engenharia de Software, é necessário criar uma gerência de configuração, já que estamos preocupados em entregar o software correto e com as modificações corretas.

Como vamos seguir as normas da [MPS.BR](http://www.softex.br/wp-content/uploads/2013/07/MPS.BR_Guia_Geral_Software_2012-c-ISBN-1.pdf), a gerência de configuração (GCO) corresponde aos resultados de atributos de processo (RAP) 2 (Existe uma política organizacional estabelecida e mantida para o processo), 3 (A execução do processo é planejada) e 4 ( A execução do processo é monitorada e ajustes são realizados).

A Gerência de configuração está preocupada com as políticas, os procedimentos e as ferramentas utilizadas para gerenciar as mudanças de um software. Controle de mudanças (Change Management): monitorar as mudanças no software por consumidores ou desenvolvedores e avaliar se serão implementadas, levando em consideração custo e impacto;

Controle de versão (Version Management): monitorar as mudanças dos componentes do software e assegurar que essas não interfiram no funcionamento de outros componentes;

Construção do Sistema (System Building) : processo de criação do executável do sistema;

Gestão de Releases (Release management): processo preparar o software para entrega ao usuário final.

![](https://camo.githubusercontent.com/d57396419d6ee28dc889b72950f38a3f5115ea60/68747470733a2f2f6575732d7777772e737761792d63646e2e636f6d2f732f75574e625737445861416656634379662f696d616765732f6c43636a6b7054795050797271323f7175616c6974793d36393126616c6c6f77416e696d6174696f6e3d74727565)

Atualmente para versionar o código e armazenar a codificação dos projetos estamos utilizando o GitHub. E uma política para o gerenciamento dos repositórios é necessária. E é isto que este documento define, uma política de trabalho para desenvolvimento, versionamento e administração dos repositórios utilizando o github. Logo, neste documento serão tratados assuntos como: que branches criar, quando criar, como interagir entre as branches, qual mesclar e quando, dentre outras coisas.

Optamos por utilizar o Git pois ele é um sistema relativamente simples e pouco custoso de usar e para códigos open source ele é gratuito. Consideramos o git também uma das melhores ferramentas do modelo, pois ele mudou a forma dos desenvolvedores mesclarem e ramificarem seu código. Que são consideradas uma das peças fundamentais do seu diário de fluxo de trabalho.

Como consequência da sua simplicidade e natureza repetitiva, ramificação e mesclagem já não são algo a temer, e essas ferramentas de controle de versão servem justamente para ajudar na ramificação/mesclagem mais do que qualquer outra coisa, e não para atrapalhar este processo.

Para entender melhor os conceitos utilizamos como base o material contido em:[ Política de Versionamento com o Git - LEDS.](https://docs.google.com/document/d/1pK-mHVPaQ5UowujS13bHBMRMVQ0ydXvl1aH7N_c5hm8/pub#h.vuatyddmwmq1)

## Sobre o git
Se você é novo usando o [site do git](https://git-scm.com/), ou precisa de mais informações sobre a forma como o git funciona, você pode ir ao site do git para buscar informação, bem como buscar por downloads, e ver a documentação.

## Dinâmicas de trabalho
Para definir uma política de versionamento, precisamos conhecer quais são as formas usuais de se trabalhar com o git. Para ter ideia, a seguir está um pequeno resumo de algumas das dinâmicas.

### Centralizado
Aqui, a equipe centraliza todo o seu trabalho em um único repositório e em um único branch desse repositório (master). É bom para equipes que estão iniciando com o uso do git ou nunca usaram um versionador antes. Porém é muito simples e limitada.

### Branch de funcionalidade
 Aperfeiçoa um pouco a dinâmica centralizada acrescentando flexibilidade. Nessa dinâmica, há o branch principal (master) que detém a estória oficial do projeto. Quando uma nova funcionalidade for iniciada, uma nova branch deve ser criada na ponta de master.

Assim, as pessoas que vão trabalhar nessa funcionalidade, poderão trabalhar independentemente dos outros, e sem se preocupar em atrapalhar o funcionamento do projeto principal. Essa dinâmica pode ser utilizada junto com a dinâmica de Pull Request para que haja maior controle do repositório.

### Gitflow
O Gitflow define um modelo voltado para as releases do projeto. Ele se baseia no trabalho de Vincent Driessen originalmente postado no seu blog, porém com algumas modificações por parte da Atlassian. Enquanto ele é um pouco mais complicado que a dinâmica de Branches de Funcionalidade, ele é bom para gerenciar grandes projetos.

Nessa dinâmica, há categorias especias para cada branch. Essas categorias de branch tem significados especiais e, apenas para enumerar aqui, elas são: branch principal (master), branch de desenvolvimento, branches de releases, de funcionalidades e de reparos. Como é possível notar, essas novas branches adicionam uma certa complexidade. E por isso é normalmente usada com equipes mais experientes e projetos mais robustos.

### Fork
Nessa dinâmica, ao invés de todo o código do projeto estar centralizado em um único repositório, cada contribuidor tem o seu repositório. Sendo que existe um repositório oficial que está em posse dos mantenedores oficiais do projeto. Essa dinâmica combina muito com projetos open source, pois enquanto mantém o controle da versão oficial é possível aceitar contribuições de várias partes.

### Pull request
Esse workflow existe para ser combinado com alguns dos outros já citados. Ele apenas especifica que novas contribuições podem (ou talvez devam) ser integradas ao projeto usando pull requests. Por exemplo, João criou uma branch, no repositório de seu projeto, para desenvolver uma nova funcionalidade. Ao terminar a funcionalidade, ele criará uma pull request solicitando que as suas mudanças sejam revistas e então integradas ao projeto oficial quando forem aceitas.

As pull request também são um ótimo meio de discutir sobre o código, já que referenciam mudanças específicas no projeto. A equipe pode então discutir a contribuição de João e, se necessário, fazer mudanças ao código. E somente quando tudo estiver correto, a pull request será aceita, sendo feito, então, um merge da branch de João à branch master.

## Política de trabalho
Após uma introdução apresentando alguns conceitos e motivos, vamos de cabeça para o modelo de desenvolvimento. O modelo que eu vou apresentar aqui nada mais é do que um conjunto de procedimentos que cada membro da equipe tem que seguir a fim de chegar a um processo de desenvolvimento de software gerenciado. Ele é completamente baseado no [Successful git branching model](https://nvie.com/posts/a-successful-git-branching-model/) e usa do conceito de GitFlow citado acma, nós gostamos bastante da separação e simplicidade como ele é explicado/funciona, por tanto tentaremos segui-lo da melhor forma.

### Descentralizado, mas centralizado
Na configuração de repositório que usamos e que funciona bem com este modelo de ramificação, existe apenas um repositório "verdadeiramente" central. Note que este repositório é considerado o único central (desde Git é um DVCS, não existe tal coisa como um repositório central, a nível técnico). Vamos nos referir a este repositório como origin, uma vez que este nome é familiar a todos os utilizadores do Git.

![](https://camo.githubusercontent.com/2887061898fcefeee0334c96d810916f1e7a0201/687474703a2f2f6e7669652e636f6d2f696d672f63656e74722d646563656e74724032782e706e67)

** Os principais ramos**
No núcleo, o modelo de desenvolvimento é muito inspirado por modelos existentes lá fora. O repositório central detém dois ramos principais, com uma vida útil infinita:

* master
* development
O branch master na origin deve ser familiar para cada usuário Git. Paralelo ao branch master, existe chamado outro ramo development.

![](https://camo.githubusercontent.com/87b4f89d95b80c277dffea52afc37a0a1d9e5a59/687474703a2f2f6e7669652e636f6d2f696d672f6d61696e2d6272616e636865734032782e706e67)

Consideramos o origin/master o principal ramo onde o código fonte de HEAD sempre reflete um estado pronto de produção.

Consideramos origin/development a ser o principal ramo onde o código fonte de HEAD sempre reflete um estado com as mudanças de desenvolvimento mais recente entregues para o próximo lançamento. Alguns chamariam isso de "ramificação de integração".

Quando o código-fonte no development chega a um ponto estável e está pronto para ser lançado, todas as alterações devem ser mescladas de volta para o master e de alguma forma, em seguida, marcado com um número de versão. Como isto é feito em detalhe será discutido mais adiante.

Portanto, cada vez que as alterações são mescladas de volta para o master, esta é uma nova versão de produção por definição. Nós tendemos a ser muito rigorosos com isso, de modo que, travamos o branch master para qualquer commit, sendo necessário pull request, seguido da aprovação de grande maioria dos membros da equipe e também de sucesso nos aplicativos de integração continua. Optamos por isso para buscar evitar rollback no master.

**Ramos de apoio**

Ao lado dos principais branchs master e development, o nosso modelo de desenvolvimento utiliza uma variedade de ramos de apoio para auxiliar o desenvolvimento paralelo entre os membros da equipe, facilitar o rastreamento de recursos, preparar-se para versões de produção e para auxiliar na resolução rápida de problemas de produção. Ao contrário dos principais ramos, estes ramos sempre tem um tempo de vida limitado, uma vez que eles serão removidos eventualmente.

Os diferentes tipos de ramos que podem ser utilizados são:

ramos de funcionalidade ramos de lançamento ramos de correção

Cada um desses ramos têm um propósito específico e estão vinculados a regras estritas sobre de quais branchs eles podem se originar e quais branchs devem ser os seus destinos de mesclagem. De nenhuma maneira estes ramos são "especiais" do ponto de vista técnico. Os tipos de branchs são classificados pela forma como usa-los. Eles normalmente seguem o plano de curso dos branchs mais velhos do Git.

** Ramos de funcionalidade**

Podem se ramificar a partir de:

_development_

Devem mesclar de volta para:

_development_

Branch - convenção de nomenclatura:
qualquer coisa, exceto master, development, release-, ou hotfix-

Ramos de funcionalidade (ou às vezes chamados de ramos tópico) são usados para desenvolver novas funcionalidades para o próximo lançamento ou para um lançamento num futuro distante. Ao iniciar o desenvolvimento de um recurso, a versão alvo em que esse recurso será incorporado pode muito bem ser desconhecida nesse ponto. A essência de um ramo de recurso é que ele existe enquanto o recurso está em desenvolvimento, mas acabará por ser mesclada de volta para development(para adicionar definitivamente o novo recurso para o lançamento) ou descartado (no caso de uma experiência decepcionante).

![](https://camo.githubusercontent.com/a654a19c8732ce0d2acd0682178749389ad2108c/687474703a2f2f6e7669652e636f6d2f696d672f66624032782e706e67)

**Ramos de Lançamento**

Podem se ramificar a partir de:

_development_

Devem mesclar de volta para:

_development e master_

Branch - convenção de nomenclatura:
release-*

Ramos de lançamento apoiam a preparação de uma nova versão de produção. Eles permitem pequenas correções de bugs e preparação de meta-dados para um release (número da versão, construir datas, etc.). Ao fazer todo esse trabalho em um ramo de lançamento, o ramo development é liberado para receber recursos para o próximo lançamento.

O momento chave para ramificar um novo ramo de lançamento a partir de development é quando o desenvolvimento quase reflete o estado desejado do para um novo lançamento. Pelo menos todos os recursos que são direcionados para o próximo lançamento devem ser mesclados ao development nesse momento. Todos os recursos destinados aos futuros lançamentos devem esperar até depois do lançamento atual para ser ramificado.

É exatamente no início de um ramo de lançamento que é atribuído um número de versão, não mais cedo. Até aquele momento, o ramo development reflete mudanças para a "próxima versão", mas não está claro se essa "próxima versão" acabará por se tornar 0,3 ou 1,0, até que o ramo de lançamento é iniciado. Essa decisão é feita no início do ramo de lançamento e é realizado pelas regras do projeto no número da versão de colisão.

**Ramos de Correção**
Podem se ramificar a partir de:

_master_

Devem mesclar de volta para:

_development e master_

Branch - convenção de nomenclatura:
hotfix-*

![](https://camo.githubusercontent.com/19161b935c70c1352f00aef7895c4219a3739f99/687474703a2f2f6e7669652e636f6d2f696d672f686f746669782d6272616e636865734032782e706e67)

Ramos de correção são muito parecidos com ramos de lançamento, já que eles também são destinados a preparar-se para uma nova versão de produção, embora não planejada. Eles surgem da necessidade de agir imediatamente após um estado indesejável de uma versão de produção. Quando um erro crítico em uma versão de produção deve ser resolvido imediatamente, um ramo correção poderá ser ramificado a partir da tag correspondente no branch master que marca a versão de produção.

A essência é que o trabalho dos membros da equipe (no ramo development) pode continuar, enquanto outra pessoa está preparando uma solução rápida para produção.

**Utilidade**

Um [modelo de branching](http://nvie.com/files/Git-branching-model.pdf) elegante que é fácil de compreender, permite que os membros da equipe desenvolvam um entendimento comum dos processos de ramificação e lançamento.

## Resumo 

Escolhemos adotar esta politica, visto que cada membro trabalha em uma funcionalidade diferente de forma independente durante o desenvolvimento do sistema. Cada membro do projeto estará atuando em alguma branch, que será incorporada ao branch development ao fim do seu desenvolvimento, para ser lançado e incorporado ao master como versão de produção.

Também vamos utilizar Pull Requests para controlar a revisão de cada funcionalidade antes de fazer qualquer integração entre ramos. Nosso versionamento irá acompanhar os releases, sendo que cada release corresponde a uma entrega do trabalho:

* Entrega 1 -> v1.0
* Entrega 2 -> v2.0

E assim sucessivamente.

Os usuários desenvolvem as funcionalidades em suas branchs, que são atualizadas constantemente. À cada commit realizado em qualquer branch, o sistema de CI (integração contínua) AppVeyor executa o processo de build e envia uma notificação via Slack para todos os membros do projeto, informando o status da build (completed, failed) e informações da respeito da compilação(no AppVeyor).

Ao finalizar a linha de trabalho de uma branch, é feito um Pull Request no GitHub, solicitando o merge da branch usada com o seu respectivo destino. Tal merge deve ser autorizado pelo admnistrador do sistema, e só é possível se a branch de funcionalidade estiver com um estado de build completed no Travis.

## Arquitetura

Como ferramentas utilizamos um repositório no GitHub, para que todos os membros da equipe tenham acesso ao código, e também para mantermos um controle de versionamento.

Integrado ao GitHub usamos a ferramenta de integração continua chamado de Trabis. Esta ferramenta implementa ao nosso projeto a RAP 10 (O processo planejado para o projeto é executado).

A RAP 8 estabelece que "A comunicação entre as partes interessadas no processo é planejada e executada de forma a garantir o seu envolvimento". Logo, para comunicação da equipe utilizamos o Slack um sistema de mensagens que está integrado ao Travis da solução, sendo assim, atualizações no repositório que gerem build, como commit, merge e pull request, geram uma mensagem de notificação que é enviada a todos os componentes da equipe, informando o status (completed ou failed) e também qual alteração foi feita.

Utilizamos também o WhatsApp para comunicação e uma pasta compartilhada no dropbox para informações complementares.

Com o lançamento da aba Projects no GitHub, passamos a usar esta como um canvas para registrar e facilitar a identificação de tarefas pendentes, projetos futuros e possíveis melhorias no sistema, utilizando o sistema de Cards para ainda gerar informações sobre o andamento total dos projetos abertos.

Aliado a esta ferramenta de Projects, usamos os issues (problemas), já que de certa forma nossos cards são problemas que devemos resolver, aliados a este issues usamos as labels (etiquetas), para registrar a qual domínio ele pertence e qual sua prioridade, também utilizamos as milestones (marcos), que seriam as nossas etapas. O legal destes milestones, é que podemos vincular issues neles e a medida que vamos setando o issue como closed, que indica que o problema foi resolvido, a porcentagem de conclusão do milestone aumenta, o que indica que estamos mais próximos de completar nossa etapa.