![Contratos de Operação](https://raw.githubusercontent.com/wiki/VinyPinheiro/CapGama/images/contratosOperacao.PNG)

##Definição 
Um contrato especifica o comportamento esperado para uma operação correspondente a um evento do sistema. Contratos de operação são uma forma de descrever as mudanças nos objetos de domínio, devido a alterações em objetos de domínio durante a execução de um caso de uso. 
Neste projeto, apenas operações consideradas críticas terão seu respectivo contrato de operação.

##Contratos de Operação
###**Operação:** Cadastrar Membro (CO01)

**Referências cruzadas:** Caso de Uso: [Cadastrar Membro (UC01)](https://github.com/VinyPinheiro/DeManS/wiki/Especifica%C3%A7%C3%A3o-de-Caso-de-Uso-01).

**Pré-condições:**
* O membro estar autenticado no sistema.
* Ter uma instância _member_ já criada.

**Pós-condições:** 
* Os dados cadastrais do novo membro foram enviados para salvar no banco de dados.
* O banco de dados retorna a confirmação de gravação de persistência no banco.
* O sistema apresenta mensagem de gravação dos dados ao usuário.
* O atributo quantidade de membros é atualizado automaticamente.

###**Operação:** Editar Membro (CO02)

**Referências cruzadas:** Caso de Uso: [Cadastrar Membro (UC01)](https://github.com/VinyPinheiro/DeManS/wiki/Especifica%C3%A7%C3%A3o-de-Caso-de-Uso-01) e [Editar Membro (UC03)](https://github.com/VinyPinheiro/DeManS/wiki/Especifica%C3%A7%C3%A3o-de-Caso-de-Uso-03).

**Pré-condições:** 
* Estar autenticado no sistema com permissão de Escrivão. 
* Haver uma instância de _Member_ previamente criada.

**Pós-condições:** 
* Os novos dados cadastrais do membro foram enviados para salvar no banco de dados.
* O banco de dados retorna a confirmação de gravação de persistência no banco.
* O sistema apresenta mensagem de gravação dos dados ao usuário.
 