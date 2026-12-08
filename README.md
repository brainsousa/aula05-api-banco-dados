# Aula 05 — API com banco de dados

## Objetivo
Criar uma API utilizando Flask e PostgreSQL
com Docker, armazenando a contagem de visitas
em um volume persistente.

## Tecnologias utilizadas
- Python
- Flask
- PostgreSQL
- Docker
- Docker Network
- Docker Volume

## Rotas
- / : mostra a mensagem inicial.
- /visitas : registra e mostra o total de visitas.

## Estrutura do projeto
- app.py
- requirements.txt
- Dockerfile
- .dockerignore

## Teste de persistência
A atividade verifica se a contagem de visitas
continua armazenada mesmo após a remoção
e recriação do container do banco.

## Desafio 2 — Investigando problemas

### Situação A
O problema é utilizar localhost na URL do banco.
A correção é utilizar o nome do container: db.

### Situação B
O problema é a ausência da rede rede-api.
A correção é recriar o banco utilizando
--network rede-api.

### Situação C
O problema é o nome incorreto do volume.
Foi utilizado dados_db em vez de dados-db.
A correção é utilizar o nome correto do volume.

## Questão final
docker rm -f db remove o container do banco,
mas não apaga o volume dados-db.

docker volume rm dados-db remove o volume
e apaga os dados armazenados nele.