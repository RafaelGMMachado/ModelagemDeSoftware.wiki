
![Diagrama](https://github.com/RafaelGMMachado/ModelagemDeSoftware/blob/main/Projeto2/Diagramas/1.CasosDeUso/DCU%20-%20UseCaseDiagramProjeto2.png)


| **Identificação**     | **Busca** |
| ---	                | ---	                                            |
| Função                | Busca as URLs cadastradas                |	
| Atores                | Usuário                                |
| Pré-Condição  	| ?     |
| Pós-Condições  	| Usuário ter as informações das URLs |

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
| Função                | Atualiza a lista de URLs                    |	
| Atores                | Usuário                                |
| Pré-Condição  	| ?     |
| Pós-Condições  	| ?        |

### Fluxo Principal:
~~~
1. Usuário acessa a interface principal do software. 
2. Seleciona opção de Atualização de links.
3. Atualiza a lista de links.
4. Salva o processo.
~~~
---

### Fluxo Alternativo:
~~~
2.1 Sistema recusa link devido a um erro ou link repetido.
2.2 Sistema notifica erro.
~~~