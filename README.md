# Лабораторная работа 3 - Высокодоступный кластер PostgreSQL (HA Postgres Cluster)

## О проекте

Лабораторная работа посвящена развёртыванию и проверке отказоустойчивого кластера баз данных на базе **Docker Compose, PostgreSQL 15, Patroni, ZooKeeper и HAProxy**.

В ходе работы настроены синхронная потоковая репликация между двумя узлами, автоматический выбор лидера через ZooKeeper и единая точка входа через HAProxy, а также проверены переключение мастера при отказе и возврат остановленной ноды в кластер.

## Содержимое репозитория

- `Dockerfile` - сборка образа `localhost/postgres:patroni` на базе `postgres:15` с установкой `patroni[zookeeper]` в виртуальное окружение и копированием конфигов.
- `postgres0.yml` - конфигурация Patroni для первой ноды (`postgresql0`, контейнер `pg-master`).
- `postgres1.yml` - конфигурация Patroni для второй ноды (`postgresql1`, контейнер `pg-slave`, изменены имя, адреса, `data_dir` и `pgpass`).
- `haproxy.cfg` - конфигурация балансировщика HAProxy (единая точка входа на порту `5432`, HTTP-проверка лидера по порту `8008` и статистика на порту `7000`).
- `docker-compose.yml` - описание развёртывания всех сервисов и томов для хранения данных.
- `screenshots/` - скриншоты веб-панели статистики HAProxy и веб-клиента БД Adminer.

### Схема кластера

```mermaid
flowchart TD
    Client["Клиент (psql / Adminer)"] -->|порт 5432| HAProxy["HAProxy (postgres_entrypoint)"]
    HAProxy -->|проверка :8008 + трафик :5432| N0["pg-master (postgresql0)"]
    HAProxy -->|проверка :8008 + трафик :5432| N1["pg-slave (postgresql1)"]
    N1 -->|streaming replication| N0
    ZK["ZooKeeper (zoo:2181)"] -.->|leader lock| N0
    ZK -.->|leader lock| N1
```

---

## Часть 1 - Поднимаем Postgres

1. Создаём `Dockerfile`, конфиги `postgres0.yml`, `postgres1.yml` и начальный `docker-compose.yml` с сервисами `pg-master`, `pg-slave` и `zoo`.
2. Собираем образ и запускаем контейнеры:
   ```bash
   docker compose up -d --build
   ```
3. Проверяем состояние контейнеров, статус кластера через `patronictl list` и логи контейнеров:

Запущенные контейнеры (`docker ps`):
```text
CONTAINER ID   IMAGE                             STATUS          PORTS                                         NAMES
a55b0c25087d   localhost/postgres:patroni        Up 24 minutes   0.0.0.0:5433->5432/tcp, [::]:5433->5432/tcp   pg-master
acd86e4d3e2e   localhost/postgres:patroni        Up 24 minutes   0.0.0.0:5434->5432/tcp, [::]:5434->5432/tcp   pg-slave
c32737951379   confluentinc/cp-zookeeper:7.7.1   Up 24 minutes   0.0.0.0:2181->2181/tcp, [::]:2181->2181/tcp   zoo
```

Статус кластера (`docker exec pg-master patronictl -c /postgres0.yml list`):
```text
+ Cluster: my_cluster (7714406027119128608) ---------+----+-------------+-----+------------+-----+
| Member      | Host      | Role         | State     | TL | Receive LSN | Lag | Replay LSN | Lag |
+-------------+-----------+--------------+-----------+----+-------------+-----+------------+-----+
| postgresql0 | pg-master | Sync Standby | streaming |  1 |   0/4000000 |   0 |  0/4000000 |   0 |
| postgresql1 | pg-slave  | Leader       | running   |  1 |             |     |            |     |
+-------------+-----------+--------------+-----------+----+-------------+-----+------------+-----+
```

Логи `pg-slave` (`docker logs --tail 3 pg-slave`):
```text
2026-12-01 18:59:33,452 INFO: no action. I am (postgresql1), the leader with the lock
2026-12-01 18:59:43,460 INFO: no action. I am (postgresql1), the leader with the lock
2026-12-01 18:59:53,460 INFO: no action. I am (postgresql1), the leader with the lock
```

