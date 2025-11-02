```gherkin

#language: pt
Funcionalidade: Registro de Usuário com Sucesso

  Como um usuário que deseja se cadastrar
  Quero fornecer dados válidos para criar uma conta
  Para cadastrar minha lista de compras

  Regra: O registro de usuário deve ser realizado com um corpo de requisição JSON contendo os campos "username" e "password"

  Cenário: Validar retornar status code 201 ao cadastrar um novo usuário
      Dado que a API está rodando na porta 3000
      E que o usuário não existe na base de dados
      Quando eu monto uma requisição POST com o corpo (payload) válido de um novo usuário (ex: {"username": "novo@usuario.com", "password": "senha123"})
      E eu envio a requisição para "http://localhost:3000/user/register"
      Então o corpo da requisição deve estar formatado corretamente em JSON e conter os campos obrigatórios
      E a API deve processar a requisição
      E o Status Code retornado deve ser "201 Created"
      E a mensagem de retorno deve ser "Usuário registrado"


  Cenário: Validar retornar status code 409 ao cadastrar um usuário já cadastrado na base
      Dado que a API está rodando na porta 3000
      E que o usuário já existe na base de dados
      Quando eu monto uma requisição POST com o corpo (payload) válido de um usuário que já existe na base de dados (ex: {"username": "novo@usuario.com", "password": "senha123"})
      E eu envio a requisição para "http://localhost:3000/user/register"
      Então o corpo da requisição deve estar formatado corretamente em JSON e conter os campos obrigatórios
      E a API deve processar a requisição
      E o Status Code retornado deve ser "409 Conflict"
      E a mensagem de retorno deve ser "Usuário já existe"



     