![Plano de Gerência de Configuração](https://raw.githubusercontent.com/wiki/VinyPinheiro/CapGama/images/cabecalho_planoGerenciaConfiguracao.PNG)

##1 Introdução
O Plano de Gerência de Configuração do DeMans apresenta todas as tarefas do Gerenciamento de Configuração e Mudanças no projeto, para garantir a sua integridade e o mantendo o domínio das mudanças ocorridas durante o desenvolvimento. Nesse documento detalha-se toda a infraestrutura utilizada nesse projeto.

### 1.1 Definições, Acrônimos e Abreviações
|Termo   |Significado                                                                             |
|--------|----------------------------------------------------------------------------------------|  
|Baseline|Conjunto de itens de configuração que conseguiram um estado comprovado de estabilidade. |                 
|GC      |Gerência de Configuração                                                                |                                                            
|IDE     |Ambiente de Desenvolvimento Integrado (_Integrated Development Environment_)            | 
|JSE     |Java Standard Edition                                                     |  
|CR      |Solicitação de Mudança (_Change Request_)                                                |  


##2 Organização

###2.1 Identificação dos documentos
Todos os artefatos produzidos devem manter o nome seguindo o titulo do artefato sem abreviação.
Ex:`Plano de Gerência de Configuração`.
Os únicos artefatos que podem ter abreviação são os `Casos de Uso`. Nesse caso o nome do artefato deverá ser: `UC<Número> - <Nome do caso de uso>`.

###2.2 Localização dos Artefatos
Todos os artefatos devem estar localizados nesta wiki e dentro de sua categoria. As categorias são:
* Contexto: Artefatos que definam o contexto do Software.
* Documentos de análise: Artefatos para análise que modelam o problema e definem o domínio.
* Especificação de Caso de Uso: Artefatos de Especificações de caso de uso(UCXX).
* Documentos de Projeto: Artefatos que modelam o problema e os padrões para as atividades de criação.

###2.3 Versão dos Artefatos
O versionamento dos artefatos será feito exclusivamente pelo próprio Serviço de Web Hosting Compartilhado Github, onde cada alteração deve ser feita direto no artefato na wiki. 

###2.4 Baseline do Projeto

A baseline será gerada a cada fim de iteração do projeto, tendo assim um incremento no numero da versão do sistema `1.0`, no caso de atualizações e correções de erros em versões passadas, deve-se utilizar o código da versão anterior sendo que o digito após o "ponto" deve ser acrescido um `1.1`.

###2.5 Branches
Essa seção determina as políticas de branchs utilizada no processo.

* Só poderá ser criadas branchs relacionadas a casos de usos à serem implementados ou para mudanças no sistema;
* O nome da branch deve seguir o modelo `uc<número do caso de uso em dois digitos>_<nome do caso de uso>` ou `cr<número da _milestone_>_<número da issue>_<nome da _issue_>`.
Obs.: Se o nome do caso de uso/mudanças no sistema conter espaços, estes devem ser substituídos por `underline` e todas as letras devem ser minúsculas.
 

##3. Controle de Mudança

###3.1 Milestones
As solicitações de mudanças devem ser criadas através de _issues_ disponibilizadas neste repositório. Deve ser criada uma _milestone_ com o título `<CRXX>`, a descrição deve conter a informação de quais casos de uso essa _milestone_ irá afetar e deve haver uma data limite para conclusão.

###3.2 Issues
Após a criação da _milestone_, deve ser criado uma _issue_ para cada solicitação de alteração. Cada _issue_ deve ter um título simples que dite a mudança. Na descrição deve haver:
* Data da Solicitação;
* Data da Aprovação;
* Quem aprovou a alteração;
* Especificação da alteração. 

A _issue_ deve ser ligada a sua _milestone_. O uso da _milestone_ é para agrupar algumas solicitações em um pacote de alterações com prazo de entrega.

##4. Commits

###4.1 Casos de uso
Os nomes dos commits devem ser relevantes ao conteúdo inserido ou retirado do repositório. Devem ser inscritos em língua Inglesa e conteúdo significativo, suficiente para identificação do que e onde houve alteração de código.
> Exemplo: ` git commit -m "Added first list of mailing lists in manage subscriptions"`

###4.2 Solicitação de Mudanças
Deve seguir o tópico 4.1 e no conteúdo do _commit_ e deve haver o código da _issue_ gerado pelo Github.
> Exemplo: ` git commit -m "issue #X Added first list of mailing lists in manage subscriptions"`

##5. Ferramentas
A tabela abaixo descreve as ferramentas que serão utilizadas no desenvolvimento do DeManS.

|Ferramenta   |Descrição                                                                             |
|-------------|--------------------------------------------------------------------------------------|  
|Eclipse Neon | IDE utilizada para para desenvolver a aplicação                                      |
|MySql 5.5    | Base de dados do sistema                                                             |
|JSE 1.8      | Compilador Java                                                                      |
|Maven        | Configuração de dependências do software                                             |
|TomCat 7     | Servidor do software                                                                 |
|Travis CI    | Integração Contínua                                                                  |
|WhatsApp     | Comunicação da Equipe                                                                |
|Google Drive | Armazenamento do material de apoio à equipe                                          |