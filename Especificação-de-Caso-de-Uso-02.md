# Especificação de Caso de Uso
## UC02 - Cadastrar Membro

***
### Descrição:
Criar um perfil com o armazenamento de dados pessoais. 

### Atores:
CC

### Precondição:
Não há

### Pós-Condição:
Abrir a janela inicial do sistema.

### Regra de Negócio (Campos e Validação):

| **Campo** | **Tipo** | **Obrigatoriedade** | **Valor** |
|---|---|---|---|
|ID|Inteiro|Sim||
|Nome|String (100 caracteres)|Sim|||
|Data de nascimento|Date|Sim|Mascara: xx/xx/xxxxx|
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
|Grau|SelectBox|Não|Iniciático ou Demolay ou -----|
|Situação|SelectBox|Sim|Demolay Ativo ou Sênior Demolay ou Demoley Irregular ou Demolay Inativo ou Maçom|

### Fluxo Principal:
* Preencher todos os campos obrigatórios;
* Clicar em enviar.

