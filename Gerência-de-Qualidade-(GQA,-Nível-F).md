# Introdução à Gerência de Qualidade

As MPS.BR GQA definem um conjunto de padrões para garantir a qualidade do software na seção de Gerência de Qualidade. Como em todas as MPS.BR, não há um exemplo direto a ser seguido, apenas diretrizes que devem ser atendidas:

* RAP 4. Medidas são planejadas e coletadas para monitoração da execução do processo e ajustes são realizados;
* RAP 10. (A partir do nível F) A aderência dos processos executados às descrições de processo, padrões e procedimentos é avaliada objetivamente e são tratadas as não conformidades.
* RAP 13. Os produtos de trabalho são colocados em níveis apropriados de controle;
* RAP 14. Os produtos de trabalho são avaliados objetivamente com relação aos padrões, procedimentos e requisitos aplicáveis e são tratadas as não conformidades.
Citando a própria MPS, "O propósito do processo Garantia da Qualidade é assegurar que os produtos de trabalho e a execução dos processos estejam em conformidade com os planos, procedimentos e padrões estabelecidos". Para tal, nos utilizamos de diversos testes sobre o nosso sistema.

# Testes

Antes de apresentar os testes em si, vamos definir alguns conceitos sobre testes.

**O que é um teste unitário?**

Um teste unitário é um teste focado apenas em um pedaço de código, geralmente uma função ou módulo. Fazendo o teste ser específico, conseguimos descobrir pequenos bugs individualmente. Estes testes devem ser pequenos e rápidos, e assim podemos utilizar vários deles para as diversas funções do sistema.
Existem também os testes de integração (que avaliam como as partes menores funcionam em conjunto) e testes de aceitação (que avaliam a aplicação como um todo).

**O que é TDD?**

TDD ou Test Driven Development é um processo de escrita e execução de testes, que visa aumentar o alcance destes sobre a aplicação e ainda obter a capacidade de descobrir bugs nos próprios testes. O processo é o seguinte:

* Primeiro escreva o teste
* Execute todos os testes. O teste recém escrito deve falhar. Se este não falhar, ele não está testando a coisa certa
* Escreva um código mínimo que faça o teste passar
* Execute os testes novamente. O novo teste deve passar
* Escreva o teste na sua forma final
* Repita

**O que é BDD?**

BDD ou Behavior Driver Development é um conjunto de práticas para escrever testes bons. Deve ser utilizado em conjunto com TDD e métodos de teste unitário.
Em BDD, ao invés de testarmos a implementação, nós focamos nossos testes no comportamento do código. Ou seja, ao invés de pensarmos na implementação, nós pensamos no cenário e contexto do sistema, e testamos se as funções atendem ao que é esperado desse cenário.

# Ferramentas

No nosso sistema, nós utilizamos as seguintes ferramentas para escrever os testes:

