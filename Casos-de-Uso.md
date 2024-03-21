
![Diagrama](https://github.com/RafaelGMMachado/ModelagemDeSoftware/blob/main/Projeto1/Diagramas/CasosDeUso/UseCaseDiagramProjeto1.jpg)

| **Identificação**     | **UC_01 - Consultar** |
| ---	                | ---	                                            |
| Função                | Consultar se Livro está cadastrado                |	
| Atores                | Aluno, Funcionário                                |
| Pré-Condição  	| ?     |
| Pós-Condições  	| Aluno ou Funcionário ter as informações dos livros|

### Fluxo Principal:
~~~
1. Aluno ou Funcionário informa o nome, autor ou código de livro desejado.
2. Sistema retornar informações solicitadas.
~~~
---

| **Identificação**     | **UC_02 - Autenticação**                          |
| ---	                | ---	                                            |
| Função                | Autentica funcionário ou aluno                    |	
| Atores                | Aluno, Funcionário                                |
| Pré-Condição  	| Ator estar previamente cadastrado no sistema      |
| Pós-Condições  	| Ator estar autenticado para uso do sistema        |

### Fluxo Principal:
~~~
1. Ator informa RA e senha 
2. Sistema verifica as informações inseridas [FS001] 
3. Sistema autoriza login.
~~~
### Fluxo Secundário:
~~~
1. Informações de login inválidas
2. Sistema nega o login
~~~
---

| **Identificação**     | **UC_03 - Renovação**                              |
| ---	                | ---	                                             |
| Função                | Renovar Empréstimo                                 |	
| Atores                | Aluno                                              |
| Pré-Condição  	| Estar autenticado [UC_02]. Ter um livro emprestado.|
| Pós-Condições  	| Aluno ter o período de empréstimo renovado         |

### Fluxo Principal:
~~~
1. Aluno realiza autenticação [UC_02] 
2. Aluno informa o livro que deseja renovar 
3. Sistema verifica se é possível realizar a renovação [FS001]
4. Período de empréstimo renovado.
~~~
### Fluxo Secundário:
~~~
1. Sistema verifica que não é possível renovar o livro
2. Sistema solicita devolução.
~~~
---
| **Identificação**     | **UC_04 - Pagar Multa** |
| ---	                | ---	                                              |
| Função                | Aluno realiza pagamento da multo do empréstimo      |	
| Atores                | Aluno, Adquirente                                   |
| Pré-Condição  	| Estar autenticado [UC_02]. Ter uma multa para pagar.|
| Pós-Condições  	| Multa removida do nome do aluno                     |

### Fluxo Principal:
~~~
1. Aluno realiza autenticação [UC_02]
2. Aluno paga a multa.
3. Adquirente recebe o pagamento.
4. Adquirente informa ao sistema que o pagamento foi realizado.
5. Sistema remove a multa a pagar.
~~~
---
| **Identificação**     | **UC_05 - Devolução**                                         |
| ---	                | ---	                                                        |
| Função                | Registra devolução da Cópia do Empréstimo                     |	
| Atores                | Aluno, Funcionário                                            |
| Pré-Condição  	| Funcionário estar autenticado [UC_02]. Ter um livro emprestado|
| Pós-Condições  	| Livro volta ao inventário                                     |

### Fluxo Principal:
~~~
1. Funcionário recebe o livro do Aluno.
2. Funcionário solicita autenticação do aluno.
3. Aluno realiza autenticação [UC_02] [FS001].
4. Funcionário registra o livro como devolvido.
5. Sistema processa o registo.
~~~
---
| **Identificação**     | **UC_06 - Empréstimo**                            |
| ---	                | ---	                                            |
| Função                | Realiza o empréstimo da Cópia                     |	
| Atores                | Aluno, Funcionário                                |
| Pré-Condição  	| Funcionário estar autenticado [UC_02]             |
| Pós-Condições  	| Livro emprestado para o Aluno                     |

### Fluxo Principal:
~~~
1. Funcionário recebe o livro do Aluno.
2. Funcionário solicita autenticação do aluno
3. Aluno realiza autenticação [UC_02] [FS001].
4. Funcionário registra o livro como emprestado.
5. Sistema processa o registo.
~~~
---
| **Identificação**     | **UC_07** - Atualizar|
| ---	                | ---	                                                                         |
| Função                | Atualiza Inventário                                                           |	
| Atores                | Funcionário                                                                    |
| Pré-Condição  	| Funcionário estar autenticado [UC_02]. Livro cadastrado no sistema             |
| Pós-Condições  	| Livro emprestado para o Aluno                                                  |

### Fluxo Principal:
~~~
1. Funcionário seleciona livro desejado.
2. Atualiza informação de inventário no sistema.
3. Sistema aplica atualizações.
~~~
---
| **Identificação**     | **UC_08** - Cadastro|
| ---	                | ---	                                            |
| Função                | Cadastra tanto usuários quanto livros             |	
| Atores                | Funcionário, API Livros                           |
| Pré-Condição  	| Funcionário estar autenticado [UC_02]             |
| Pós-Condições  	| Item cadastrado                                   |

### Fluxo Principal:
~~~
1. Funcionário deseja cadastrar um usuário ou um livro.
~~~
---
| **Identificação**     | **UC_09** - Cadastro -> Usuário|
| ---	                | ---	                                            |
| Função                | Cadastro de Usuário                               |	
| Atores                | Aluno, Funcionário                                |
| Pré-Condição  	| Um aluno que precisa ser cadastrado               |
| Pós-Condições  	| Aluno cadastrado                                  |

### Fluxo Principal:
~~~
1. Aluno solicita cadastro.
2. Funcionário realiza cadastro por meio do RA.
3. Funcionário solicita definição de senha para aluno.
4. Aluno define senha.
5. Sistema cadastra o aluno.
~~~
---
| **Identificação**     | **UC_10** - Cadastro -> Livros|
| ---	                | ---	                                            |
| Função                | Cadastro de Livro                                 |	
| Atores                | Funcionário, API Livros                           |
| Pré-Condição  	| Um livro que precisa ser cadastrado               |
| Pós-Condições  	| Livro cadastrado                                  |

### Fluxo Principal:
~~~
1. Funcionário insere ISBN do livro.
2. Sistema solicita informações sobre o livro para a API Livros.
3. API Livros retorna informações para o sistema.
4. Livro consta no inventário da biblioteca.
~~~