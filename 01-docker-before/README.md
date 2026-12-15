# Como rodar a aplicação

API REST de pessoas e livros em Python 3.14 e FastAPI. Para rodar localmente você usa o **MySQL instalado na máquina**, sobe o **LocalStack** (S3) em um container e executa a API com o **uv**.

> **Como copiar:** no GitHub, passe o mouse sobre um bloco de código e clique no ícone de copiar 📋 no canto direito. Cada bloco tem um único comando.

## Pré-requisitos

* [Git](https://git-scm.com/downloads)
* [MySQL](https://dev.mysql.com/downloads/) 8.0 ou superior, rodando em `localhost:3306` (o projeto é feito para o 9.7)
* [Docker Desktop](https://www.docker.com/products/docker-desktop/), **aberto e em execução** (usado apenas pelo LocalStack e pelos testes)
* [uv](https://docs.astral.sh/uv/), que também instala o Python 3.14 quando necessário

Instale o `uv` no Windows:

```powershell
winget install --id=astral-sh.uv -e
```

Ou no macOS e Linux:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Depois da instalação, **abra um terminal novo** e confira:

```bash
uv --version
```

## 1. Baixar o projeto

Se você ainda não tem o código:

```bash
git clone https://github.com/leandrocgsi/skills-in-action-fastapi-and-python-docker.git
```

```bash
cd skills-in-action-fastapi-and-python-docker/01-docker-before
```

Todos os comandos a seguir são executados dentro da pasta `01-docker-before`.

## 2. Criar o banco de dados

O `.env.example` espera o usuário `root` com a senha `admin123`. Rode o comando e digite a senha do seu MySQL quando pedida.

No Windows (PowerShell), ajustando `8.0` para a versão instalada:

```powershell
& "C:\Program Files\MySQL\MySQL Server 8.0\bin\mysql.exe" -u root -p -e 'CREATE DATABASE IF NOT EXISTS `rest-with-fastapi-and-python-erudio-2026` CHARACTER SET utf8mb4;'
```

No macOS e Linux:

```bash
mysql -u root -p -e 'CREATE DATABASE IF NOT EXISTS `rest-with-fastapi-and-python-erudio-2026` CHARACTER SET utf8mb4;'
```

Se preferir o MySQL Workbench, execute:

```sql
CREATE DATABASE IF NOT EXISTS `rest-with-fastapi-and-python-erudio-2026` CHARACTER SET utf8mb4;
```

## 3. Subir o LocalStack (S3)

A API cria o bucket na inicialização, então o LocalStack precisa estar no ar **antes** dela.

```bash
docker run -d --name fastapi-localstack -p 4566:4566 localstack/localstack:4.11.1
```

## 4. Configurar

Crie o arquivo `.env` a partir do exemplo:

```bash
cp .env.example .env
```

Se o seu MySQL usa outra senha, usuário ou porta, ajuste a linha `DATABASE_URL` do `.env`:

```ini
DATABASE_URL=mysql+asyncmy://root:admin123@localhost:3306/rest-with-fastapi-and-python-erudio-2026?charset=utf8mb4
```

## 5. Instalar as dependências

```bash
uv sync
```

## 6. Criar e popular as tabelas

```bash
uv run alembic upgrade head
```

## 7. Iniciar a API

```bash
uv run uvicorn erudio.main:create_app --factory --reload
```

A API fica em `http://localhost:8000`. Para encerrar, pressione `Ctrl+C`.

## 8. Testar no Swagger

1. Abra <http://localhost:8000/swagger-ui/index.html>
2. Execute `POST /auth/signin` com o corpo abaixo:

   ```json
   {"username": "leandro", "password": "admin123"}
   ```

3. Copie o `accessToken` da resposta
4. Clique em **Authorize**, cole o token e confirme

## 9. Usar a API com o Postman

A collection fica na pasta [`Collections`](../Collections), na raiz do repositório. Instale o [Postman](https://www.postman.com/downloads/) e deixe a API rodando.

### Importar

1. No Postman, clique em **Import**
2. Arraste (ou selecione) os dois arquivos da pasta `Collections`:
   * `REST API's RESTful from 0 with Python, FastAPI and Docker.postman_collection.json`
   * `FASTAPI_PYTHON_ERUDIO.postman_environment.json`
3. No seletor de *environment*, no canto superior direito, escolha **FASTAPI_PYTHON_ERUDIO**

### Autenticar

Abra **Auth > signin** e clique em **Send**. Os tokens são salvos no environment e usados automaticamente nas demais requisições.

Quando a API responder `401`, o token provavelmente expirou (a validade é de 1 hora): execute **Auth > refreshToken** ou o **signin** novamente.

### O que há em cada pasta

| Pasta | O que dá para fazer |
|---|---|
| `person` | Listar, buscar por nome, consultar, criar, atualizar, desativar, excluir, importar e exportar pessoas |
| `book` | Listar, consultar, criar, atualizar e excluir livros |
| `file` | Enviar um ou vários arquivos e baixá-los |
| `e-Mail` | Enviar e-mail com e sem anexo |
| `Auth` | Fazer login, renovar o token e criar usuários |
| `Test Log` | Gerar uma linha de log de cada nível no terminal da API |

### Dicas

* **Paginação:** altere `page` (começa em `0`) e `size` (no máximo `12`) na aba **Params**.
* **Outros formatos:** nas requisições de pessoas e livros, troque o header `Accept` para `application/xml` ou `application/yaml`.
* **Upload e importação:** se o Postman não encontrar o arquivo, abra a aba **Body** e selecione-o em `Collections/files`.
* **Excluir:** em **Deletes a Person** e **Deletes a Book**, troque `<long>` pelo id na aba **Params**.
* **E-mail:** o envio só funciona com `EMAIL_USERNAME` e `EMAIL_PASSWORD` preenchidos no `.env`. Reinicie a API depois de alterar o arquivo.

## Nas próximas vezes

O banco e o container já existem. Basta religar o LocalStack:

```bash
docker start fastapi-localstack
```

E iniciar a API:

```bash
uv run uvicorn erudio.main:create_app --factory --reload
```

## Parar e remover

Parar o LocalStack:

```bash
docker stop fastapi-localstack
```

Remover o container (os arquivos enviados são perdidos; o banco continua no seu MySQL):

```bash
docker rm -f fastapi-localstack
```

## Rodar os testes

Por padrão os testes sobem MySQL e LocalStack em containers. Para usar o MySQL da máquina, crie um banco **só para testes** (o nome abaixo é `erudio_test`), separado do banco da aplicação:

```sql
CREATE DATABASE IF NOT EXISTS erudio_test CHARACTER SET utf8mb4;
```

Aponte os testes para ele. No Windows (PowerShell):

```powershell
$env:TEST_DATABASE_URL = "mysql+asyncmy://root:admin123@localhost:3306/erudio_test?charset=utf8mb4"
```

No macOS e Linux:

```bash
export TEST_DATABASE_URL="mysql+asyncmy://root:admin123@localhost:3306/erudio_test?charset=utf8mb4"
```

Rode os testes (o Docker ainda é necessário para o LocalStack):

```bash
uv run pytest --cov
```

Somente os testes unitários, sem Docker e sem banco:

```bash
uv run pytest tests/unit
```

## Problemas comuns

| Sintoma | O que fazer |
|---|---|
| `uv` não é reconhecido | Abra um terminal novo depois de instalar. No VS Code, feche e abra o editor inteiro |
| `failed to connect to the docker API` | Abra o Docker Desktop e espere ele iniciar |
| `container name ... is already in use` | O container já existe: use `docker start` |
| `port is already allocated` | Outro programa usa a porta 4566: encerre-o antes |
| `Access denied` ou erro de conexão com o banco | Confira usuário, senha e porta no `DATABASE_URL` e se o serviço do MySQL está rodando |
| A API falha ao iniciar com erro de conexão na porta 4566 | Suba o LocalStack (passo 3) |

## Entendendo as tecnologias

### uv

Gerenciador de projetos e pacotes Python. Ele reúne o que normalmente exigiria `pip`, `venv` e um instalador de Python: baixa a versão definida em `.python-version`, cria o ambiente virtual `.venv` e instala as dependências do `pyproject.toml`, nas versões travadas no `uv.lock`.

* `uv sync` deixa o ambiente igual ao que está no `uv.lock`
* `uv run <comando>` executa o comando dentro do ambiente virtual, sem precisar ativá-lo

### Alembic

Ferramenta de *migrations*: versiona o banco de dados do mesmo jeito que o Git versiona o código. Cada arquivo em `migrations/versions` é um passo (criar uma tabela, inserir dados), e a tabela `alembic_version` registra em qual passo o banco está.

`uv run alembic upgrade head` aplica, em ordem, os passos que ainda faltam. Rodar de novo não duplica nada. Neste projeto, a maioria dos passos executa um script SQL de `migrations/sql`.

### Demais tecnologias

| Tecnologia | O que é | Papel neste projeto |
|---|---|---|
| Python 3.14 | Linguagem de programação | Linguagem da API |
| FastAPI | Framework para criar APIs web | Define as rotas, valida as requisições e gera a documentação |
| Uvicorn | Servidor ASGI | Recebe as requisições HTTP e as entrega ao FastAPI |
| Pydantic | Validação de dados com tipos do Python | Valida o que entra e o que sai da API e lê o `.env` |
| SQLAlchemy | ORM, que liga classes Python a tabelas | Faz as consultas ao banco de forma assíncrona |
| MySQL | Banco de dados relacional | Guarda pessoas, livros, usuários e permissões |
| Docker | Executa programas isolados em *containers* | Sobe o LocalStack e os bancos usados nos testes |
| S3 | Serviço da AWS para guardar arquivos | Armazena os uploads |
| LocalStack | Simulador de serviços da AWS na sua máquina | Faz o papel do S3, sem conta na AWS |
| Swagger UI e OpenAPI | Padrão de descrição de APIs e sua página interativa | Permite ver e testar os endpoints no navegador |
| JWT | Token assinado que identifica o usuário | Protege os endpoints depois do login |
| Argon2id | Algoritmo de hash de senhas | As senhas são guardadas como hash, nunca em texto puro |
| HATEOAS | Respostas com links para as próximas ações | Cada pessoa ou livro traz os links para consultar, alterar e excluir |
| pytest | Ferramenta de testes do Python | Roda os testes unitários e de integração |
| Testcontainers | Cria containers descartáveis durante os testes | Sobe MySQL e LocalStack só enquanto os testes rodam |

A lista de endpoints e de variáveis de ambiente está no [README principal](../README.md).
