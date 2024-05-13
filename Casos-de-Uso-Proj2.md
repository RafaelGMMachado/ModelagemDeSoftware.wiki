| **Identificação**     | **Busca** |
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

| **Identificação**     | **Atualizar URLs**                          |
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