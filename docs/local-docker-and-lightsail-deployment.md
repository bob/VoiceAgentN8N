# Локальная разработка и деплой n8n на Lightsail

## Цель и границы

Сначала поднять отдельный n8n локально в Docker, настроить транскрипцию и ветки diary/notes без S3. После проверки перенести workflows и credentials на Linux AWS Lightsail и организовать деплой через GitHub Actions.

Документ содержит готовую локальную конфигурацию и план реализации deployment для агента. Реальные сервер, secrets и Actions ещё не созданы.

Текущий VoiceAgent использует localhost:5678. Новый стенд запускается на 5679 с отдельным volume, чтобы не затронуть рабочую систему.

## 1. Запуск локально

Предварительно установить и запустить Docker Desktop. Проверить:

```bash
docker --version
docker compose version
```

Клонировать этот репозиторий через свою GitHub-авторизацию:

```bash
git clone git@github.com:bob/VoiceAgentN8N.git
cd VoiceAgentN8N
mkdir -p deploy/local
```

Создать deploy/local/.env:

```dotenv
N8N_VERSION=2.47.4
N8N_ENCRYPTION_KEY=REPLACE_WITH_RANDOM_SECRET
```

Для работы только с локальной формой достаточно этих двух переменных. Для Telegram добавьте в `deploy/local/.env` строку `N8N_WEBHOOK_URL=https://n8n.example.com/`, подставив свой HTTPS-адрес. В Compose по умолчанию используется `http://localhost:5679/`. Реальный домен храните в игнорируемом файле `.env`.

Версия 2.47.4 — зафиксированный пример stable на момент подготовки инструкции; при реализации проверить доступность и использовать одинаковую протестированную версию локально и на сервере. Не использовать latest для повторяемого деплоя.

Сгенерировать ключ командой и вручную вставить вывод в .env:

```bash
openssl rand -hex 32
```

Ключ сохранить: он нужен для расшифровки credentials. Не менять при рестартах.

Добавить в корневой .gitignore до сохранения конфигурации:

```gitignore
.env
.env.*
!.env.example
**/.env
**/.env.*
!**/.env.example
backups/
credentials*.json
.DS_Store
```

Создать deploy/local/compose.yaml:

```yaml
name: voiceagentn8n-local

services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:${N8N_VERSION:?Set N8N_VERSION}
    restart: unless-stopped
    ports:
      - "127.0.0.1:5679:5678"
    environment:
      N8N_HOST: localhost
      N8N_PORT: "5678"
      N8N_PROTOCOL: http
      N8N_WEBHOOK_URL: ${N8N_WEBHOOK_URL:-http://localhost:5679/}
      N8N_EDITOR_BASE_URL: http://localhost:5679/
      N8N_ENCRYPTION_KEY: ${N8N_ENCRYPTION_KEY:?Set encryption key}
      N8N_SECURE_COOKIE: "false"
      GENERIC_TIMEZONE: Europe/Lisbon
      TZ: Europe/Lisbon
      N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS: "true"
      N8N_DIAGNOSTICS_ENABLED: "false"
      EXECUTIONS_DATA_PRUNE: "true"
      EXECUTIONS_DATA_MAX_AGE: "168"
    volumes:
      - n8n_data:/home/node/.n8n
    logging:
      driver: json-file
      options:
        max-size: "5m"
        max-file: "3"

volumes:
  n8n_data:
```

Запуск:

```bash
cd deploy/local
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=100 n8n
```

Открыть http://localhost:5679 и создать owner account. Добавить OpenAI и одни общие GitHub credentials для приватного RECORDS_REPOSITORY в UI. Выбрать эти GitHub credentials в обоих узлах сохранения: diary и notes используют один репозиторий и Git-ветку main, с директориями diary/ и notes/. Подготовка репозитория описана в [инструкции diary](diary-github-branch.md#1-подготовить-общий-репозиторий-записей).

Остановка:

```bash
docker compose down
```

