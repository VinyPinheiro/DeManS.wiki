# 1. Objetivos

Esta secção descreve o plano de teste do software DeMolay Mangement System. Os objetivos do plano de teste são:
* Identificar informações existentes do projeto e os componentes de software que devem ser testados;
* Listar os requisitos de teste recomendados (nível alto);
* Recomendar e descrever as estratégias de teste a serem empregadas.

#2. Escopo
Este Plano de Teste é aplicado ao teste de todos os requisitos do DeMolay Management System, conforme definido no Documento de Visão, Especificações de Caso de Uso e Especificação Suplementar, buscando uma cobertura extensiva do código fonte e sua interface.

#3. Requisitos do Teste

A lista a seguir identifica os itens que foram identificados como alvos do teste. Essa lista representa o que será testado. Detalhes sobre cada teste serão determinados posteriormente à medida que os Casos de Teste forem identificados e os Scripts de Teste forem desenvolvidos.

#### 3.1. Teste de Integridade dos Dados e do Banco de Dados
* Verificar acesso ao Banco de Dados;
* Verificar interrupção durante atualizações de dados;
* Verificar a recuperação correta de atualizações dos dados do banco de dados.

#### 3.2. Teste do Sistema
* Verificar Caso de Uso Login; 
* Verificar Caso de Uso Administrar Ata;
* Verificar Caso de Uso Administrar Membro;
* Verificar Caso de Uso Administrar Frequência;
* Verificar Caso de Uso Administrar Fluxo de Caixa;
* Verificar Caso de Uso Administrar Arquivos de Instrução e Trabalhos Ritualísticos;
* Verificar Caso de Uso Administrar Agenda;
* Verificar Caso de Uso Administrar Planejamento de Gestão;
* Verificar Caso de Uso Administrar Relatórios de Comissão;
* Verificar Caso de Uso Recebimento de Caixa;
* Verificar Caso de Uso Controlar Sindicâncias;
* Verificar Caso de Uso Visualizar Agenda;
* Verificar Caso de Uso Visualizar Plano de Gestão;
* Verificar Caso de Uso Visualizar Relatórios de Comissão;
* Verificar Caso de Uso Visualizar Dados de Membros;
* Verificar Caso de Uso Visualizar Arquivos Ritualísticos;
* Verificar Caso de Uso Visualizar Fluxo de Caixa;
* Verificar Caso de Uso Visualizar Ata;
* Verificar Caso de Uso Visualizar Histórico de Relatórios;

#### Teste da Interface com o Usuário
* Verificar a facilidade de navegação utilizando um conjunto de amostras de telas.

#### Teste de Segurança e Controle de Acesso
* Verificar a segurança de Logon por meio de mecanismos de nome de usuário e senha.

# 4. Estratégia do Teste

As principais considerações para a estratégia de teste são as técnicas a serem utilizadas e o critério para saber quando o teste está concluído. Além das considerações fornecidas para cada teste a seguir, o teste deve ser executado apenas utilizando bancos de dados conhecidos e controlados, em ambientes protegidos.

#5. Tipos de Teste

###Teste de Integridade dos Dados e do Banco de Dados
|Seção do Plano de Teste| Descrição|
|---|---|
|Objetivo do Teste:| Garantir que os métodos e processos de acesso ao banco de dados funcionam apropriadamente e sem corrupção dos dados.         |
|Técnica:| 1.  Invocar cada método e processo de acesso ao banco de dados, alimentando cada um com dados ou requisições de dados válidos e inválidos.  2. O banco de dados para garantir que os dados foram populados como pretendido, que todos os eventos do banco de dados ocorreram apropriadamente, ou revisar os dados retornados para garantir que os dados corretos foram recuperados pelas razões corretas.        |
|Critérios de Conclusão:| Todos os métodos e processos de acesso à base de dados funcionam como projetados e sem nenhuma corrupção de dados.          |
|Considerações Especiais:| O teste pode necessitar de um ambiente de desenvolvimento ou drivers de SGBD para inserir ou modificar os dados diretamente nas base de dados.  |

###Teste do Sistema
|Seção do Plano de Teste| Descrição|
|---|---|
|Objetivo do Teste:| Garantir a funcionalidade apropriada do alvo do teste, incluindo navegação, entrada de dados, processamento, e recuperação.|
|Técnica:| Executar cada caso de uso, fluxo de caso de uso, usando dados válidos e inválidos, para verificar o seguinte: * Os resultados esperados ocorrem quando dados válidos são usados; * As mensagens de erro ou aviso apropriadas são exibidas quando dados inválidos são usados; * Cada regra de negócio é aplicada apropriadamente. |
|Critérios de Conclusão:| * Todos os testes planejados foram executados.* Todos os defeitos identificados foram tratados. |
|Considerações Especiais:|   |

###Teste da Interface com o Usuário
|Seção do Plano de Teste| Descrição|
|---|---|
|Objetivo do Teste:|Verificar o seguinte: * A navegação através dos alvos de teste reflete as funções e os requisitos do negócio apropriadamente, incluindo janela-a-janela, campo-a-campo, e o uso de métodos de acesso (tecla tab, movimentos do mouse, teclas aceleradoras). * Objetos e características da janela, tais como menus, tamanho, posição, estado e foco conformam-se aos padrões.    |
|Técnica:| Criar ou modificar os testes para cada janela para verificar a navegação e os estados de objeto apropriados para cada janela e objetos da aplicação. |
|Critérios de Conclusão:| É verificado que cada janela permanece consistente com a versão de comparação ou dentro de padrões aceitáveis. |
|Considerações Especiais:|   |

###Teste de Segurança e Controle de Acesso
|Seção do Plano de Teste| Descrição|
|---|---|
|Objetivo do Teste:|• Segurança do Nível de Aplicação:  Verifique que um ator pode acessar apenas aquelas funções ou dados para os quais o seu tipo de usuário tem permissão. • Segurança do Nível de Sistema:  Verifique que apenas aqueles atores com acesso ao sistema e aplicações têm permissão de acessá-los.     |
|Técnica:| • Segurança do Nível de Aplicação:  Identifique e liste cada tipo de usuário e as funções ou dados para os quais cada tipo tem permissão. • Crie testes para cada tipo de usuário e verifique cada permissão criando transações específicos para cada tipo de usuário. • Modifique o tipo de usuário e repita os testes para os mesmos usuários. Em cada caso, verifique que funções ou dados adicionais estão corretamente disponíveis ou negados. |
|Critérios de Conclusão:| Para cada tipo de ator conhecido as funções ou dados apropriados estão disponíveis, e todas as transações funcionam como esperado e rodam nos Testes de Função anteriores.   |
|Considerações Especiais:|    |

# 6. Ferramentas
As seguintes ferramentas serão empregadas para o teste do sistema:

| Quesito                                          | Ferramenta              | Versão      |    
|---|---|---|
|Gerenciamento de Teste                            |                         |             |
|Controle de Defeitos                              |                         |             |
|Teste Funcional                                   | Selenium                | 3.0.0       |
|Gerador de Perfil ou Monitor de Cobertura de Teste| Cobertura               | 2.1.1       | 
|Outras Ferramentas de Teste                       | JUnit                   |             |
|Gerenciamento de Projeto                          | Google Drive            |             |
|Ferramenta de SGBD                                | phpMyAdmin              | 4.6.4       |






