![#Política de Branches e Commits](https://github.com/VinyPinheiro/DeManS/blob/master/images/politica_branches.JPG)
##Repositório
O repositório DeMans utiliza do sistema distribuído de controle de versão de código GitHub pela facilidade de uso e distribuição do código, e disponibilidade de guias e manuais de utilização/instalação.

Nesse documento está presente alguns padrões adotados pelo projeto com objetivo de organizar e gerenciar os arquivos presentes no repositório e melhorar a infraestrutura do projeto.

##Comandos Principais
###Criar cópia de trabalho em repositório local:
 `git clone /caminho/para/o/repositório.git`
###Criação de uma nova _branch_:
 `git checkout -b nomeBranch`
###Mudar para uma _branch_ existente:
 `git checkout nomeBranch`
###Conferir _branch_ local:
 `git branch`
###Atualizar repositório local:
 `git pull origin nomeBranch`
###Verificar alterações realizadas:
 `git status`
###Adicionar alterações realizadas em um _commit_:
 `git add arquivos.java`
###Adicionar mensagem no _commit_:
 `git commit -m "Creating models" --author autor@email.com`
###Adicionar _commit_ no repositório remoto:
 `git push origin nomeBranch`

##Política de _Branches_
O repositório DeMans será dividido em duas _branches_(ramificações) principais e n _branches_ de funcionalidades. A _branch_ mais estável é a denominada **master** onde estará a versão testada e com qualidade aceitável da aplicação. Em seguida, há a _branch_ **devel** que objetiva-se armazenar o código integrado já construído para avaliação da cobertura de testes e qualidade do código. Caso esteja aceitável, após a revisão o código da master será atualizado com o da devel. As _branches_ de funcionalidades serão abertas com um objetivo específico e, após sua elaboração, o código produzido deverá ser atualizado na _devel_ para revisão.

###Branches

A equipe ficará responsável por revisar o código da **devel** e atualizar o código da **master**. Entre os critérios que devem ser avaliados constam a cobertura de teste do código, análise de métricas de qualidade e eventuais divergentes entre o programa e a convenção de código da linguagem.

##Política de _Commits_
Os nomes dos commits devem ser relevantes ao conteúdo inserido ou retirado do repositório. Devem ser inscritos em **língua Inglesa** e conteúdo significativo, suficiente para identificação do que e onde houve alteração de código.
> Exemplo: ` git commit -m "Added first list of mailing lists in manage subscriptions"`

##Tutoriais
Os seguintes tutoriais são recomendados para consulta:

[Git - Guia Prático](https://www.youtube.com/watch?v=WVLhm1AMeYE)

[Tutorial Simples: Como usar Github](http://codexico.com.br/blog/linux/tutorial-simples-como-usar-o-git-e-o-github/)

[Comandos Básicos do Git](http://codexico.com.br/blog/linux/tutorial-simples-como-usar-o-git-e-o-github/)

[GitHub para Iniciantes](https://www.youtube.com/watch?v=WVLhm1AMeYE)

##Recomendações
###Nome de _branch_ funcionalidade:
O nome da _branch_ deve ser relevante a funcionalidade inserida. 

> Importante: **O nome de _branchs_ e _commits_ devem significativos e estarem em língua Inglesa.**

####Funcionalidade ligada a Caso de Uso 
Deve iniciar com identificador do respectivo caso de uso seguido de `_`e o nome do caso de uso escrito em UpperCamelCase. 
> Exemplo: `uc01_registerMember`

####Nome de _Branch_ para manutenção de ambiente 
Ajustes na manutenção de ambiente devem ser realizadas em uma(1) _branch_ específica chamada `maintenanceEnvironment`, isso inclui ajustes em banco de dados, ambiente java, IDE Eclipse, Vagrant, ajustes em métricas, etc.
> Exemplo: `maintenanceEnvironment` 