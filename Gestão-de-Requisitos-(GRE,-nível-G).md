# Apresentação das necessidades do projeto

## MPS.Br

A gestão de requisitos (GRE, na MPS.BR) do projeto Monitoria Web implementa os resultados de atributo de processo 15 ( Um processo padrão é descrito, incluindo diretrizes para sua adaptação), 16 (A sequência e interação do processo padrão com outros processos são determinadas), 17 (Os papéis e competências requeridos para executar o processo são identificados como parte do processo padrão) e 18 (A infra-estrutura e o ambiente de trabalho requeridos para executar o processo são identificados como parte do processo padrão).
Tais RAP's buscam principalmente definir com clareza o processo de execução do sistema, o que este deve fazer, quais são os resultados esperados e a escopo de responsabilidade de cada parte do sistema.

## Minimundo

O IFES necessita de um sistema de informação que englobe todos os processos envolvendo monitorias e tutorias.

Todo início de semestre a comissão de monitoria define as datas para que os professores requisitem monitores e para que os alunos possam se inscrever como candidatos. 

Os professores serão notificados sobre o período em que podem requisitar monitores, com o término do período para requisição de monitores a comissão de monitoria avalia os pedidos e os rejeita, aceita ou junta pedidos. Após essa etapa a comissão de monitoria divulga o edital no site do ifes de seleção para monitores e tutores e uma vez divulgado o edital os alunos, cadastrados no sistema, podem selecionar a vaga que mais lhes convêm, sendo que somente é possível se inscrever em um vaga por processo seletivo e é necessário já ter concluído a matéria. 

Com o término do período de inscrições para candidatos, estabelecido pelo edital, os professores terão acesso às informações dos candidatos. Assim, os professores poderão marcar entrevistas com os alunos. Com o término das entrevistas, os professores escolhem os alunos que estão de acordo com os critérios do professor. 

Após a etapa acima, os professores informam ao sistema qual candidato foi escolhido para determinada vaga e o sistema por sua vez informará a comissão de monitorias sobre as escolhas. 

A comissão de monitorias pode remanejar os candidatos escolhidos entre as vagas e informa aos alunos afetados sobre a mudança caso não haja desacordo a comissão de monitorias torna os alunos monitores e ao final do semestre todo monitor voltar a ser aluno.

Um monitor deve fazer registros de cada atendimento que realizou. Esse registros devem conter a quantidade de horas prestadas, quantidade de alunos atendidos e uma foto que contenha a lista de presença dos alunos. 

Para um professor requisitar um monitor é necessário informar qual o curso, a matéria, que matérias são correlacionadas, a quantidade de monitores e se há alguma observação/requerimentos extras para ser adicionado ao edital.

# Especificação dos requisitos

As especificações são resultado da implementação dos RAP's 11 (Os requisitos dos produtos de trabalho do processo são identificados), 12 (Requisitos para documentação e controle dos produtos de trabalho são estabelecidos), 13 (Os produtos de trabalho são colocados em níveis apropriados de controle) e 14 (Os produtos de trabalho são avaliados objetivamente com relação aos padrões, procedimentos e requisitos aplicáveis e são tratadas as não conformidades).

### Requisitos Funcionais