Не добавлять -v: это удаляет постоянный volume. SQLite, workflows и encrypted credentials находятся в n8n_data. Не хранить data directory или базу в Git.

## 2. Локальная замена S3: форма загрузки

Самый простой вход без S3/SNS: встроенный n8n Form Trigger с полем File.

Схема:
Form Trigger → Prepare Recording → Transcribe Audio → Route Transcript → diary/notes → GitHub.

В production меняются только входные узлы:
SNS Trigger → извлечение события → S3 Download → Prepare Recording → та же обработка.

### Form Trigger

1. Создать отдельный экспериментальный workflow.
2. Добавить n8n Form Trigger, назвать Local Audio Upload. В **Authentication** выбрать **n8n User Auth** и включить **Require Workflow Execute Permission**. Если версия узла не поддерживает эту настройку, используйте **Basic Auth** с отдельными credentials.
3. Добавить поле типа File с именем/Field Name audio.
4. Выключить multiple files, если опция доступна.
5. Ограничить выбор подходящими аудиоформатами; для первого теста короткий m4a до 25 МБ.
6. Нажать Execute Workflow и открыть Test URL, который показывает узел.
7. Выбрать файл на Mac и отправить форму.
8. В Output → Binary проверить имя бинарного поля. Ожидается audio; фактический output является источником истины.

Если поле называется иначе, указать его фактическое имя в транскрипции.

Form Trigger принимает файл напрямую, поэтому AWS credentials, S3 и публичный tunnel не нужны. Файл из iCloud можно выбрать в Finder после его загрузки на Mac. С телефона localhost Mac недоступен по адресу localhost; на первом этапе загрузку делать браузером на Mac.

Для длинных файлов отдельно решить лимит HTTP-входа n8n и лимит transcription API; повышение лимита формы не отменяет лимит OpenAI.

### Prepare Recording

Edit Fields, имя Prepare Recording:

- recording_id: постоянное значение для тестового аудио, например local-test-001;
- source: local-form;
- сохранить входные данные и binary.

Для другого аудио задавать другой ID. При повторе того же аудио оставлять прежний ID. ID из execution не обеспечивает защиту от дублей.

В установленной версии проверить Output → Binary после Edit Fields. Если есть опция Include Binary Data, включить её. Не удалять файл до транскрипции.

В OpenAI Transcribe Audio изменить Input Data Field Name на audio. Для HTTP Request fallback поставить у file → Input Data Field Name = audio. После S3 Download binary обычно называется data: на сервере вернуть data либо унифицировать имя на входе. Не забыть это различие.

Метаданные recording_id могут не сохраняться в JSON ответа модели. В GitHub использовать корректную item-ссылку на Prepare Recording, как в инструкциях веток.

### Быстрая проверка без аудио и оплаты транскрипции

Для отладки только роутера и оформления:
Manual Trigger → Edit Fields → Route Transcript.

Edit Fields задаёт text с примером транскрипции и recording_id. Для соответствия выражениям веток назвать узел Prepare Recording или скорректировать ссылки. Подключить к классификатору, минуя транскрипцию.

При тестах GitHub использовать тот же RECORDS_REPOSITORY и Git-ветку main с фиксированными префиксами sandbox/diary/ и sandbox/notes/ в соответствующих узлах. После проверки вернуть префиксы diary/ и notes/. Не создавать повторные записи по случайным execution ID.

## 3. Подготовить workflows к переносу