Логи `pg-master` (`docker logs --tail 3 pg-master`):
```text
2026-12-01 18:59:23,907 INFO: no action. I am (postgresql0), a secondary, and following a leader (postgresql1)
2026-12-01 18:59:33,906 INFO: no action. I am (postgresql0), a secondary, and following a leader (postgresql1)
2026-12-01 18:59:43,909 INFO: no action. I am (postgresql0), a secondary, and following a leader (postgresql1)
```

Фрагмент логов `zoo` (`docker logs zoo`):
```text
[2026-12-01 18:35:19,540] INFO binding to port 0.0.0.0/0.0.0.0:2181 (org.apache.zookeeper.server.NIOServerCnxnFactory)
[2026-12-01 18:35:19,595] INFO PrepRequestProcessor (sid:0) started, reconfigEnabled=false (org.apache.zookeeper.server.PrepRequestProcessor)
```

После запуска ZooKeeper начал принимать подключения на порту `2181`, а ноды автоматически распределили роли: `pg-slave` (`postgresql1`) первым занял замок и стал **Leader**, а `pg-master` (`postgresql0`) подключился к нему как **Sync Standby** (`streaming`, `Lag = 0`). То, что лидером стал именно `pg-slave`, является нормальным поведением при одновременном старте двух узлов.

---

## Часть 2 - Проверяем репликацию

1. Подключаемся к текущему лидеру (`pg-slave`), проверяем `pg_is_in_recovery()`, создаём таблицу `my_first_replication` и добавляем первую строку:
   ```sql
   SELECT pg_is_in_recovery();
   CREATE TABLE my_first_replication (
       id int,
       my_data varchar,
       my_comment varchar
   );
   INSERT INTO my_first_replication VALUES (1, 'my important data', 'is this line replicated?');
   SELECT * FROM my_first_replication;
   ```
   Вывод `psql` на `pg-slave`:
   ```text
    pg_is_in_recovery 
   -------------------
    f
   (1 row)

   CREATE TABLE
   INSERT 0 1
    id |      my_data      |        my_comment        
   ----+-------------------+--------------------------
     1 | my important data | is this line replicated?
   (1 row)
   ```
2. Подключаемся к реплике (`pg-master`) и проверяем наличие таблицы и данных через `SELECT`:
   ```text
    pg_is_in_recovery 
   -------------------
    t
   (1 row)

    id |      my_data      |        my_comment        
   ----+-------------------+--------------------------
     1 | my important data | is this line replicated?
   (1 row)
   ```
3. Пытаемся выполнить `INSERT` напрямую на реплике (`pg-master`):
   ```text
   ERROR:  cannot execute INSERT in a read-only transaction
   ```

**Результат:** таблица и строка автоматически появились на второй ноде, а попытка записи на реплику была отклонена с ошибкой `ERROR: cannot execute INSERT in a read-only transaction`. Это подтверждает корректную работу потоковой репликации и режима `read-only` на резервном узле.

---

## Часть 3 - Добавляем HAProxy

1. Создаём файл `haproxy.cfg` и добавляем сервис `haproxy` (`postgres_entrypoint`, порты `5432:5432` и `7000:7000`) в `docker-compose.yml`.
2. Запускаем балансировщик командой `docker compose up -d` и проверяем статус и логи контейнера `postgres_entrypoint`:

Запущенные контейнеры (`docker ps`):
```text
CONTAINER ID   IMAGE                             STATUS          PORTS                                                                                      NAMES
7c5bf764cb9d   haproxy:3.0                       Up 25 seconds   0.0.0.0:5432->5432/tcp, [::]:5432->5432/tcp, 0.0.0.0:7000->7000/tcp, [::]:7000->7000/tcp   postgres_entrypoint
a55b0c25087d   localhost/postgres:patroni        Up 56 minutes   0.0.0.0:5433->5432/tcp, [::]:5433->5432/tcp                                                pg-master
acd86e4d3e2e   localhost/postgres:patroni        Up 56 minutes   0.0.0.0:5434->5432/tcp, [::]:5434->5432/tcp                                                pg-slave
c32737951379   confluentinc/cp-zookeeper:7.7.1   Up 56 minutes   0.0.0.0:2181->2181/tcp, [::]:2181->2181/tcp                                                zoo
```

