Modelagem, Documentação e Execução de Testes <br>
Com Júlio de Lima <br>
Inspirado no artigo de John Bach sobre Session-Based Test Management (2001) <br>

***

# Relatório de Sessão


## Informações da Sessão

| Campo              | Informação                                                     |
|--------------------|----------------------------------------------------------------|
| **Data e Hora**    | 02 de novembro de 2025                                         |
| **Testador**       | Isabella Henriques Szrajbman                                   |
| **Módulo**         | Onboarding (Cadastrar novo usuário e Login de usuário)         |
| **Duração**        | 30 minutos                                                     |


## Test Charter

> **Explore:** a funcionalidade de onboarding da API de Lista de Compras (Login POST /user/login e Cadastro de Usuário POST /user/register )  
> **Com:** a Heurística VADER  
> **Para descobrir:** se a API está funcionando corretamente

## Notas

> As notas podem ser classificadas como **(I)** = Informação ou **(R)** = Risco.

- (I) Identifiquei que não possui um padrão de cadastro de usuário como e-mail — consigo cadastrar qualquer coisa.  
- (R) Não há definição de campos obrigatórios — consigo cadastrar passando somente `username` ou `password`, e até enviar o body em branco.  
- (R) Não há definição de tipagem de campos — consigo cadastrar número, texto, etc.

## Defeitos
1. Falta de campos obrigatórios no cadastro  
2. Falta de campos obrigatórios no login  
3. É possível cadastrar com campos vazios

## Perguntas

- Devo poder cadastrar sem uma definição de tipagem?

***
Material extraído do curso **Modelagem, Documentação e Execução de Testes** com Júlio de Lima.* <br> 
Saiba mais em [www.juliodelima.com.br](https://www.juliodelima.com.br) <br> 
