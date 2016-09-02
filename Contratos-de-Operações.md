#Contratos de Operações

##Descrição 

###**Operação:** cadastrarMembro(nome,descricao,projeto,dataInicio,dataFim,responsaveis)

**Referências cruzadas:** Caso de Uso: Criar Atividade

**Pré-condições:**
* Estar logado. 
* Selecionar uma instância de processo.

**Pós-condições:** 
* Uma instância de atividade foi criada.
* Uma instância de atividade foi vinculado ao processo.
* Uma instância de cronograma poderá ser gerada a partir das datas das atividades.
* Uma instância de usuário poderá ser vinculada à uma instância de atividade.

###**Operação:** editarAtividade(nome,descricao,projeto,dataInicio,dataFim,responsaveis)

**Referências cruzadas:** Caso de Uso: Criar Atividade

**Pré-condições:** 
* Haver uma instância de atividade previamente criada.
* Ser dono do processo cuja atividade pertence.


**Pós-condições:** 
* A instância de atividade foi alterada.
* As datas da atividade foram alteradas no cronograma.
 


###**Operação:** excluirAtividade(atividade)

**Referências cruzadas:** Caso de Uso: Criar Atividade

**Pré-condições:**
* Estar logado.
* Haver uma instância de atividade previamente criada.
* Ser dono do processo cuja atividade pertence.

**Pós-condições:** 
* A instância de atividade foi excluída.
* Os usuários responsáveis por aquela instância de atividade não podem visualizar o processo se não estiverem designados à outras instâncias de atividade.
* A de atividade excluída nao fará mais parte da instância de cronograma de atividades 

###**Operação:** designarResponsavelDeAtividade(atividade)

**Referências cruzadas:** Caso de Uso: Criar Atividade

**Pré-condições:** 
* Estar logado.
* Ser dono do processo cuja atividade pertence.
* Haver uma instância de atividade previamente criada.

**Pós-condições:** 
* Uma instância de usuário foi designada como responsável para a atividade.
* O usuário responsável pela atividade terá as datas da atividade incluídas em seu cronograma.
* O usuário responsável pela atividade poderá finalizar a atividade.

###**Operação:** finalizarAtividade(atividade)

**Referências cruzadas:** Caso de Uso: Criar Atividade

**Pré-condições:**
* Estar logado.
* Existir uma instância de atividade previamente criada.
* Ser responsável pela atividade em questão.

**Pós-condições:** 
* Uma mudança no atributo status da atividade foi alterada.
* As datas da atividade em questão foram retiradas do cronograma.
