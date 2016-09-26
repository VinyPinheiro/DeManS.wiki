# Especificação de Caso de Uso
## UC21 - Administrar Nominata

***
###1. Descrição:
Registrar o cargo de cada membro do capítulo na gestão.

###2. Atores:
MC

###3. Precondição:
MC deve estar logado

###4. Pós-Condição:
Não há

###5. Regra de Negócio (Campos e Validação):

| **Campo** | **Tipo** | **Obrigatoriedade[RN1]** | **Valor** |
|---|---|---|---|
|Nome         |SelectBox       |Não  |Todos os atores Membros que tem como status ativo|

[RN2] Deve haver um SelectBox para cada cargo

[RN3] Os cargos de Mestre Conselheiro, 1º e 2º Conselheiro não podem ficar vazios.

[RN4] Um membro não pode ocupar mais de um cargo.


###6. Fluxo Principal: 
1. MC clica em `Administrar Capítulo`;
2. MC clica em `Nominata`;
3. MC Seleciona a opção que deseja [FA1][FA2]
4. MC clica em salvar.
5. Salva os dados no banco de dados
6. [M1]
7. O caso de uso se encerra.	

###7. Fluxos Alternativos
####7.1. Fluxo alternativo 1[FA1]
* Cadastrar:

3.1. O sistema abre uma nova ata com todos os cargos em branco e com data para o semestre subsequente[RN2]

3.2. MC seleciona os cargos de cada membro

####7.2. Fluxo alternativo 2[FA2] 
* Alterar:

3.1. O sistema abre uma nova ata com todos os cargos já preenchidos[RN2]

3.2. MC atualiza os cargos dos membros que desejar

####7.3. Fluxo alternativo 3[FA3]:
* Não preencher um dos cargos obrigatórios

4.. MC clica em salvar.

5.. [M2]

6.. O caso de uso reinicia do passo 3.1

####7.4. Fluxo alternativo 4[FA4]:
* O mesmo membro estiver em mais de um cargo

4.. MC clica em salvar.

5.. [M3]

6.. O caso de uso reinicia do passo 3.1

###8. Mensagem: 

* [M1] Salvo com sucesso
* [M2] Por favor preencha os cargos obrigatórios (Mestre Conselheiro, 1º e 2º Conselheiro)
* [M3] Um membro só pode ter um único cargo, verifique os cargos de <cargos com mesmo membro>
