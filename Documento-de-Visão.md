![Documento de Visão](https://raw.githubusercontent.com/wiki/VinyPinheiro/CapGama/images/cabecalho_documentoVisao.PNG)

#1 Introdução

O documento de visão, tem como principal função, obter um entendimento geral e objetivo do projeto em conjunto com ao Capítulo DeMolay do Gama/DF, analisando as necessidades de todos os envolvidos. Ele se concentra nos recursos necessários aos envolvidos e aos usuários-alvo e nas razões que levam a essas necessidades. Os detalhes de como o sistema satisfaz essas necessidades são descritos no caso de uso e nas especificações suplementares.	

##1.1 Finalidade 

A finalidade deste documento é abordar o projeto de forma ampla, expondo as características gerais de forma clara e objetiva, para que todos os envolvidos possam ter uma visão única do projeto.

##1.2 Escopo

Este documento atende à disciplina de Desenho de Software do curso de Engenharia de software da faculdade de engenharia (FGA) da Universidade de Brasília (UnB). Dentro da disciplina, o grupo composto por Lucas Brilhante, Vinicius Carvalho, Vinicius Pinheiro e Iolane Andrade, tem como objetivo desenvolver um projeto afim de aplicar os conhecimentos adquiridos em sala, bem como construir um software para o Capitulo DeMolay, tendo a intenção que possa também atender qualquer outro capitulo DeMolay.
O foco do software que deverá ser desenvolvido é a administração de um capítulo, neste caso, mais especificamente o Capítulo Gama nº 730 da Ordem DeMolay, filiado ao Supremo Conselho da Ordem DeMolay para a República Federativa do Brasil. Tendo em vista que para sua administração não há nenhum sistema informatizado e tudo é controlado via papéis, o que causa perdas, dificuldade de rastreabilidade da informação e dificuldade para organização dos materiais. A solução de software deverá contemplar: cadastro básico dos dados dos membros, controle de frequência nas reuniões, controle financeiro, armazenagem documentos produzidos advindo de trabalhos ritualísticos, local para armazenagem de Ata de reunião, com template. Tendo em vista a atuação do sistema, podemos definir como usuários primários a diretoria do capítulo, bem como os membros de comissões ligados a um desses cargos. Os usuários secundários serão todos os demais membros do capítulo, os terciários seriam os pais dos membros.

##1.3 Definições, Acrônimos e Abreviações 

DeMolay - Ordem DeMolay - É um ordem discreta de princípios filantrópicos juvenis e fraternais para jovens de 12 a 21 anos de idade incompletos de sexo masculino.
Capítulo - Local de reunião de membros. São empresas constituídas pela união de alunos matriculados em cursos de graduação em instituições de ensino superior, organizados em uma associação civil com o intuito de realizar projetos e serviços sem fins lucrativos.

#2. Posicionamento

##2.1 Descrição do Problema

|O problema de| Automatização da gestão do capitulo DeMolay|
|---|---|
|afeta|Todos os membros do Capítulo DeMolay|
|cujo impacto é|A demora no registro da administração e uma dificuldade na visualização das informações|
|uma boa solução seria|um sistema acessível para todos os membros que desse apoio aos cargos de responsáveis por registrar e disseminar as informações do capítulo|

##2.2 Sentença de Posição do Produto

|Para|O capítulo DeMolay|
|---|---|
|Que|Não possui uma maneira de automatizar a disseminação e registro da informação|
|O DeManS|É um sistema de gestão|
|que|Tornará integrado e eficiente a gestão do Capítulo|
|Ao contrário do|método utilizado atualmente que é o uso de apenas material físico (papel)|
|Nosso produto|Executa a tarefa de foma específica para o contexto DeMolay|

#3. Descrições dos Envolvidos e dos Usuários

##3.1 Resumo dos Envolvidos

|Nome|Descrição|Responsabilidade|
|---|---|---|
|DeMolays Ativos do Capítulo|São os membros ativos de um capítulo, ou seja, membros que ainda não atingiram a maioridade (21 anos) ou que ocupam cargos administrativos com um certo mandato (assumiu o cargo antes de completar 21 anos)|São estes que irão efetivamente fazer uso de todo o sistema|
|Conselho Consultivo|São os Membros adultos de um capítulo. Não participam diretamente da tomada de decisões, mas ajudam com dúvidas, conselhos para os Demolays e fiscalizam o trabalho|Apenas acompanhar o andamento dos trabalhos e os relatórios, plano de gestão, calendário, frequencia e fluxo de caixa no sistema|
|Desenvolvedores|Time responsável por toda a elicitação/ desenvolvimento do sistema|Elicitação e desenvolvimento do sistema|

##3.2 Resumo dos Usuários

|Nome|Descrição|Responsabilidade|Envolvido
|---|---|---|---|
|CC|Conselho Consultivo |Acompanha, fiscaliza e auxilia os membros com dúvidas e dificuldades|Conselho Consultivo|
|MC|Ocupa a mesma posição de um presidente em qualquer outra organização, ele é o responsável pelo Capítulo.| Comandar e gerir todas as atividades do capítulo|DeMolays Ativos do Capítulo|
|1C|O 1ºC de um Capítulo deve estar preparado e pronto sempre para assumir os deveres e responsabilidades de MC. O 1ºC deve aliviar o trabalho do MC, deve acompanhar todos os assuntos do Capítulo e estar por dentro de todos os assuntos.|Acompanhar todas as atividades administrativas(Secretária e tesouraria) e é responsável pelo incremento de novos membros do capítulo|DeMolays Ativos do Capítulo|
|2C|O 2ºC tem dever de treinar os novos iniciados em coisas da ritualística e sobre a Ordem DeMolay.|Responsável pelo armazenamento dos trabalhos ritualísticos e por materiais que remetam a ritualística, história e filosofia da Ordem DeMolay|DeMolays Ativos do Capítulo|
|Escrivão||Responsável por toda a correspondência do capítulo|Edição das atas de reúnião, Da frequencia dos membros, Da entrada monetária do capítulo e Dos dados dos membros|DeMolays Ativos do Capítulo
|Tesoureiro||Responsável pela contabilidade do capítulo.|DeMolays Ativos do Capítulo|
|Membro|Todo DeMolay que não ocupa cargo de diretoria|Relatórios com as atividades da comissão que participa e Participar das atividades do capítulo|DeMolays Ativos do Capítulo|

##3.3 Ambiente do Usuário

No ambiente atual, os membros do capitulo DeMolay utilizam-se de registros manuais no papel. Esses processos podem ser encontrados [aqui.](https://github.com/VinyPinheiro/DeManS/wiki/Modelagem-de-processo)

##3.4 Principais Necessidades dos Usuários ou dos Envolvidos

O objetivo deste projeto é desenvolver uma solução de software que entregue valor aos seus usuários, que são os membros, com faixa etária de 12 à 21 anos, do Capítulo Gama nº 730 da Ordem DeMolay. Desta forma, espera-se que o software possua um ambiente agradável e de fácil interação, e que desperte interesse nos usuários.
O produto será implementado na forma de uma aplicação Web que manterá os dados “em nuvem”, fazendo assim com que as informações estejam disponíveis apenas tendo internet.
A aplicação terá poucas restrições ambientais, tendo em vista que para o acesso é necessário apenas um aparelho com internet, podendo ser esse aparelho ou um celular, ou um tablet ou um computador.

|Necessidade|Prioridade|Preocupações|Solução Atual|Soluções Propostas|
|---|---|---|---|---|
|Divulgação das informações administrativas intra capitular.|Alta|Persistência de todos as informações administrativas, devido a rotatividade dos membros.|Documentos físicos|Cadastro em uma base de dados permitindo acesso a informação para todos os membros.|
|Controle de frequencia dos membros|Alta|Com a troca de gestão anual, no momento de decisões do capítulo, como a frequencia é um fator para votação, perde-se tempo procurando frequencia de gestões anteriores|Frequencia em documento físico|Sistema com o controle de frequencia de membros, reunindo todo o histórico de frequencia|
|Arquivamento de Atas de Reunião|Alta|Por se tratar de um público jovem, papéis acabam sendo perdidos ou mau armazenados.|Documentos Físicos apenas.|Sistema para criação, armazenagem e impressão de atas de reunião.|
|Controle de fluxo de caixa|Alta|Ter de maneira mais simplificada e com maior transparência todo o fluxo de caixa do capítulo|caderno de fluxo de caixa.||
|Armazenamento e divulgação de trabalhos ritualísticos|Média|Ter todos os trabalhos ritualísticos feitos em uma plataforma para que todos os membros sempre possam vê-los|Arquivo físico|Sistema com área para compartilhamento de trabalhos ritualísticos e instruções sobre a ordem para novos membros.|
|Divulgação do calendário de atividades e plano de gestão|Baixa|Dificuldade da disponibilização do calendário de atividades e plano de gestão|Material físico entregue na primeira reunião da gestão|Sistema para divulgação efetiva do calendário de atividades estipulado pelo MC e o seu plano de gestão|

##3.5 Alternativas e Concorrência

SISDM 2.0: Atual sistema de gestão DeMolay, sistema que gerencia a ordem DeMolay a nível nacional e estadual. Este traz materiais ritualísticos disponibilizados pelo SCODRFB, Atos, decretos e normas do SCODRFB, dados dos membros e regularização de membros/capítulo. Sistema com foco principal na instância Nacional da ordem DeMolay e com algumas funcionalidades para os GCEs e capítulos. No nível de capítulo, o sisdm atende  apenas ao cadastro dos dados do membros, campanha nacional de incentivo a frequencia para MC, inscrições em eventos do SCORDFB e acesso a materiais ritualísticos, atos, decretos e normas.

#4. Visão Geral do Produto

##4.1 Perspectiva do Produto

O produto atuará de forma independente de qualquer outro sistema. 

##4.2 Suposições e Dependências

A aplicação tem como objetivo ser uma ferramenta online, podendo ser acessada por qualquer navegador. Dessa forma não haverão especificações específicas para os usuários. Quanto ao servidor, deve rodar Java.

#5. Recursos do Produto

Os recursos do sistema foram descritos em formato de casos de uso, que pode ser encontrado [aqui](https://github.com/VinyPinheiro/DeManS/wiki/Documento-de-Casos-de-Uso).

#6. Requisitos

##6.1 Requisitos Funcionais

[RF1] O sistema deve ter um registro com as informações básicas de um membro;

[RF2] O sistema deve prover o controle de frequência dos membros ativos nas reuniões;

[RF3] O sistema deve armazenar de maneira organizada os documentos gerados por comissões do capítulo;

[RF4] O sistema deve apresentar aos membros cadastrados o plano de gestão e calendário de atividades criados pelo Mestre Conselheiro;

[RF5] O sistema deve manter todo o fluxo de caixa de um capítulo;

[RF6] O sistema deve manter o registro de visitantes nas reuniões do capítulo.

##6.2 Requisitos não funcionais

[RNF1] O sistema deve ser acessado por dispositivos com internet(computador, smartphone, tablet e notebook)

[RNF2] O sistema deve se adequar a resoluções de 360px de largura e 1366px