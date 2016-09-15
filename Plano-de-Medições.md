#Plano de Medições

#1. Introdução

##1.1. Métricas de software
Métricas são compostas por procedimentos de medição e escalas de medidas (ISO/IEC9126-1)[2].
Métricas de software lida com a medição do produto de software, isto é, código, documentação e o processo de desenvolvimento. Os dados obtidos desse processo de medição são então analisados e modelados, podendo então serem usados para estimar custo e prazos, bem como medir a produtividade e a qualidade de software. (1988, Mills) 

De acordo com Mills[1], boas métricas não devem apenas descrever o produto ou o processo de software, mas além disso, facilitar o desenvolvimento de modelos de predição do processo de desenvolvimento. Assim, o ideal é que as métricas possam ser:
* Simples e calculadas de forma precisa. Deve ser claro como a métrica é coletada.
* Objetiva, ou seja, deve atender um objetivo do projeto.
* apresentar uma boa relação custo-benefício.
* Valida, isto é, deve medir o que foi determinada a medir.
* Robusta - Relativamente insensível a mudanças insignificantes no produto ou processo.

##1.2. Por que medir?

Nos anos 90 a industria de software crescia a um ritmo assustador. Até então 50% de toda a industria empregadora já contava com a industria de software. Mas apesar do crescimento a dela, ainda apresentava grandes problemas. Dentre eles estavam: Estimativa de custo e prazo absurdamente imprecisos; Baixa qualidade de software, com baixos níveis de confiabilidade e; a produtividade dos times não crescia tanto quanto a demanda de novos softwares. (1988, Mills) 

Para "resolver" a crise era necessário melhorar as estimativas de prazo e custo, melhorar a qualidade do software e aumentar a produtividade. Acontece que isso pode ser alcançado através de uma gerência de projetos mais eficaz, que por sua vez, pode ser alcançado por um melhor uso das métricas. (1988, Mills)

##1.3 Métricas de código

"Métricas de código-fonte são aquelas obtidas através da análise do código-fonte."[3]. E código-fonte é “qualquer descrição completamente executável de um sistema de software”[4]. Métricas de código serão sempre importante, pois ele é a unica representação precisa do comportamento do sistema [4]. E não se engane, ele se tornará cada vez mais importante, pois cada vez mais o software se torna essencial na sociedade [4]. Mas não se precipite, nem tudo vale a pena ser medido. Deve-se escolher com cuidado o que vai ser medido e assim, garantir a qualidade desejada.[4]
Para escolher as métricas do contexto do Wikilegis mobile foi feito um plano GQM, afim de definir os objetivos da medição e assim poder definir uma rastreabilidade, e no futuro poder identificar medições que se tornarem obsoletas.
#2.GQM (Goal, Question, Metrics)

## 2.1. Matriz de Rastreabilidade

