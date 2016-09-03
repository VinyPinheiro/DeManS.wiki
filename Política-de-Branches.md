![#Política de Branches](https://github.com/VinyPinheiro/DeManS/blob/planoMedicoes/images/politica_branches.JPG)
##Repositório
O repositório DeMans utiliza do sistema distribuído de controle de versão de código pela facilidade de uso e distribuição do código, e disponibilidade de guias e manuais de utilização/instalação.

Nesse documento está presente alguns padrões adotados pelo projeto com objetivo de organizar e gerenciar os arquivos presentes no repositório e melhorar a infraestrutura do projeto.

##Comandos Principais
###Criar cópia de trabalho em repositório local:
 `git clone /caminho/para/o/repositório.git`
###Criação de uma nova branch:
 `git checkout -b nomeBranch`
###Mudar para uma branch existente:
 `git checkout nomeBranch`
###Conferir branch local:
 `git branch`
###Atualizar repositório local:
 `git pull origin nomeBranch`
###Verificar alterações realizadas:
 `git status`
###Adicionar alterações realizadas em um commit:
 `git add arquivos.java`
###Adicionar mensagem no commit:
 `git commit -m "Creating models" --author autor@email.com`
###Adicionar commit no repositório remoto:
 `git push origin nomeBranch`

##Política de Branches
O repositório DeMans será dividido em duas branchs principais e n branchs de funcionalidades. A branch mais estável é a denominada **master** onde estará a versão testada e com qualidade aceitável da aplicação. Em seguida, há a branch **devel** que objetiva-se armazenar o código integrado já construído para avaliação da cobertura de testes e qualidade do código. Caso esteja aceitável, após a revisão o código da _master_ será atualizado com o da _devel_. As branchs de funcionalidades serão abertas com um objetivo específico e, após sua elaboração, o código produzido deverá ser atualizado na _devel_ para revisão.

###Branches

A equipe ficará responsável por revisar o código da **devel** e atualizar o código da **master**. Entre os critérios que devem ser avaliados constam a cobertura de teste do código, análise de métricas de qualidade e eventuais divergentes entre o programa e a convenção de código da linguagem.

##Tutoriais
Os seguintes tutoriais são recomendados para consulta:

[Git - Guia Prático](https://www.youtube.com/watch?v=WVLhm1AMeYE)

[Tutorial Simples: Como usar Github](http://codexico.com.br/blog/linux/tutorial-simples-como-usar-o-git-e-o-github/)

[Comandos Básicos do Git](http://codexico.com.br/blog/linux/tutorial-simples-como-usar-o-git-e-o-github/)

[GitHub para Iniciantes](https://www.youtube.com/watch?v=WVLhm1AMeYE)

##Recomendações
###Nome de branch funcionalidade:
O nome da branch deve ser significativo a funcionalidade inserida. 
####Funcionalidade ligada a Caso de Uso 
Deve iniciar com identificador do respectivo caso de uso seguido de `_`e o nome do caso de uso escrito em UpperCamelCase. 
Exemplo: `uc01_cadastroMembro`

####Nome de Branch manutenção de ambiente 
Ajustes na manutenção de ambiente devem ser realizadas em uma(1) branch específica chamada `maintenanceEnvironment`, isso inclui ajustes em banco de dados, ambiente java, IDE Eclipse, Vagrant, ajustes em medições, etc.
