#Especificação de Caso de Uso
##UC03 - Editar Membro
###Descrição:
Edita os dados de um Membro cadastrado no sistema.
###Atores:
Escrivão
###Precondição:
O Escrivão deve efetuar o login no sistema e selecionar um membro previamente cadastrado no sistema para efetuar alterações.
###Pós-condição:
Os dados do membro serão alterados no sistema.
##Fluxo Principal:
* O Escrivão efetua o login no sistema;
* Os dados de login são validados no banco de dados do sistema;
* O Escrivão acessa a opção de editar dados de um membro;
* O Escrivão seleciona um membro cadastrado;
* O Escrivão altera os dados que deseja modificar;
* O Escrivão salva suas modificações;
* Os dados são alterados no banco de dados do sistema;
* [M1];
* O sistema retorna a página inicial do sistema;
* O caso de uso é encerrado.

##Fluxos Alternativos
###Fluxo Alternativo 1[FA1]:
* O Escrivão efetua o login no sistema;
* Os dados de login são validados no banco de dados do sistema;
* O Escrivão acessa a opção de editar dados de um membro;
* O Escrivão seleciona um membro cadastrado;
* O Escrivão altera os dados que deseja modificar;
* O Escrivão salva suas modificações;
* Os dados não são alterados no banco de dados do sistema;
* [M2];
* O sistema retorna a página inicial do sistema;
* O caso de uso é encerrado.

###Fluxo Alternativo 1[FA2]:
* O Escrivão efetua o login no sistema;
* Os dados de login são validados no banco de dados do sistema;
* O Escrivão acessa a opção de editar dados de um membro;
* O Escrivão seleciona um membro cadastrado;
* O Escrivão altera os dados que deseja modificar;
* O Escrivão clica em "Cancelar" suas modificações;
* [M3];
* O sistema retorna a página inicial do sistema;
* O caso de uso é encerrado.

##Mensagem:
* [M1] Dados alterados com sucesso!
* [M2] Ocorreu um erro inesperado no sistema e seus dados não foram alterados. Tente novamente mais tarde!
* [M3] ATENÇÃO! Suas alterações não serão salvas.