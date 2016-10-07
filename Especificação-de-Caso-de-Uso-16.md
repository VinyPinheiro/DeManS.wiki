# Especificação de Caso de Uso
## UC16 - Visualizar Membro

***
###1. Descrição:
Apresentar os dados de um membro através de pesquisa por parte do nome ou por ID.

###2. Atores:
CC - Conselho Consultivo.

###3. Precondição:
CC deve estar logado.

###4. Pós-Condição:
Apresentar dados de um membro.

###5. Regra de Negócio (Campos e Validação):

| **Campo** | **Tipo** | **Obrigatoriedade[RN1]** | **Valor** |
|---|---|---|---|
|Parte do nome|String    |Não||
|ID           |Inteiro   |Não||

[RN2] O ID não pode conter número negativo ou igual a 0.

[RN3] Só pode ser pesquisado por `Parte do Nome` depois de fornecer no mínimo 3 caracteres.

[RN4] Ou o campo ´ID´ ou ´Parte do nome´ devem estar preenchidos.


###6. Fluxo Principal: 
1. CC clica em visualizar dados de membros;
2. CC preenche o campo ´Parte do nome´;
3. CC clica em Pesquisar;
4. O sistema retorna uma lista(ID e Nome) com usuários que coincidem com parte do nome digitada;
5. CC clica no nome do usuário que deseja ver os dados;
6. Sistema abre uma página com os dados cadastrais deste membro;
7. O caso de uso se encerra.	

###7. Fluxos Alternativos
####7.1. Fluxo alternativo 1[FA1]:
2.. CC preenche o campo ´ID´;

3.. CC clica em Pesquisar;

6.. Sistema abre uma página com os dados cadastrais deste membro;

7.. O caso de uso se encerra.	

####7.2. Fluxo alternativo 2[FA2]:
* Não encontrar nenhuma correspondência;

3.. Clicar em Pesquisar;

4.. Apresentar mensagem [M1];

5.. O caso reinicia do passo 2.

####7.3. Fluxo alternativo 3[FA3]:
* Não preencher nenhum dos campos de pesquisa[RN04];

3.. Clicar em Pesquisar;

4.. Apresentar mensagem [M2];

5.. O caso reinicia do passo 2.

####7.4. Fluxo alternativo 4[FA4]:
* Preencher ID inválido[RN02];

2.. CC preenche o campo ´ID´;

3.. CC clica em Pesquisar;

4.. Apresentar mensagem [M3];

5.. O caso reinicia do passo 2.


####7.5. Fluxo alternativo 5[FA5]:
* Preencher `Parte do nome` com menos que 3 caracteres[RN3];

3.. Clicar em Pesquisar;

4.. Apresentar mensagem [M4];

5.. O caso reinicia do passo 2.

###8. Mensagem: 

* [M1] Nenhum membro encontrado.
* [M2] Preencha um dos campos de pesquisa.
* [M3] O ID não pode ser negativo.
* [M4] Digite ao menos 3 letras.
