![Documento de Caso de Uso](https://raw.githubusercontent.com/wiki/VinyPinheiro/CapGama/images/cabecalho_documentoCasoUso.PNG)

Este documento tem como objetivo fornecer uma diagramação do sistema DeMans, abrangendo casos de uso com envolvimentos dos atores do sistema. As informações contidas neste documento visam estabelecer subsídios para a modelagem do sistema, incluindo desde a definição de requisitos ao desenvolvimento propriamente dito. Os detalhes de como o DeMans satisfará essas necessidades são descritos neste caso de uso e nas futuras especificações suplementares.

##Diagrama de atores
####Versão 2.1
O ator especifica um papel executado por um usuário ou outro sistema que interage com o assunto (sistema). O Ator deve ser externo ao sistema. Um ator deve ter associações exclusivamente para casos de uso, componentes ou classes a exceção que um ator possa herdar o papel de outro. Um ator é representado por um boneco (stick man).
![diagrama de atores](https://raw.githubusercontent.com/wiki/VinyPinheiro/CapGama/images/atores_v3.png)

|Versões|Responsável|
|---|---|
|[Versão 2.1](https://raw.githubusercontent.com/wiki/VinyPinheiro/CapGama/images/atores_v3.png)| Vinicius Carvalho|
|[Versão 2](https://raw.githubusercontent.com/wiki/VinyPinheiro/CapGama/images/atores_v2.png)| Iolane Andrade|
|[Versão 1](https://raw.githubusercontent.com/wiki/VinyPinheiro/CapGama/images/atores_v1.png)| Iolane Andrade|

##Diagrama de caso de uso
####Versão 3.0
O diagrama de caso de uso descreve as funcionalidades proposta pelo sistema a ser projetado, é uma excelente ferramenta para o levantamento dos requisitos funcionais do sistema. Segundo Ivar Jacobson, podemos dizer que um caso de uso é um "documento narrativo que descreve a sequência de eventos de um ator que usa um sistema para completar um processo". Um caso de uso representa uma unidade discreta da interação entre um usuário (humano ou máquina) e o sistema. 
![diagrama de caso de uso](https://raw.githubusercontent.com/wiki/VinyPinheiro/CapGama/images/useCase_v3.png)

|Versões|Responsável|
|---|---|
|[Versão 3](https://raw.githubusercontent.com/wiki/VinyPinheiro/CapGama/images/useCase_v3.png)| Iolane Andrade|
|[Versão 2](https://raw.githubusercontent.com/wiki/VinyPinheiro/CapGama/images/useCase_v2.png)| Iolane Andrade|
|[Versão 1](https://raw.githubusercontent.com/wiki/VinyPinheiro/CapGama/images/useCase_v1.jpg)| Vinícius Carvalho|


##PRIORIZAÇÃO DE CASOS DE USO
|#|Identicador|Caso de Uso|Predecessores|
|---|---|---|---|
|_1_|UC01|[Cadastrar Membro](https://github.com/VinyPinheiro/DeManS/wiki/Especifica%C3%A7%C3%A3o-de-Caso-de-Uso-01)||
|_2_|UC02|[Fazer Login](https://github.com/VinyPinheiro/DeManS/wiki/Especifica%C3%A7%C3%A3o-de-Caso-de-Uso-02)|1|
|_3_|UC11|[Aprovar Membro](https://github.com/VinyPinheiro/DeManS/wiki/Especifica%C3%A7%C3%A3o-de-Caso-de-Uso-11)|2|
|_4_|UC03|[Editar Membro](https://github.com/VinyPinheiro/DeManS/wiki/Especifica%C3%A7%C3%A3o-de-Caso-de-Uso-03)|3|
|_5_|UC16|[Visualizar Membro](https://github.com/VinyPinheiro/DeManS/wiki/Especifica%C3%A7%C3%A3o-de-Caso-de-Uso-16)|1|
|_6_|UC21|[Administrar Nominata](https://github.com/VinyPinheiro/DeManS/wiki/Especifica%C3%A7%C3%A3o-de-Caso-de-Uso-21)|2|
|_7_|UC22|[Visualizar Nominata](https://github.com/VinyPinheiro/DeManS/wiki/Especifica%C3%A7%C3%A3o-de-Caso-de-Uso-22)|6|
|_8_|UC04|Administrar Ata|6|
|_9_|UC19|Visualizar Ata|8|
|_10_|UC05|Administrar Frequência|8|
|_11_|UC23|Visualizar Frequência|10|
|_12_|UC06|Registrar Entrada de Caixa|6|
|_13_|UC07|Registrar Saída de Caixa|6|
|_14_|UC18|Visualizar Fluxo de Caixa|12,13|
|_15_|UC08|Administrar arquivos de instrução e trabalhos ritualísticos|6|
|_16_|UC17|Visualizar Arquivos Ritualísticos|15|
|_17_|UC12|Administrar Relatórios de Comissão|6|
|_18_|UC15|Visualizar Relatórios de Comissão|17|
|_19_|UC20|Visualizar Histórico de Relatório de Comissão|17|
|_20_|UC09|Administrar Agenda|6|
|_21_|UC13|Visualizar Agenda|20|
|_22_|UC10|Administrar Planejamento de Gestão|6|
|_23_|UC14|Visualizar Plano de Gestão|22|

|Versões|Responsável|
|---|---|
|Versão 1| Lucas Brilhante|
|Versão 2| Vinícius Carvalho|