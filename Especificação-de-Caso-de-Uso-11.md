## UC11 - Aprovar Membro

***
###1. Descrição:
Aprovar cadastros efetuados 

###2. Atores:
CC - Conselho Consultivo

###3. Precondição:
* CC deve estar logado
* Deve haver cadastros pendentes de aprovação

###4. Pós-Condição:
Deve ser salvo o CC que aprovou a solicitação

###5. Regra de Negócio (Campos e Validação):
Não há

###6. Fluxo Principal:
1.  CC acessa o sistema;
2.  CC clica na notificação de cadastros pendentes;
3.  O sistema apresenta uma lista de cadastros pendentes
4.  CC clica em Aprovar;
5.  [M1];
6.  Clica em Sim;
7.  [M2];
8.  O sistema recarrega a lista de cadastro pendentes;
9.  CC clica em voltar para página inicial
10. O caso de uso é encerrado.

###7. Fluxo Alternativo
####7.1. Fluxo alternativo 1[FA1]:
4..  CC clica em Recusar;


5..  [M3];

6..  Clica em Sim;

7..  [M4];

8..  O sistema recarrega a lista de cadastro pendentes;

9..  CC clica em voltar para página inicial

10.. O caso de uso é encerrado.

####7.1. Fluxo alternativo 2[FA2]:

8..  O sistema recarrega a lista de cadastro pendentes;

9..  Caso de Uso se inicia do passo 3

10.. O caso de uso é encerrado.

###8. Mensagem: 

* [M1] Tem certeza que deseja Aprovar o cadastro?
* [M2] Cadastro Aprovado!
* [M3] Tem certeza que deseja Recusar o cadastro?
* [M4] Cadastro Recusado.