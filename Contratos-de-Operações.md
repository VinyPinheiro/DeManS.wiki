#Contratos de Operações

##Descrição 

###**Operação:** cadastrarMembro(nome, id, telefone, telefonePais, dataNascimento, grau, situacao)

**Referências cruzadas:** Caso de Uso: Administrar Membro

**Pré-condições:**
* Estar logado com permissão de diretor. 

**Pós-condições:** 
* Os dados cadastrais do novo membro foram enviados para salvar no banco de dados.
* O banco de dados retorna a confirmação de gravação de persistência no banco.
* O sistema apresenta mensagem de gravação dos dados ao usuário.

###**Operação:** editarMembro(nome, id, telefone, telefonePais, dataNascimento, grau, situacao)

**Referências cruzadas:** Caso de Uso: Administrar Membro

**Pré-condições:** 
* Estar logado com permissão de diretor. 

**Pós-condições:** 
* Os novos dados cadastrais do membro foram enviados para salvar no banco de dados.
* O banco de dados retorna a confirmação de gravação de persistência no banco.
* O sistema apresenta mensagem de gravação dos dados ao usuário.
 


###**Operação:** excluirMembro(atividade)

**Referências cruzadas:** Caso de Uso: Administrar Membro

**Pré-condições:**
* Estar logado com permissão de diretor. 

**Pós-condições:** 
* Os dados do membro foram excluídos da base de dados.
* O membro excluído não fará mais parte da instância de membros. 

###**Operação:** visualizarMembro(id)

**Referências cruzadas:** Caso de Uso: Visualizar Membro

**Pré-condições:**
* Estar logado.
* Existir uma instância de membro previamente criada.

**Pós-condições:** 
...
