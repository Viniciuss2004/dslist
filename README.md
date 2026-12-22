# 🎮 DSList

API REST de uma lista de jogos, organizada por categorias. Projeto de estudo desenvolvido no Intensivão Java Spring, da DevSuperior.

## Tecnologias

Java 17, Spring Boot, Spring Data JPA, H2, PostgreSQL e Maven.

## Endpoints

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/games` | lista todos os jogos |
| `GET` | `/games/{id}` | mostra os detalhes de um jogo |
| `GET` | `/lists` | mostra as listas de jogos |
| `GET` | `/lists/{listId}/games` | mostra os jogos de uma lista |

## Como rodar

**Pré-requisito:** Java 17.

```bash
./mvnw spring-boot:run
```

O perfil padrão é o `test`, que usa um banco H2 em memória, sem configuração adicional. A API fica em `http://localhost:8080`.

Para usar o PostgreSQL local (perfil `dev`, porta `5433`, banco `dslist`), configure as variáveis de ambiente:

| Variável | Descrição |
| --- | --- |
| `APP_PROFILE` | `dev` |
| `DB_USERNAME` | usuário do banco (padrão: `postgres`) |
| `DB_PASSWORD` | senha do banco |