* Behave: adapta o Cucumber do java para o Python. Este framework permite que nós escrevamos cenários de acordo com a metodologia BDD, e auxilia na criação e implementação de funções que implementem os testes nessa paradigma.
* [Selenium](https://www.seleniumhq.org/): é uma ferramenta para testar aplicações web pelo browser de forma automatizada. 

# Principais cenários de teste
Vamos fazer aqui a descrição dos principais cenários de teste do nosso sistema. Os cenários serão apresentados de acordo com a linguagem Gherkin, utilizada pelo Cucumber e Behave. Cada cenário representa um caso de uso do nosso sistema.

## Cadastrar Aluno
Quando o usuário faz seu cadastro no nosso sistema, os dados informados devem ser válidos. Além disso, não podem haver emails duplicados na nossa base de dados.
***


	Scenario Outline: cadastro aluno
		Given	Aluno insere: “<Nome>” , “<Email>” , “<Curso>” , <SemestreEntrou>”.
		When	Eu quero cadastro um novo aluno.
		Then	Aluno tem como resposta: “<Resultado>”.

		Examples:
		| Nome | Email | Curso | SemestreEntrou | Resultado
		| Lucas Velten | exemplo1@exemplo1.com.br | BSI | 20131 | Criado |
		| Lucas Velten | exemplo1@exemplo1.com.br | BSI  | 2013-1 | Falha |
		| Lucas Velten | exemplo1@exemplo1.com.br | 123  | 20131 | Falha |
		| Lucas Velten | exemplo1exemplo1.com.br | BSI  | 20131 | Falha |
		| 1234eee5867 | exemplo1@exemplo1.com.br | BSI  | 20131 | Falha |

***


## Requisitar Monitor
Professores cadastrados no sistema que desejam monitores poderão pedir via sistema novos monitores.
***


        Scenario Outline: Requisitar Monitor
		Given Professor insere: “<Materias>”,”<curso>”,”<quantidade>”,”<correlacionadas>”.
		When	Eu requisito um novo monitor.
		Then	O professor tenho como resposta: “<Resultado>”.
		
		Examples:
		| Materias | curso | quantidade | correlacionadas | Resultado |
		| Calculo1 e Calculo 2 | BSI | 1 | Calculo3 |  Aprovado |
		| Calculo1 e Calculo 2 | BSI | 0 | Calculo3 | Reprovado |
		| Calculo1 e Calculo 2 | BSI | -1 | Calculo3 | Reprovado |
		| Calculo1 e Calculo 2 | 123 | 1 | Calculo3 |  Reprovado |
		| 12345687678686788 | BSI | 1 | Calculo3 |  Reprovado |
***

## Pedir Monitor
Um aluno pode pedir via sistema que seja criado monitoria para um determinada matéria.
***


      Scenario: Aluno faz um pedido de monitor
   	 Given Usuario é autenticado
   	 And O aluno informa os seguintes campos: "<comentario>", "<prog1>", "<semestre>"
   	 When O aluno submeter o formulario
  	 Then Ele é redirecionado para a home page
***
# Qualidade de código
## Introdução
Outro aspecto muito importante na gerência de qualidade é a qualidade do código em si. Código bem feito, seguindo regras pré-estabelecidas que promovem clareza, é muito mais fácil de se fazer manutenção e documentação (Paulo Sérgio, 2016). 
## Meu trabalho
No nosso trabalho, optamos por utilizar um software de análise de código chamado SonarQube. SonaQube é um projeto de código aberto que faz a análise do código à partir de padrões pré-definidos, apontando falhas nas normas escolhidas, falhas lógicas, redundâncias, entre outros fatores que diminuem a clareza e eficiência do software.
O SonarQube, no nosso caso, é executado localmente por cada um dos programadores no branch local. A branch master do projeto só deve conter código limpo, ou seja, onde foi feita a análise do código e este foir aprovado.
Já as branches development e derivadas não necessariamente contém código limpo. Muitas vezes é mais fácil implementar o código de uma forma mais desordenada e só depois efetur as melhorias, e por esta razão deixamos a análise em aberto nessas branches. Entretanto, antes de qualquer merge para a branch master, deve ser feita a análise completa da branch development e essa obrigatoriamente deve ser aprovada.
Além disso, como todo o nosso trabalho foi desenvolvido utilizando Django, adotamos as normas de Clean Code padrão para python do SonarQube.

# Métricas de qualidade do projeto
A tabela abaixo mostra a definição das métricas de qualidade para o nosso projeto.

|Métrica|Ótimo|Bom|Ruim|
|-------|-----|----|---|
|Bugs|0|0|Mais que 1|
|Vulnerabilidades|0|0|Mais que 1|
|Code Smells|10|20|Mais que 20|
|Código Duplicado|0%|1%|Mais que 5%|
|Código Testado|Acima de 50%|Até 10%|Menos de 10%|
|Tempo de resposta do sistema|Menor do que 1 segundo|Até 3 segundos|Mais do que 3 segundos|
|Quantidade de cliques até destino|5|8|Mais de 8|

Essas métricas estão sendo validadas e acompanhadas através do SonarQube e testes internos entre os desenvolvedores.

# Táticas para tratar atributos de qualidade

|Identificador|	Descrição|	Categoria|	Escopo|	Prioridade|
|---------|------------|-------------|----------|----------|
|RNF01	|O sistema deve retornar resposta em até três(3) segundos.	|Performance	|Aplicação|	Should|
|RNF02|	O sistema deve funcionar nos principais navegadores de internet.|	Usabilidade	|Aplicação|	Should|
|RNF03	|O sistema tem que funcionar 24 horas por dia.	|Disponibilidade	|Aplicação	|Should|
|RNF04	|O usuário deverá em menos de 5 cliques conseguir encontrar o que procura.|Facilidade de Aprendizado|Aplicação|Must|
|RNF05|	A design deve seguir o padrão estabelecido pelo site do IFES Serra.|	Usabilidade	|Aplicação	|Should|

# Estado atual da branch Master

