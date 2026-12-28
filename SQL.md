# Домашнее задание к занятию "`Практическое задание с самопроверкой «Репликация и масштабирование. Часть 1`" - `Караяни Кирилл`

### Задание 1

`На лекции рассматривались режимы репликации master-slave, master-master, опишите их различия.
Ответить в свободной форме.`

В master-slave данные в БД записываются только в master, slave находится в режиме только чтение. Если упадет master, то новые данные не запишутся. После восстановления master данные реплицироваться будут с него на slave. 
В master-master данные в БД пишутся на оба мастера. Если упадет один master, данные запишутся на второй мастер, а после восстановления первого master данные среплицируются.

### Задание 2

`Выполните конфигурацию master-slave репликации, примером можно пользоваться из лекции.
Приложите скриншоты конфигурации, выполнения работы: состояния и режимы работы серверов.` 

<details>
<summary>Развернуть dockerfile_master</summary>

```FROM postgres:17

COPY ./master-init.sh /docker-entrypoint-initdb.d/master-init.sh
COPY ./pg_hba_master.conf /var/lib/postgresql/data/pg_hba.conf

RUN mkdir -p /var/lib/postgresql/data
VOLUME /var/lib/postgresql/data

ENV POSTGRES_USER=postgres
ENV POSTGRES_PASSWORD=postgres
ENV POSTGRES_DB=test_db
```

</details>

<details>
<summary>Развернуть dockerfile_slave</summary>

```FROM postgres:17

COPY ./slave-init.sh /docker-entrypoint-initdb.d/master-init.sh

RUN mkdir -p /var/lib/postgresql/data
VOLUME /var/lib/postgresql/data

ENV POSTGRES_USER=postgres
ENV POSTGRES_PASSWORD=postgres
ENV POSTGRES_DB=test_db
```
</details>

<details>
<summary>Развернуть master-init.sh</summary>

```psql -v ON_ERROR_STOP=1 --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" <<-EOSQL
CREATE USER replicator WITH REPLICATION ENCRYPTED PASSWORD 'replicatorpass';
ALTER SYSTEM SET wal_level = 'replica';
ALTER SYSTEM SET max_wal_senders = 10;
ALTER SYSTEM SET wal_keep_size = 1024;
ALTER SYSTEM SET hot_standby = on;
EOSQL
# Применяем изменения
pg_ctl restart
```
</details>

<details>
<summary>Развернуть slave-init.sh</summary>

```#!/bin/bash
set -e

PGDATA=/var/lib/postgresql/data

# ждём, пока мастер поднимется
until pg_isready -h postgres-master -p 5432; do sleep 1; done

# очищаем каталог, который инициализировал entrypoint
rm -rf "$PGDATA"/*

PGPASSWORD=replicatorpass pg_basebackup -h postgres-master -U replicator -p 5432 \
  -D "$PGDATA" -Fp -Xs -P -R -S slave1 -C
```
</details>

<details>
<summary>Развернуть pg_hba_master.conf</summary>

```local all all trust
host all all 127.0.0.1/32 trust
host all all ::1/128 trust
host replication all 0.0.0.0/0 md5
local replication all trust
host replication all 127.0.0.1/32 trust
host replication all ::1/128 trust
host all all all scram-sha-256
```
</details>

<details>
<summary>Развернуть dockerfile_slave</summary>

```
```
</details>

 