Логи HAProxy (`docker logs postgres_entrypoint`):
```text
[NOTICE]   (1) : New worker (7) forked
[NOTICE]   (1) : Loading success.
[WARNING]  (7) : Server postgres/postgresql_pg_master_5432 is DOWN, reason: Layer7 wrong status, code: 503, info: "Service Unavailable", check duration: 45ms. 1 active and 0 backup servers left. 0 sessions active, 0 requeued, 0 remaining in queue.
```

3. Подключаемся к базе данных через единую точку входа (`postgres_entrypoint:5432`), проверяем адрес сервера (`inet_server_addr()`) и чтение таблицы:

```text
 inet_server_addr | pg_is_in_recovery 
------------------+-------------------
 172.26.0.3       | f
(1 row)

 id |      my_data      |        my_comment        
----+-------------------+--------------------------
  1 | my important data | is this line replicated?
(1 row)
```

Добавляем вторую строку через `postgres_entrypoint:5432`:

```text
INSERT 0 1
 id |      my_data      |        my_comment        
----+-------------------+--------------------------
  1 | my important data | is this line replicated?
  2 | via haproxy       | before leader stop
(2 rows)
```

По логам HAProxy и веб-панели статистики (`http://localhost:7000`) видно, что балансировщик проверяет обе ноды по порту `8008`: реплика `pg-master` возвращает код `503` и помечается как `DOWN`, а лидер `pg-slave` возвращает `200 OK` (`UP`) и принимает весь трафик с порта `5432` (`172.26.0.3`).

![Статистика HAProxy до остановки лидера](screenshots/01_haproxy_before_failover.png)

---

## Задание - Проверка отказоустойчивости (остановка лидера)

### 1. Принудительное выключение мастера и проверка работы

Для проверки отказоустойчивости был остановлен контейнер текущего лидера (`pg-slave`):

```bash
docker stop pg-slave
```

После паузы были просмотрены статус кластера, логи узлов и HAProxy, а затем выполнены чтение и запись (строка 3) через то же подключение к `postgres_entrypoint:5432`.

Статус кластера (`docker exec pg-master patronictl -c /postgres0.yml list`):
```text
+ Cluster: my_cluster (7714406027119128608) --+----+-------------+-----+------------+-----+
| Member      | Host      | Role    | State   | TL | Receive LSN | Lag | Replay LSN | Lag |
+-------------+-----------+---------+---------+----+-------------+-----+------------+-----+
| postgresql0 | pg-master | Leader  | running |  2 |             |     |            |     |
| postgresql1 | pg-slave  | Replica | stopped |    |     unknown |     |    unknown |     |
+-------------+-----------+---------+---------+----+-------------+-----+------------+-----+
```

Фрагмент логов `pg-master` (перехват лидерства и переход на Timeline 2):
```text
2026-12-01 19:33:27.324 UTC [47] LOG:  replication terminated by primary server
2026-12-01 19:33:28,273 INFO: promoted self to leader by acquiring session lock
2026-12-01 19:33:28.281 UTC [36] LOG:  selected new timeline ID: 2
2026-12-01 19:33:28.756 UTC [32] LOG:  database system is ready to accept connections
2026-12-01 19:33:29,335 INFO: no action. I am (postgresql0), the leader with the lock
```

Фрагмент логов HAProxy (`docker logs postgres_entrypoint`):
```text
[WARNING]  (7) : Server postgres/postgresql_pg_master_5432 is UP, reason: Layer7 check passed, code: 200, check duration: 1ms. 2 active and 0 backup servers online. 0 sessions requeued, 0 total in queue.
[WARNING]  (7) : Server postgres/postgresql_pg_slave_5432 is DOWN, reason: Layer4 timeout, check duration: 3004ms. 1 active and 0 backup servers left. 0 sessions active, 0 requeued, 0 remaining in queue.
```

