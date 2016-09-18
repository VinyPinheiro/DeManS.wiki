# Especificação de Caso de Uso
##1. UC02 - Fazer Login

***
###2. Descrição:
Valida a autenticação do membro mediante consulta do ID de usuário e senha cadastrados previamente no sistema.

###3. Atores:
CC - Conselho Consultivo.

###4. Precondição:
O cadastro deve ter sido previamente realizado e aprovado. 

###5. Pós-Condição:
Abrir a janela inicial do sistema.

###6. Regra de Negócio (Campos e Validação):

| **Campo** | **Tipo** | **Obrigatoriedade[RN1]** | **Valor** |
|---|---|---|---|
|ID|Inteiro|Sim||
|Senha|Password (de 6 a 20 caracteres)|Sim||

###7. Fluxo Principal: 
* O sistema solicita ID e senha ao ator CC;
* O CC informa seu ID;
* O CC informa a senha cadastrada;
* Os dados são validados no banco de dados do sistema;
* O acesso ao sistema é liberado;
* A janela inicial do sistema é iniciada;
* O caso de uso é encerrado.	

###8. Fluxos Alternativos
####8.1. Fluxo alternativo 1[FA1]:
* Não preencher algum campo obrigatório[RN1];
* Clicar em enviar;
* [M1].

####8.2. Fluxo alternativo 2[FA2]:
* Preencher o campo “ID” incorretamente;
* Preencher os demais campos corretamente;
* Clicar em enviar;
* [M2].

####8.3. Fluxo alternativo 3[FA3]:
* Preencher o campo “Senha” com uma senha diferente da cadastrada no banco de dados;
* Preencher os demais campos corretamente;
* Clicar em enviar;
* [M2].

###9. Mensagem: 

* [M1] Preencha os campos obrigatórios.
* [M2] ID e/ou senha inválido.