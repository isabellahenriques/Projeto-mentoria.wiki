**Modelagem, Documentação e Execução de Testes**<br>
Com Júlio de Lima <br>
Baseado na ISO-29119-3.
***


# Casos de Teste para o Endpoint de Registro de Usuário
## Caso de Teste ID: 1

| Campo | Valor |
| :--- | :--- |
| ID | 1 |
| Título | Validar retornar status code 201 ao cadastrar um novo usuário |
| Prioridade | Alta |
| Rastreabilidade | Endpoint: `Registrar novo usuário` [ POST `/user/register` ] |
| Pré-Condições | * API rodando na porta `3000`<br/>* O usuário a ser criado não deve existir na base de dados |

| Passos | Ação | Resultados Esperados |
| :--- | :--- | :--- |
| **Passo 1** | Montar a requisição POST para o endpoint `/user/register` com um corpo (**payload**) válido de um novo usuário (ex: `{"email": "novo@usuario.com", "senha": "senha123"}`). | O corpo da requisição está formatado corretamente em JSON e contém os campos obrigatórios. |
| **Passo 2** | Enviar a requisição para o endpoint `http://localhost:3000/user/register`. | A API processa a requisição. |
| **Passo 3** | Verificar a resposta da requisição. | O **Status Code** retornado é `201` (**Created**). |
| **Passo 4** | Verificar o corpo da resposta. | A mensagem de retorno é `"Usuário registrado"`. |

| Pós-Condições |
| :--- |
| * Retornará a mensagem `Usuário registrado` <br/> * Retornará **status code** `201` |

---

## Caso de Teste ID: 2

| Campo | Valor |
| :--- | :--- |
| ID | 2 |
| Título | Validar retornar status code 409 ao cadastrar um usuário já cadastrado na base |
| Prioridade | Médio |
| Rastreabilidade | Endpoint: `Registrar novo usuário` [ POST `/user/register` ] |
| Pré-Condições | * API rodando na porta `3000`<br/>* Usuário já cadastrado (com o e-mail a ser usado no teste) |

| Passos | Ação | Resultados Esperados |
| :--- | :--- | :--- |
| **Passo 1** | Montar a requisição POST para o endpoint `/user/register` com um corpo (**payload**) válido de um usuário já cadastrado no sistema (ex: `{"email": "novo@usuario.com", "senha": "senha123"}`). | O corpo da requisição está formatado corretamente em JSON e contém os campos obrigatórios. |
| **Passo 2** | Enviar a requisição para o endpoint `http://localhost:3000/user/register`. | A API processa a requisição. |
| **Passo 3** | Verificar a resposta da requisição. | O **Status Code** retornado é `409` (**Conflict**). |

| Pós-Condições |
| :--- |
| * Retornará a mensagem `Usuário já existe`<br/> * Retornará **status code** `409 |


***
Material extraído do curso Modelagem, Documentação e Execução de Testes  
com Júlio de Lima. Saiba mais em www.juliodelima.com.br. 
