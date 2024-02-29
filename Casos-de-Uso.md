| **Identificação**     | **UC_01** |
| ---	                | ---	                                            |
| Função                | Consultar Livro                                   |	
| Atores                | Aluno, Funcionário                                |
| Pré-Condição  	| ?     |
| Pós-Condições  	| Aluno ou Funcionário ter as informações dos livros|

### Fluxo Principal:
~~~
1. Aluno ou Funcionário informa o nome, autor ou código de livro desejado.<br>
2. Sistema retornar informações solicitadas.
~~~


| **Identificação**     | **UC_02**                                         |
| ---	                | ---	                                            |
| Função                | Autenticação                                      |	
| Atores                | Aluno, Funcionário                                |
| Pré-Condição  	| Ator estar previamente cadastrado no sistema      |
| Pós-Condições  	| Ator estar autenticado para uso do sistema        |

### Fluxo Principal:
~~~
1. Ator informa RA e senha <br>
2. Sistema verifica as informações inseridas [FS001] <br>
3. Sistema autoriza login.
~~~
### Fluxo Secundário:
~~~
1. Informações de login inválidas
2. Sistema nega o login
~~~


| **Identificação**     | **UC_03**                                          |
| ---	                | ---	                                             |
| Função                | Renovação                                          |	
| Atores                | Aluno                                              |
| Pré-Condição  	| Estar autenticado [UC_02]. Ter um livro emprestado.|
| Pós-Condições  	| Aluno ter o período de empréstimo renovado         |

### Fluxo Principal:
~~~
1. Aluno realiza autenticação [UC_02] <br>
2. Aluno informa o livro que deseja renovar <br>
3. Sistema verifica se é possível realizar a renovação [FS001] <br>
4. Período de empréstimo renovado.
~~~
### Fluxo Secundário:
~~~
1. Sistema verifica que não é possível renovar o livro <br>
2. Sistema solicita devolução.
~~~

| **Identificação**     | **UC_04** |
| ---	                | ---	                                              |
| Função                | Pagar Multa                                         |	
| Atores                | Aluno, Adquirente                                   |
| Pré-Condição  	| Estar autenticado [UC_02]. Ter uma multa para pagar.|
| Pós-Condições  	| Multa removida do nome do aluno                     |

### Fluxo Principal:
~~~
1. Aluno realiza autenticação [UC_02] <br>
2. Aluno paga a multa. <br>
3. Adquirente recebe o pagamento. <br>
4. Adquirente informa ao sistema que o pagamento foi realizado. <br>
5. Sistema remove a multa a pagar.
~~~

| **Identificação**     | **UC_05** |
| ---	                | ---	                                                        |
| Função                | Devolução                                                     |	
| Atores                | Aluno, Funcionário                                            |
| Pré-Condição  	| Funcionário estar autenticado [UC_02]. Ter um livro emprestado|
| Pós-Condições  	| Livro volta ao inventário                                     |

### Fluxo Principal:
~~~
1. Funcionário recebe o livro do Aluno. <br>
2. Funcionário solicita autenticação do aluno. <br>
3. Aluno realiza autenticação [UC_02] [FS001]. <br>
4. Funcionário registra o livro como devolvido. <br>
5. Sistema processa o registo.
~~~

| **Identificação**     | **UC_06** |
| ---	                | ---	                                            |
| Função                | Empréstimo                                        |	
| Atores                | Aluno, Funcionário                                |
| Pré-Condição  	| Funcionário estar autenticado [UC_02]             |
| Pós-Condições  	| Livro emprestado para o Aluno                     |

### Fluxo Principal:
~~~
1. Funcionário recebe o livro do Aluno. <br>
2. Funcionário solicita autenticação do aluno <br>
3. Aluno realiza autenticação [UC_02] [FS001]. <br>
4. Funcionário registra o livro como emprestado. <br>
5. Sistema processa o registo.
~~~

| **Identificação**     | **UC_07** |
| ---	                | ---	                                                                         |
| Função                | Atualizar Inventário                                                           |	
| Atores                | Funcionário                                                                    |
| Pré-Condição  	| Funcionário estar autenticado [UC_02]. Livro cadastrado no sistema             |
| Pós-Condições  	| Livro emprestado para o Aluno                                                  |

### Fluxo Principal:
~~~
1. Funcionário seleciona livro desejado. <br>
2. Atualiza informação de inventário no sistema. <br>
3. Sistema aplica atualizações.
~~~

| **Identificação**     | **UC_08** |
| ---	                | ---	                                            |
| Função                | Cadastro                                          |	
| Atores                | Aluno, Funcionário                                |
| Pré-Condição  	| Funcionário estar autenticado [UC_02]             |
| Pós-Condições  	| Livro emprestado para o Aluno                     |

### Fluxo Principal:
~~~
1. Funcionário recebe o livro do Aluno. <br>
2. Funcionário solicita autenticação do aluno <br>
3. Aluno realiza autenticação [UC_02] [FS001]. <br>
4. Funcionário registra o livro como emprestado. <br>
5. Sistema processa o registo.
~~~

| **Identificação**     | **UC_09** |
| ---	                | ---	                                            |
| Função                | Empréstimo                                        |	
| Atores                | Aluno, Funcionário                                |
| Pré-Condição  	| Funcionário estar autenticado [UC_02]             |
| Pós-Condições  	| Livro emprestado para o Aluno                     |

### Fluxo Principal:
~~~
1. Funcionário recebe o livro do Aluno. <br>
2. Funcionário solicita autenticação do aluno <br>
3. Aluno realiza autenticação [UC_02] [FS001]. <br>
4. Funcionário registra o livro como emprestado. <br>
5. Sistema processa o registo.
~~~

| **Identificação**     | **UC_10** |
| ---	                | ---	                                            |
| Função                | Empréstimo                                        |	
| Atores                | Aluno, Funcionário                                |
| Pré-Condição  	| Funcionário estar autenticado [UC_02]             |
| Pós-Condições  	| Livro emprestado para o Aluno                     |

### Fluxo Principal:
~~~
1. Funcionário recebe o livro do Aluno. <br>
2. Funcionário solicita autenticação do aluno <br>
3. Aluno realiza autenticação [UC_02] [FS001]. <br>
4. Funcionário registra o livro como emprestado. <br>
5. Sistema processa o registo.
~~~