1. Проверить локально обе ветки и fallback Other → notes.
2. Сохранить исходный экспорт в игнорируемой папке `backups/`. В `workflows/` помещать только очищенные неактивные шаблоны.
3. Перед коммитом удалить данные запусков, закреплённые данные, бинарные файлы, ключи, привязки credentials, адреса и идентификаторы экземпляра, вебхуков и таблиц. Заменить личные Telegram ID и имя приватного репозитория на обозначения из [инструкции по импорту](telegram-source-plan.md#1-импорт-шаблонов).
4. Создать credentials на сервере и выбрать их в узлах после импорта.
5. Проверить маршруты формы и Telegram и заново выбрать обработчик ошибок в настройках основного workflow.
6. Локальный Form workflow на сервере оставить неопубликованным либо удалить тестовый вход. Production использует SNS/S3.
7. После импорта проверить также условные имена узлов и recording_id.

Docker Compose деплоит сервис n8n, но сам по себе не публикует workflows из JSON. Эти два процесса должны быть описаны отдельно.

## 4. Lightsail Linux: первоначальная подготовка

План для агента:

1. Создать Lightsail Linux instance с Ubuntu LTS; начать с 2 ГБ RAM для тестовой нагрузки, подобрать память по фактическим размерам binary и числу executions.
2. Назначить Static IP.
3. Настроить A record n8n.<domain> на Static IP.
4. Открыть 80/443. SSH ограничить доверенными источниками или управляемым runner. Порт 5678 наружу не открывать.
5. Установить Docker Engine и Compose plugin по официальной инструкции Ubuntu.
6. Создать deployment directory /opt/voiceagentn8n и пользователя deploy с согласованными правами. Доступ к Docker фактически даёт привилегии root.
7. Создать production .env на сервере с правами 600. Секреты не копировать в Git.
8. Подготовить persistent volume и резервное копирование.
9. Запустить n8n и reverse proxy Caddy с HTTPS.
10. Проверить readiness и внешний URL, создать owner account, credentials и импортировать workflow.
11. Только после проверки опубликовать production workflow и подключить SNS.

Lightsail не считать обычным EC2 с автоматически доступным instance profile: проверить фактическую поддержку выбранной авторизации. Для S3/SNS использовать ограниченные AWS credentials, если workload role недоступна.

### Production Compose — требования

Создать deploy/production/compose.yaml:

- n8n: та же фиксированная версия, что проверена локально;
- Caddy: зафиксированная версия, HTTP/HTTPS на 80/443;
- n8n без публичного ports; Caddy обращается к n8n:5678 в compose network;
- n8n_data mounted на /home/node/.n8n;
- caddy_data и caddy_config persistent для сертификатов;
- restart unless-stopped, ограниченные logs;
- без монтирования Docker socket;
- SQLite подходит для одного экземпляра без queue mode; PostgreSQL добавлять при конкретной необходимости.

Production environment:

```dotenv
N8N_HOST=n8n.example.com
N8N_PORT=5678
N8N_PROTOCOL=https
WEBHOOK_URL=https://n8n.example.com/
N8N_EDITOR_BASE_URL=https://n8n.example.com/
N8N_PROXY_HOPS=1
N8N_SECURE_COOKIE=true
GENERIC_TIMEZONE=Europe/Lisbon
TZ=Europe/Lisbon
N8N_ENCRYPTION_KEY=<stable-production-key>
```

N8N_PROXY_HOPS=1 предполагает ровно один reverse proxy Caddy. При другом количестве proxy пересмотреть.

Caddyfile:

```caddyfile
n8n.example.com {
    reverse_proxy n8n:5678
}
```

Домен заменить фактическим. Для первого выпуска использовать прямой DNS без дополнительного proxy, чтобы упростить TLS/webhook диагностику.

## 5. GitHub Actions — план реализации

Добавить .github/workflows/deploy.yml. Сначала workflow_dispatch; автоматический запуск по push main включить после успешного ручного деплоя.

### Репозиторий

Хранить:

- deploy/local/compose.yaml и .env.example;
- deploy/production/compose.yaml, Caddyfile и .env.example;
- deploy/scripts/deploy.sh и backup/rollback instructions;
- workflows/*.json без секретов/pinned data;
- Actions workflow.

### Actions secrets / variables

| Имя | Назначение |
| --- | --- |
| LIGHTSAIL_HOST | Static IP или SSH hostname |
| LIGHTSAIL_USER | deploy |
| LIGHTSAIL_SSH_KEY | Отдельный SSH private key для deployment |
| LIGHTSAIL_KNOWN_HOSTS | Заранее проверенный SSH host key |
| DEPLOY_PATH | /opt/voiceagentn8n |

Production .env и N8N_ENCRYPTION_KEY первоначально provision на сервере. Не пересоздавать ключ на каждом запуске Actions.

### Deployment job

1. Checkout проверенного commit. Сторонние Actions закрепить полным commit SHA.
2. Проверить Compose с несекретными example env и структуру экспортированных JSON.
3. Установить concurrency для production; cancel-in-progress=false.
4. Настроить SSH strict host checking с заранее проверенным known_hosts. Не отключать проверку и не доверять одному ssh-keyscan из той же непроверенной сессии.
5. Передать только deployment files в releases/<commit-sha> через rsync/scp.
6. На сервере проверить наличие production .env и стабильных volumes.
7. Выполнить backup перед изменением версии n8n.
8. docker compose config --quiet, pull, up -d.
9. Проверить внутренний /healthz/readiness и внешний HTTPS.
10. Записать deployed commit SHA и результат проверки. При сбое сохранить logs и не удалять volumes.

Во всех production releases фиксировать compose project name, например voiceagentn8n-production. Иначе запуск из нового release directory может создать новую базу/volumes. Production .env подключать явным --env-file и не выводить docker compose config с раскрытыми secrets в logs.

GitHub-hosted runners не имеют постоянного исходящего IP. Не обещать работу SSH с firewall, разрешающим только домашний IP. Выбрать явное решение: отдельный self-hosted runner с известным адресом/сетевым доступом либо контролируемая схема доступа для hosted runners. Не включать глобальный SSH 0.0.0.0/0 автоматически.

### Workflows и credentials

Первый деплой: импортировать JSON через UI, выбрать production credentials, проверить вручную, затем publish. Это самый простой начальный вариант.

Позже автоматизировать через поддерживаемый n8n API или CLI под проверенную версию. Зафиксировать mapping workflow IDs и credentials, стратегию update/publish и backup. Не импортировать все workflows вслепую при каждом deploy: возможны дубликаты и непреднамеренная публикация тестового Form Trigger.

UI-изменения на production сами по себе не попадают в Git: назначить источник истины и экспортировать согласованные изменения.

## 6. Backup и rollback

- Резервировать n8n_data и production encryption key раздельно и защищённо.
- Для SQLite простой корректный backup — остановить n8n на время копирования volume; live tar базы без согласования записи не считать надёжным.
- Проверить восстановление на отдельном экземпляре.
- Lightsail snapshot полезен, но не заменяет проверенную процедуру восстановления приложения.
- Перед обновлением версии сохранить совместимый backup базы и конфигурацию.
- При миграции БД откат одного Docker image может не сработать: восстанавливать соответствующую версию базы/volume из backup.
- Никогда не выполнять docker compose down -v в deployment.
- Backup не хранить в Git.

## 7. Критерии готовности

Локально:

- новый n8n на 5679, старый на 5678 работает;
- форма загружает аудио без S3;
- gpt-4o-transcribe возвращает text;
- diary сохраняется в diary/, всё остальное в notes/ одного приватного RECORDS_REPOSITORY, в Git-ветке main;
- restart контейнера сохраняет workflows/credentials.

На AWS:

- HTTPS и owner login работают;
- импорт и credentials проверены;
- SNS подписка подтверждена;
- S3 file запускает workflow, повтор не создаёт дубль;
- Actions обновляет контейнер без потери данных;
- backup и восстановление проверены;
- тестовый вход не опубликован для общего доступа.

## Источники

- [n8n Docker Compose](https://docs.n8n.io/hosting/installation/server-setups/docker-compose/)
- [n8n Form Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.formtrigger/)
- [Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [n8n CLI](https://docs.n8n.io/hosting/cli-commands/)
- [GitHub Actions deployment environments](https://docs.github.com/en/actions/deployment/targeting-different-environments/managing-environments-for-deployment)