![Matriz de Rastreabilidade Top-Down](https://github.com/VinyPinheiro/CapGama/blob/planoMedicoes/images/matrizRastreabilidade_topDown.png)

Baseado na visão Top-Down de objetivos, questões e métricas, para conseguir atingir o caminho para a definição e interpretação, uma matriz de rastreabilidade vertical e horizontal foi criada. 
Os objetivos são os primeiros elementos da matriz representados pela letra "O" em maiúsculo, as questões definidas são os segundos elementos da matriz representados pela letra "Q" em maiúsculo, e as métricas são os terceiros e últimos elementos representados pela letra "M" em maiúsculo.

## 2.2 Objetivos Estratégicos
A coleta e análise de métricas relacionadas ao projeto DeMans tem como objetivo garantir o sucesso da aplicação e da entrega.

### 2.2.1 Garantir qualidade de código
![Abstraction sheet O1](https://github.com/VinyPinheiro/CapGama/blob/planoMedicoes/images/AbstractionSheet_medicao_O1.JPG)

### 2.2.2 Garantir a completude do escopo
![Abstraction sheet O2](https://github.com/VinyPinheiro/CapGama/blob/planoMedicoes/images/AbstractionSheet_medicao_O2.JPG)

## 2.3. Questões
As questões, derivadas dos objetivos, são perguntas que atendem as necessidades dos objetivos por informação. A partir das respostas dessas perguntas e da analise das mesmas os objetivos podem ser alcançados. 

**_Abstraction sheet_**

**Sobre a qualidade interna do software (O.1)**
|**Foco na Qualidade** 

## 2.4. Métricas
Medida é a quantificação de dados em um padrão e qualidade aceitáveis (exatidão, completude, consistência, temporalidade). O processo de medição de software auxilia a identificação de pontos positivos e falhos do projeto, na tomada de decisão baseada em fatos e a prever melhor a entrega de produtos, assim como no ciclo da melhoria de processo. Nesse documento são apresentadas as especificações das medições e a definição de indicadores a partir das medições especificadas.

### 2.4.1 Complexidade Ciclomática
### 2.4.2 Cobertura de Testes
### 2.4.3 Duplicação de Código
### 2.4.4 Duração do Projeto
### 2.4.5 Casos de Uso feitos

Através da definição das métricas do projeto, tem-se a seguinte matriz de rastreabilidade:
![Matriz Rastreabilidade de Medição (O1)](https://github.com/VinyPinheiro/CapGama/blob/planoMedicoes/images/matrizRastreabilidadeMedicao_O1.JPG)


## 5. Indicadores


## 6. Referências

#5. Referências

[1] Mill, Everald E. **Software Métrics**. SEI - Carnegie Mellon University, 1988. [Link](http://www.sei.cmu.edu/reports/88cm012.pdf)

[2]ISO/IEC9126-1(2001) ISO/IEC9126-1. **Software engineering – product quality – part 1: Quality model.** International Organization for Standardization and International Electrotechnical Com-
mission. [Link.](http://luizcamargo.com.br/arquivos/NBR%20ISO_IEC%209126-1.pdf)

[3] Filho, Carlos Morais de Oliveira Filho **Kalibro: interpretação de métricas de código-fonte**, 2013, 89f, dissertação (Mestrado em Ciências), Instituto de Matemática e Estatística, USP. [Link.](http://www.teses.usp.br/teses/disponiveis/45/45134/tde-25092013-142158/publico/dissertacao.pdf)

[4] Harman(2010) Mark Harman. **Why source code analysis and manipulation will always be important**. Em 10th IEEE Working Conference on Source Code Analysis and Manipulation (SCAM). [Link.](http://www0.cs.ucl.ac.uk/staff/mharman/scam10.pdf)

[5] McCabe(1976) Thomas J. McCabe. **A complexity measure**. IEEE Transactions on Software Engineering. [Link.](http://www.literateprogramming.com/mccabe.pdf)

[6] Analizo: **an Extensible Multi-Language Source Code Analysis and Visualization Toolkit**, by Antonio Terceiro , Joenio Costa , João Miranda, Paulo Meirelles, Luiz Romário Rios, Lucianna Almeida, Christina Chavez, and Fabio Kon. Paper published in the Tools Session of the 1st Brazilian Conference on Software, September 2010. Describes analizo, its architecture and research work using analizo. [Link](http://www.analizo.org/publications/analizo-cbsoft2010-tools.pdf)

[7] Meirelles(2013) Paulo Roberto Miranda Meirelles. **Monitoramento de métricas de código-fonte em projetos de software livre**. Tese de Doutorado, Universidade de São Paulo. [Link.](https://social.stoa.usp.br/articles/0030/6046/tesePauloMeirelles.pdf)

[8] Pereira (2015) Marcos Ronaldo Pereira Junior. **Estudo de métricas do código fonte no sistema Android e seus aplicativos**. Trabalho de termino de curso, Universidade de Brasilia [Link](http://bdm.unb.br/bitstream/10483/11317/1/2015_MarcosRonaldoPereiraJunior.pdf)
