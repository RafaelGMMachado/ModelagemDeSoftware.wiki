| **Identificação**     | **Busca** |
| ---	                | ---	                                            |
| Função                | Consultar se Livro está cadastrado                |	
| Atores                | Usuário                                |
| Pré-Condição  	| ?     |
| Pós-Condições  	| Aluno ou Funcionário ter as informações dos livros|

### Fluxo Principal:
~~~
1. Ator acessa o sistema.
2. Ator consulta as URLs cadastradas.
3. Sistema busca o conteúdo das URLs cadastradas.
4. Sistema extrai e alimenta a lista de URLs recursivamente.
5. Sistema exibe as URLs disponíveis para o Ator.
6. Ator acessa as URLs disponíveis.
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