Проверка адреса, `synchronous_standby_names` и чтения через `postgres_entrypoint:5432`:
```text
 inet_server_addr | pg_is_in_recovery 
------------------+-------------------
 172.26.0.2       | f
(1 row)

 synchronous_standby_names 
---------------------------
 
(1 row)

 id |      my_data      |        my_comment        
----+-------------------+--------------------------
  1 | my important data | is this line replicated?
  2 | via haproxy       | before leader stop
(2 rows)
```

Запись строки 3 через `postgres_entrypoint:5432`:
```text
SET
INSERT 0 1
 id |      my_data      |        my_comment        
----+-------------------+--------------------------
  1 | my important data | is this line replicated?
  2 | via haproxy       | before leader stop
  3 | after failover    | written to new leader
(3 rows)
```

**Результат:** и чтение, и запись через HAProxy **успешно выполнились**. Подключение на порт `5432` автоматически перенаправилось на новый лидер `pg-master` (`172.26.0.2`), и третья строка записалась без ошибок.

На странице статистики HAProxy (`http://localhost:7000`) роли обновились: `postgresql_pg_master_5432` перешёл в `UP` (`L7OK/200`), а остановленный `postgresql_pg_slave_5432` перешёл в `DOWN` (`L4TOUT`).

![Статистика HAProxy после переключения](screenshots/02_haproxy_after_failover.png)

### 2. Что произошло после выключения лидера

1. **Остановка `pg-slave`:** при получении сигнала от `docker stop` PostgreSQL выполнил быструю остановку (`fast shutdown`), а Patroni закрыл сессию в ZooKeeper и освободил замок лидера.
2. **Выбор нового лидера (`pg-master`):** реплика `postgresql0` зафиксировала обрыв репликации (`replication terminated by primary server`), захватила освободившийся замок в ZooKeeper (`promoted self to leader by acquiring session lock`) и открыла новый **Timeline 2**.
3. **Почему запись осталась доступной при `synchronous_mode: true`:** по умолчанию `synchronous_mode_strict` имеет значение `false`. Оставшись без синхронной реплики, Patroni автоматически очистил `synchronous_standby_names` (подтверждается пустым выводом `SHOW synchronous_standby_names;`), поэтому новый мастер не заблокировал запись.
4. **Переключение в HAProxy:** проверка на порту `8008` получила `200 OK` от `pg-master` и таймаут от `pg-slave`, после чего весь трафик с порта `5432` пошёл на новый мастер без изменения настроек клиента.

### 3. Проверка возврата остановленной ноды и тест через веб-клиент БД (Adminer)

После завершения эксперимента контейнер `pg-slave` был запущен повторно (`docker start pg-slave`).

Статус кластера (`docker exec pg-master patronictl -c /postgres0.yml list`):
```text
+ Cluster: my_cluster (7714406027119128608) ---------+----+-------------+-----+------------+-----+
| Member      | Host      | Role         | State     | TL | Receive LSN | Lag | Replay LSN | Lag |
+-------------+-----------+--------------+-----------+----+-------------+-----+------------+-----+
| postgresql0 | pg-master | Leader       | running   |  2 |             |     |            |     |
| postgresql1 | pg-slave  | Sync Standby | streaming |  2 |   0/5002998 |   0 |  0/5002998 |   0 |
+-------------+-----------+--------------+-----------+----+-------------+-----+------------+-----+
```

Фрагмент логов вернувшейся ноды `pg-slave` (`docker logs pg-slave`):
```text
2026-12-01 19:35:45,088 INFO: Lock owner: postgresql0; I am postgresql1
2026-12-01 19:35:45,139 INFO: starting as a secondary
2026-12-01 19:35:45.623 UTC [40] LOG:  entering standby mode
2026-12-01 19:35:45.651 UTC [44] LOG:  fetching timeline history file for timeline 2 from primary server
2026-12-01 19:35:45.660 UTC [40] LOG:  new target timeline is 2
2026-12-01 19:35:45.661 UTC [44] LOG:  restarted WAL streaming at 0/5000000 on timeline 2
2026-12-01 19:35:45,708 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
```

