# Especificação de Caso de Uso
## UC02 - Fazer Login

***
###1. Descrição:
Valida a autenticação do membro mediante consulta do ID de usuário e senha cadastrados previamente no sistema.

###2. Atores:
CC - Conselho Consultivo.

###3. Precondição:
O cadastro deve ter sido previamente realizado e aprovado. 

###4. Pós-Condição:
Abrir a janela inicial do sistema.

###5. Regra de Negócio (Campos e Validação):

| **Campo** | **Tipo** | **Obrigatoriedade[RN1]** | **Valor** |
|---|---|---|---|
|ID|Inteiro|Sim||
|Senha|Password (de 6 a 20 caracteres)|Sim||

[RN2] ID não pode ser negativo

###6. Fluxo Principal: 
1. O sistema solicita ID e senha ao ator CC;
2. O CC informa seu ID;
3. O CC informa a senha cadastrada;
4. Clicar em enviar
5. Os dados são validados no banco de dados do sistema;
6. O acesso ao sistema é liberado;
7. A janela inicial do sistema é iniciada;
8. O caso de uso é encerrado.	

###7. Fluxos Alternativos
####7.1. Fluxo alternativo 1[FA1]:
* Não preencher algum campo obrigatório[RN1];

4.. Clicar em enviar;

5.. [M1].

####7.2. Fluxo alternativo 2[FA2]:
* Preencher o campo “ID” incorretamente[RN2];

3.. O CC informa a senha cadastrada;

4.. Clicar em enviar;

5.. [M2].

####7.3. Fluxo alternativo 3[FA3]:
* Preencher o campo “Senha” com uma senha diferente da cadastrada no banco de dados;

4.. Clicar em enviar;

5.. [M2].

###8. Mensagem: 

* [M1] Preencha os campos obrigatórios.
* [M2] ID e/ou senha inválido.