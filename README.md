# Etapa 7 — Login, sessão e filtro

    ## Objetivo da etapa
    Proteger as telas do CRUD com login, sessão HTTP e filtro de autenticação.

    ## Conceitos trabalhados
    - PostgreSQL com Docker
- JDBC
- ConnectionFactory
- DAO
- CRUD
- Servlet + JSP + banco
- sessão
- login
- logout
- filtro de autenticação

    ## Como executar

    ```bash
    docker compose up --build
    ```

    Acesse:

    ```text
    http://localhost:8080
    ```

    Para parar e remover os contêineres:

    ```bash
    docker compose down
    ```

    Para remover volumes do banco, quando houver banco de dados:

    ```bash
    docker compose down -v
    ```

    Login padrão, nas etapas com autenticação: `admin` / `admin123`.

    ## Atividade sugerida
    1. Execute o projeto.
    2. Leia o código-fonte da etapa.
    3. Identifique o que mudou em relação à etapa anterior.
    4. Faça uma pequena alteração e teste novamente.