Patroni на вернувшейся ноде определил нового лидера (`postgresql0`), перевёл PostgreSQL в режим `standby`, загрузил историю **Timeline 2** и возобновил потоковую репликацию. Нода `postgresql1` вернулась в кластер со статусом `Sync Standby` (`Lag = 0`), а третья строка, записанная во время её отсутствия, появилась на ней автоматически (благодаря `use_slots: true`, `use_pg_rewind: true` и `wal_log_hints: "on"`).

Для наглядной проверки через графический клиент БД (Adminer) выполнены 3 контрольных теста:

1. **Подключение через HAProxy (`postgres_entrypoint`)** - запрос попал на нового лидера `172.26.0.2` (`pg_is_in_recovery = f`), успешно добавлена 4-я строка (`via haproxy adminer`):

![Запись и чтение через HAProxy в Adminer](screenshots/03_adminer_haproxy_write.png)

2. **Подключение напрямую к вернувшейся реплике (`pg-slave`)** - сервер `172.26.0.3` работает в режиме восстановления (`pg_is_in_recovery = t`), все 4 строки (включая строку 3, записанную во время простоя, и свежую строку 4) на месте:

![Чтение реплицированных данных на pg-slave в Adminer](screenshots/04_adminer_standby_replicated.png)

3. **Попытка записи напрямую на реплику (`pg-slave`)** - отклонена с ошибкой `ERROR: cannot execute INSERT in a read-only transaction`:

![Отказ записи на реплике pg-slave в Adminer](screenshots/05_adminer_standby_readonly.png)

---

## Вопросы

### 1. В чём разница между `expose` и `ports` в `docker-compose.yml`?

- **`expose`** открывает порт только внутри внутренней сети Docker Compose для общения между контейнерами, не публикуя его на хостовой машине. Порт `8008` (REST API Patroni) вынесен в `expose`, потому что к нему обращается только HAProxy внутри сети, а открывать его наружу не нужно.
- **`ports`** делает порт доступным внутри сети и дополнительно пробрасывает его на хост (например, `5433:5432`), благодаря чему к БД можно подключиться с компьютера.

**Главное отличие:** `expose` открывает порт только соседним контейнерам внутри Docker-сети, а `ports` публикует его ещё и наружу на хост.

### 2. Пересоберётся ли образ при обычном перезапуске compose-проекта, после правки `postgresX.yml` или после правки `Dockerfile`? Почему?

- **Обычный перезапуск** (`docker compose restart` или `down` + `up -d` без `--build`): образ **не пересоберётся**, Docker Compose повторно использует уже существующий локальный образ `localhost/postgres:patroni`.
- **Правка `postgres0.yml` / `postgres1.yml`:** при обычном `up -d` образ **не пересоберётся**, и контейнеры продолжат работать со старыми конфигами, так как файлы скопированы внутрь образа инструкцией `COPY`, а не примонтированы как volume (в отличие от `haproxy.cfg`). Для применения правок нужен `docker compose up -d --build` - тогда верхние слои возьмутся из кэша, а пересоберётся только слой `COPY` и слои ниже него.
- **Правка `Dockerfile`:** обычный `up -d` также **не пересоберёт** образ автоматически - нужен флаг `--build` (или `docker compose build`). При сборке кэш сбросится начиная с первой изменённой инструкции, и все последующие слои соберутся заново.

**Итог:** без явного `--build` Docker Compose никогда не пересобирает уже существующий локальный образ, даже если изменены `Dockerfile` или файлы из `COPY`.

---

## Вывод

Развёрнут высокодоступный кластер PostgreSQL 15 на базе Patroni, ZooKeeper и HAProxy в Docker. В ходе проверки подтверждены потоковая репликация, защита реплики от записи, автоматическое переключение лидера при остановке мастера без смены адреса подключения и автоматическая синхронизация данных при возврате выключенной ноды в кластер.
