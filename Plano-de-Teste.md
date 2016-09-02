# 1. Objetivos

Esta secção descreve o plano de teste do software DeMolay Mangement System. Os objetivos do plano de teste são:
* Identificar informações existentes do projeto e os componentes de software que devem ser testados;
* Listar os requisitos de teste recomendados (nível alto);
* Recomendar e descrever as estratégias de teste a serem empregadas.

#2. Escopo
Este Plano de Teste é aplicado ao teste de todos os requisitos do DeMolay Mangement System, conforme definido no Documento de Visão, Especificações de Caso de Uso e Especificação Suplementar, buscando uma cobertura extensiva do código fonte e sua interface.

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

#### Teste de Ciclo de Negócio

#### Teste da Interface com o Usuário
* Verificar a facilidade de navegação utilizando um conjunto de amostras de telas.

#### Teste de Desempenho
* Verificar o tempo de resposta para login;
* Verificar o tempo de resposta para acesso ao Fluxo de Caixa.


#### Teste de Carga
*Verificar a resposta do sistema quando existir acessos simultâneos dos Membros;

#### Teste de Segurança e Controle de Acesso
* Verificar o Logon a partir de um PC local.
* Verificar o Logon a partir de um PC remoto.
* Verificar a segurança de Logon por meio de mecanismos de nome de usuário e senha.

#### Teste de Failover / Recuperação

#### Teste de Configuração

#### Teste de Instalação
#### Verificar instalação da parte servidor.
#### Verificar instalação da parte cliente.

# 4. Estratégia do Teste

As principais considerações para a estratégia de teste são as técnicas a serem utilizadas e o critério para saber quando o teste está concluído. Além das considerações fornecidas para cada teste a seguir, o teste deve ser executado apenas utilizando bancos de dados conhecidos e controlados, em ambientes protegidos.

#5. Tipos de Teste

###Teste de Integridade dos Dados e do Banco de Dados
|Seção do Plano de Teste| Descrição|
|---|---|
|Objetivo do Teste:|         |
|Técnica:|                   |
|Critérios de Conclusão:|    |
|Considerações Especiais:|   |

###Teste do Sistema
|Seção do Plano de Teste| Descrição|
|---|---|
|Objetivo do Teste:|         |
|Técnica:|                   |
|Critérios de Conclusão:|    |
|Considerações Especiais:|   |

###Teste de Ciclo de Negócio
|Seção do Plano de Teste| Descrição|
|---|---|
|Objetivo do Teste:|         |
|Técnica:|                   |
|Critérios de Conclusão:|    |
|Considerações Especiais:|   |

###Teste da Interface com o Usuário
|Seção do Plano de Teste| Descrição|
|---|---|
|Objetivo do Teste:|         |
|Técnica:|                   |
|Critérios de Conclusão:|    |
|Considerações Especiais:|   |

###Teste de Desempenho
|Seção do Plano de Teste| Descrição|
|---|---|
|Objetivo do Teste:|         |
|Técnica:|                   |
|Critérios de Conclusão:|    |
|Considerações Especiais:|   |

###Teste de Carga
|Seção do Plano de Teste| Descrição|
|---|---|
|Objetivo do Teste:|         |
|Técnica:|                   |
|Critérios de Conclusão:|    |
|Considerações Especiais:|   |

###Teste de Segurança e Controle de Acesso
|Seção do Plano de Teste| Descrição|
|---|---|
|Objetivo do Teste:|         |
|Técnica:|                   |
|Critérios de Conclusão:|    |
|Considerações Especiais:|   |

###Teste de Failover / Recuperação
|Seção do Plano de Teste| Descrição|
|---|---|
|Objetivo do Teste:|         |
|Técnica:|                   |
|Critérios de Conclusão:|    |
|Considerações Especiais:|   |

###Teste de Configuração
|Seção do Plano de Teste| Descrição|
|---|---|
|Objetivo do Teste:|         |
|Técnica:|                   |
|Critérios de Conclusão:|    |
|Considerações Especiais:|   |

###Teste de Instalação
|Seção do Plano de Teste| Descrição|
|---|---|
|Objetivo do Teste:|         |
|Técnica:|                   |
|Critérios de Conclusão:|    |
|Considerações Especiais:|   |

# 6. Ferramentas
As seguintes ferramentas serão empregadas para o teste do sistema:

| Quesito                                          | Ferramenta              | Versão      |    
|---|---|---|
|Gerenciamento de Teste                            |                         |             |
|Controle de Defeitos                              |                         |             |
|Teste Funcional                                   |                         |             |
|Teste de Desempenho                               |                         |             |
|Gerador de Perfil ou Monitor de Cobertura de Teste|                         |             | 
|Outras Ferramentas de Teste                       |                         |             |
|Gerenciamento de Projeto                          |                         |             |
|Ferramentas de DBMS                               |                         |             |






