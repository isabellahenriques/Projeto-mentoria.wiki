**Modelagem, Documentação e Execução de Testes**<br>
Com Júlio de Lima <br>
Baseado na ISO-29119-3 <br>
***


# Condições de Teste

### Requisitos Testados
**Endpoint: Registrar novo usuário [ POST  /user/register ]** <br>
| ID | Condição de Teste | Prioridade |
| :---: | :--- | :---: |
| 1 | Registrar novo usuário e validar retorno 201 | Alta |
| 2 | Tentar registrar usuário já existente e validar retorno 409 | Média |
| 3 | Registrar usuário com senha fraca (ex: '123456') | Baixa |

**Endpoint: Logar com usuário [ POST /user/login ]** <br>
| ID | Condição de Teste | Prioridade |
| :---: | :--- | :---: |
| 1 | Verificar login com credenciais válidas e retorno do token JWT | Alta |
| 2 | Testar login com senha incorreta e verificar resposta 401 | Média |
| 3 | Testar login com campos vazios no payload | Baixa |

**Endpoint: Listar usuários cadastrados [ GET /user/list ]** <br>
| ID | Condição de Teste | Prioridade |
| :---: | :--- | :---: |
| 1 | Listar usuários cadastrados e validar formato do retorno | Alta |
| 2 | Verificar resposta quando não há usuários cadastrados | Média |
| 3 | Verificar tempo de resposta com muitos registros | Baixa |

**Endpoint: Cadastrar produtos [ POST /product ]** <br>
| ID | Condição de Teste | Prioridade |
| :---: | :--- | :---: |
| 1 | Validação de token na requisição | Alta |
| 2 | Criar produto com categoria inválida e validar retorno 400 | Média |
| 3 | Criar produto com campos vazios | Baixa |

**Endpoint: Listar produtos [GET /product ]** <br>
| ID | Condição de Teste | Prioridade |
| :---: | :--- | :---: |
| 1 | Validação de token na requisição | Alta |
| 2 | Verificar listagem de produtos | Média |

**Endpoint: Editar produtos [PUT  /product {id} ]** <br>
| ID | Condição de Teste | Prioridade |
| :---: | :--- | :---: |
| 1 | Validação de token na requisição | Alta |
| 2 | Editar campos | Média |
| 3 | Verificar listagem de produtos | Baixa |

**Endpoint: Deletar produtos [ DELETE /product {id} ]** <br>
| ID | Condição de Teste | Prioridade |
| :---: | :--- | :---: |
| 1 | Validação de token na requisição | Alta |
| 2 | Verificar listagem de produtos | Média |
| 3 | Deletar produtos | Baixa |

**Endpoint: Gerar lista de compras [ POST /shopping-list ]** <br>
| ID | Condição de Teste | Prioridade |
| :---: | :--- | :---: |
| 1 | Validação de token na requisição | Alta |
| 2 | Gerar lista | Média |

**Endpoint: Ver lista de compras [ GET /shopping-list ]** <br>
| ID | Condição de Teste | Prioridade |
| :---: | :--- | :---: |
| 1 | Validação de token na requisição | Alta |
| 2 | Ver lista | Média |

**Endpoint: Realizar check no produto [ PATCH /shopping-list/{listId}/Check/{productId} ]** <br>
| ID | Condição de Teste | Prioridade |
| :---: | :--- | :---: |
| 1 | Validação de token na requisição | Alta |
| 2 | Realizar check de produtos | Média |

**Endpoint: Deletar lista de compras [ DELETE /shopping-list /{listId} ]** <br>
| ID | Condição de Teste | Prioridade |
| :---: | :--- | :---: |
| 1 | Validação de token na requisição | Alta |
| 2 | Deletar lista | Média |


***
Material extraído do curso Modelagem, Documentação e Execução de Testes  
com Júlio de Lima. Saiba mais em www.juliodelima.com.br. 



