##UC03 - Editar Membro
###1. Descrição:
Edita os dados de um Membro cadastrado no sistema.
###2. Atores:
Escrivão
###3. Precondição:
O Escrivão deve efetuar o login no sistema e selecionar um membro previamente cadastrado no sistema para efetuar alterações.
###4. Pós-condição:
Os dados do membro serão alterados no sistema.
##5. Fluxo Principal:
1. O Escrivão efetua o login no sistema;
2. Os dados de login são validados no banco de dados do sistema;
3. O Escrivão acessa a opção de editar dados de um membro;
4. O Escrivão seleciona um membro cadastrado;
5. O Escrivão altera os dados que deseja modificar;
6. O Escrivão salva suas modificações;
7. Os dados são alterados no banco de dados do sistema;
8. [M1];
9. O sistema retorna a página inicial do sistema;
10. O caso de uso é encerrado.

##6. Fluxos Alternativos
###6.1. Fluxo Alternativo 1[FA1]:
7.. Os dados não são alterados no banco de dados do sistema;

8.. [M2];

9.. O sistema retorna a página inicial do sistema;

10.. O caso de uso é encerrado.

###6.2. Fluxo Alternativo 1[FA2]:

6.. O Escrivão clica em "Cancelar" suas modificações;

7.. [M3];

8.. O sistema retorna a página inicial do sistema;

9.. O caso de uso é encerrado.

##7. Mensagem:
* [M1] Dados alterados com sucesso!
* [M2] Ocorreu um erro inesperado no sistema e seus dados não foram alterados. Tente novamente mais tarde!
* [M3] ATENÇÃO! Suas alterações não serão salvas.