|Identificador|	Descrição|	Prioridade	|Depende de|
|------------|---------|--------------|------------|
|RF01|	Eu, como monitor, gostaria de pode fazer registro um registro por atendimento pois assim posso receber pagamento.|	Must|	RN05,RF10|
|RF02	|Eu, como professor registrado , gostaria de poder requisitar monitores para as matérias que leciono pois eles ajudaram meus alunos.	|Must	|RN04|
|RF03|	Eu, como aluno registrado, gostaria de poder me candidatar a uma vaga de monitoria.|	Must|	RN03,RN02|
|RF04|	Eu, como aluno do IFES campus Serra, gostaria de poder me registrar no sistema.	|Must|	n/a|
|RF05	|Eu, como professor registrado , gostaria de saber quais alunos se inscreveram para a minha vaga de monitor para que possa avaliá-los.	|Must|	RF03|
|RF06|	Eu, como usuário, gostaria de saber quais são os horários de monitoria para poder frequentar.|	Should|	n/a|
|RF07|	Eu, como professor membro da comissão de monitorias, gostaria de abrir o processo seletivo para candidatos a monitor e pedidos de monitores definindo datas, início e término, para os para os dois procedimentos.|	Must|	RF03,RF02|
|RF08|	Eu, como professor membro da comissão de monitorias, gostaria de poder registrar novos professores no sistema.	|Should|	n/a|
|RF09|	Eu, como professor registrado, gostaria de poder selecionar as alunos candidatos a uma vaga de monitoria.|	Should|	RF05|
|RF10|	Eu, como professor membro da comissão de monitorias, gostaria de poder registrar novos monitores.	|Should	|RF09|
|RF11	|Eu, como aluno registrado, gostaria de poder pedir monitoria para uma determinada matéria.|	Should|	RF04|
|RF12|	Eu, como professor comissários, gostaria de poder fazer com que outros professores se tornem comissários.|	Should|	RF08|
|RF13|	Eu, como professor registrado, preciso poder validar os registros de atendimento feitos por meus monitores.|	Must	|RF01|
|RF14|	Eu, como professor comissário, gostaria de poder confirmar ou não uma requisição de monitoria por um professor.	|Should|	RF02|
|RF15|	Eu, como professor comissário, gostaria de inserir um pedido de monitor já aceito.|	Should|	n/a|

### Regras de Negócio

|Identificador	|Descrição	|Prioridade|	Depende de|
|---------------|-------------|-----------|------------|
|RN02	|Cada aluno somente pode se inscrever em somente uma monitoria.|	Must	|n/a|
|RN03	|Um aluno somente pode ser inscrever se ele já tiver feito e concluído a matéria.|	Must	|n/a|
|RN04	|Um professor pode pedir mais de um monitor para uma matéria.|	Must|	n/a|
|RN05	|Um monitor deve fazer registros de atendimento.|	Must	|n/a|

### Requisitos Não Funcionais

|Identificador|	Descrição|	Categoria|	Escopo|	Prioridade|
|RNF01|	O sistema deve retornar resposta em até três(3) segundos.|	Performance	|Aplicação|	Should|
|RNF02|	O sistema deve funcionar nos principais navegadores de internet.	|Usabilidade|	Aplicação|	Should|
|RNF03|	O sistema tem que funcionar 24 horas por dia.|	Disponibilidade	|Aplicação|	Should|
|RNF04|	O usuário deverá em menos de 5 cliques conseguir encontrar o que procura.|	Facilidade de Aprendizado|	Aplicação|	Must|
|RNF05|	A design deve seguir o padrão estabelecido pelo site do IFES Serra.|	Usabilidade|	Aplicação|	Should|

# Diagramas para exemplificar o domínio

## Diagrama de Classe

### Subsistema Aluno
![](https://github.com/lvhlucas/Sistema-Monitoria/blob/master/Imagens_Diagramas/diagrama_de_classe_projeto_subsistemaAluno.png)

### Subsistema Professor
![](https://github.com/lvhlucas/Sistema-Monitoria/blob/master/Imagens_Diagramas/diagrama_de_classe_projeto_subsistemaProfessor.png)

Temos as seguintes classes:

Professor: Representa um professor do IFES campus Serra, pode ou não estar na comissão de monitorias.

VagaMonitor: Representa uma monitoria pedida por um professor do ifes.

ProcessoSeletivo: Define as datas das etapas do processo para requisição de monitores por parte dos professor como para os alunos se tornarem candidatos.

Curso: Representa todos os cursos disponíveis no IFES campus Serra.

Materia: Representa todos as matérias relacionadas a algum determinado curso do IFES campus Serra.

Usuario: Representa um usuário do sistema.

Pessoa: Representa todas as informações pessoais dos usuários do sistema.

Aluno: Representa um aluno do IFES campus Serra que está cadastrado no sistema.

Monitor: Associa um aluno, agora monitor, a uma monitoria(VagaMonitoria) como também os registros de atendimento realizados.

RegistroAtendimento: Representa um atendimento realizado por um monitor.

PedidoMonitor: É um pedido feito por alunos para monitorias.

Candidato: Associa um aluno a uma vaga de monitoria como candidato.

## Diagramas de caso de uso
![](https://github.com/lvhlucas/Sistema-Monitoria/blob/master/Imagens_Diagramas/diagrama_de_casos_de_uso.png)