# WordPress

Site pessoal com o meu CV, feito em WordPress e executado com Docker Compose
(WordPress, MySQL e phpMyAdmin). Trabalho da Ficha 6 de Engenharia de Software.

## Acesso

| Serviço | Endereço | Porta |
| --- | --- | --- |
| WordPress | http://localhost | 80 |
| Administração | http://localhost/wp-admin/ | 80 |
| phpMyAdmin | http://localhost:8081 | 8081 |

Administrador do WordPress:

- utilizador: `bruno`
- password: `uBzG0ZYwd*zkSt!(0(`

phpMyAdmin: utilizador `root` e a password definida em `MYSQL_ROOT_PASSWORD` no ficheiro `.env`.

## Estrutura

- `docker-compose.yml`: configura os três contentores e a rede entre eles
- `db/backup.sql`: cópia da base de dados `wordpress` (mysqldump)
- `wp-content/`: temas, plugins e uploads
- `.env` (não incluído): passwords usadas no `docker-compose.yml`

## Como arrancar

1. Criar um ficheiro `.env` na raiz com `MYSQL_ROOT_PASSWORD`, `MYSQL_USER` e `MYSQL_PASSWORD`.
2. Executar `docker compose up -d`.
3. Na primeira vez, o MySQL importa automaticamente o `db/backup.sql`.
4. Abrir http://localhost.

Para parar: `docker compose down` (acrescentar `-v` para apagar também a base de dados).
