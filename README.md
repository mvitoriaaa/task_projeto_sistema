# Sistema Industrial

Sistema para cadastrar funcionários, setores e tipos de fábrica, com API em Spring Boot, login por JWT e telas em HTML, CSS e JavaScript.

## O que faz

- Login com token JWT e senha guardada com BCrypt
- Cadastro, consulta, edição e exclusão de funcionários, setores e tipos de fábrica
- Filtro de funcionários por status (admitido ou demitido) e por setor

## Rotas

| Rota | Métodos |
|---|---|
| `/auth/login` | POST |
| `/funcionarios` e `/funcionarios/{id}` | GET, POST, PUT, DELETE |
| `/funcionarios?status=ADMITIDO` | GET |
| `/funcionarios/setor/{setorId}` | GET |
| `/setores` e `/setores/{id}` | GET, POST, PUT, DELETE |
| `/tipos-fabrica` e `/tipos-fabrica/{id}` | GET, POST, PUT, DELETE |

Fora o login, as rotas pedem o cabeçalho `Authorization: Bearer <token>`.

## Tecnologias

Java 21, Spring Boot 3.5, Spring Security, Spring Data JPA, PostgreSQL, Maven e Docker.

## Como rodar

Com o Docker instalado:

```bash
git clone https://github.com/mvitoriaaa/task_projeto_sistema.git
cd task_projeto_sistema
docker compose up --build
```

Abra `http://localhost:8080/login.html`. Na primeira vez, o sistema cria o usuário `admin` com a senha `admin`.

As senhas e a chave JWT do repositório são só para desenvolvimento. Troque todas antes de usar em um servidor.

## Testes

Os testes usam um banco H2 em memória e precisam de uma chave JWT qualquer, com pelo menos 64 caracteres:

```bash
export JWT_SECRET=uma-chave-so-para-testes-com-pelo-menos-sessenta-e-quatro-caracteres
export JWT_EXPIRATION=86400000
sh mvnw test
```

---

Mais projetos no meu [portfólio](https://portifolio-arkill.vercel.app).
