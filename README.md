\# WordPress com Docker Compose



Site de CV em WordPress, executado com Docker Compose (WordPress + MySQL + PhpMyAdmin).



\## Acesso

\- Porta do WordPress: 80 (http://localhost)

\- Porta do PhpMyAdmin: 8081 (http://localhost:8081)

\- Administração: http://localhost/wp-admin

\- Utilizador wp-admin: COLOCA\_AQUI\_O\_TEU\_UTILIZADOR

\- Password wp-admin: COLOCA\_AQUI\_A\_TUA\_PASSWORD



\## Como executar

1\. Criar um ficheiro .env com as variáveis MYSQL\_ROOT\_PASSWORD, MYSQL\_USER e MYSQL\_PASSWORD

2\. docker compose up -d

3\. Importar db/backup.sql no MySQL, se necessário

