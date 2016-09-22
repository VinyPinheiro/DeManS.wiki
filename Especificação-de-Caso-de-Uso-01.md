## UC01 - Cadastrar Membro

***
###1. Descrição:
Criar um perfil com o armazenamento de dados pessoais. 

###2. Atores:
CC - Conselho Consultivo

###3. Precondição:
Não há

###4. Pós-Condição:
Exibir mensagem [M4] e abrir a tela de login.

###5. Regra de Negócio (Campos e Validação):

| **Campo** | **Tipo** | **Obrigatoriedade[RN1]** | **Valor** |
|---|---|---|---|
|ID|Inteiro|Sim||
|Nome|String (100 caracteres)|Sim|||
|Data de nascimento|Date|Sim|Mascara: dia/mês/ano|
|Senha|Password (de 6 a 20 caracteres)|Sim||
|Confirmação de senha|Password (de 6 a 20 caracteres)|Sim||
|Cidade|String (50 caracteres) |Sim||
|Estado|String (50 caracteres) |Sim||
|CEP|String (9 caracteres)|Sim|Máscara: XXXXX-XXX|
|Bairro|String (50 caracteres) |Sim||
|Endereço|String (100 caracteres)|Sim||
|Número|Inteiro |Sim||
|Complemento|String (50 caracteres) |Não||
|Telefone|String (15 caracteres)|Sim|Máscara:(XX)XXXXX-XXXX ou (XX)XXXX-XXXX|
|Telefone dos pais|String (15 caracteres)|Sim|Máscara:(XX)XXXXX-XXXX ou (XX)XXXX-XXXX|
|Email|String(50 caracteres)|Sim|xxxxxxx@xxxxx.xxx|
|Grau|SelectBox|Não|Iniciático ou Demolay ou -----|
|Situação|SelectBox|Sim|Demolay Ativo ou Sênior Demolay ou Demoley Irregular ou Demolay Inativo ou Maçom|

[RN2] A senha deve conter no mínimo uma letra maiúscula, deve conter letras e números e não pode conter caracteres especiais (*$#@). 

[RN3] A senha e a confirmação de senha devem ser iguais.

###6. Fluxo Principal:
1. CC acessa o sistema para se cadastrar;
2. CC clica no tópico de cadastro;
3. CC preenche todos os campos obrigatórios;
4. Clicar em enviar;
5. Dados foram salvos no banco de dados;
6. [M4];
7. O sistema retorna a página de login;
8. O caso de uso é encerrado.

###7. Fluxos Alternativos 
####7.1. Fluxo alternativo 1[FA1]:
* Não preencher algum campo obrigatório[RN1];

4.. Clicar em enviar;

5.. [M1].

####7.2. Fluxo alternativo 2[FA2]:
* Preencher o campo “Senha” sem obedecer o mínimo de segurança[RN2];

3.. Preencher os demais campos corretamente;

4.. Clicar em enviar;

5.. [M2].

####7.3. Fluxo alternativo 3[FA3]:
* Preencher o campo “Senha” com uma senha diferente do campo “Confirmação de senha”[RN3];

3.. Preencher os demais campos corretamente;

4.. Clicar em enviar;

5.. [M3].

####7.4. Fluxo alternativo 4[FA4]:
1. CC acessa o sistema para se cadastrar;
2. CC clica no tópico de cadastro;
3. CC preenche todos os campos obrigatórios;
4. Clicar em enviar;
5. Dados não foram salvos no banco de dados;
6. [M5].
7. O sistema retorna à pagina de login

###8. Mensagem: 

* [M1] Preencha os campos obrigatórios.
* [M2] Senha muito fraca.
* [M3] Senhas diferem.
* [M4] Cadastro enviado para aprovação.
* [M5] Ocorreu um erro inesperado e seu cadastro não foi concluído. Tente novamente! 