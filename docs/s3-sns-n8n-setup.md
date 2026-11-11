# S3 → SNS → AWS SNS Trigger в n8n

## Назначение

Запускать workflow при появлении нового аудиофайла в S3 без периодического просмотра всего бакета.

Связанный документ: [Загрузка с iPhone в S3](s3-iphone-upload-plan.md).

Это инструкция по настройке. Ресурсы AWS и узлы n8n этим документом не создаются. Рабочую систему VoiceAgent не отключать; для проверки создать отдельный workflow.

## Схема

S3 отправляет ObjectCreated в SNS Standard topic. SNS доставляет уведомление по HTTPS в AWS SNS Trigger. Workflow извлекает bucket и key, проверяет повторную обработку и скачивает аудио узлом AWS S3.

Через SNS передаются метаданные, не само аудио. Приватный бакет остаётся приватным.

## 1. Предварительные условия

Подготовить:

- бакет с входящими объектами incoming/;
- AWS account ID и регион, например eu-central-1;
- n8n с публичным HTTPS-адресом и действительным сертификатом;
- AWS credentials для n8n;
- постоянное хранилище статусов обработки.

Текущий localhost:5678 недоступен для SNS. Для локального тестирования нужен временный HTTPS-туннель с корректным WEBHOOK_URL; для постоянной работы использовать сервер с доменом.

Для n8n за reverse proxy задать внешний URL, например:

```env
WEBHOOK_URL=https://n8n.example.com/
N8N_EDITOR_BASE_URL=https://n8n.example.com/
```

Настройки TLS и доверенных proxy согласовать с фактическим способом развёртывания. Внешний webhook не должен перенаправлять SNS на страницу входа или дополнительный интерактивный login. Редактор n8n может оставаться защищённым отдельно.

## 2. Создать SNS topic

AWS Console → Amazon SNS → Topics → Create topic:

| Поле | Значение |
| --- | --- |
| Type | Standard |
| Name | voiceagent-audio-uploaded |
| Region | Тот же регион, что у S3 bucket |

Прямые уведомления S3 не поддерживают SNS FIFO topic.

Сохранить ARN:

`arn:aws:sns:eu-central-1:ACCOUNT_ID:voiceagent-audio-uploaded`

Для первого варианта не включать отдельный KMS customer managed key для SNS. Если шифрование SNS через KMS необходимо, дополнительно настроить key policy для S3 по документации AWS. Шифрование объектов S3 SSE-S3 — отдельная настройка.

## 3. Разрешить S3 публиковать в topic

SNS → Topics → topic → Edit → Access policy.

Добавить следующий statement к существующему массиву Statement, сохранив необходимые текущие правила. Заменить ACCOUNT_ID, BUCKET_NAME и регион:

```json
{
  "Sid": "AllowVoiceAgentBucketPublish",
  "Effect": "Allow",
  "Principal": {
    "Service": "s3.amazonaws.com"
  },
  "Action": "sns:Publish",
  "Resource": "arn:aws:sns:eu-central-1:ACCOUNT_ID:voiceagent-audio-uploaded",
  "Condition": {
    "ArnEquals": {
      "aws:SourceArn": "arn:aws:s3:::BUCKET_NAME"
    },
    "StringEquals": {
      "aws:SourceAccount": "ACCOUNT_ID"
    }
  }
}
```

Это resource policy SNS topic. Она отличается от IAM policy пользователя или роли n8n.

## 4. Подготовить права n8n

Узел AWS SNS Trigger использует AWS credentials. Выдать права на создание/проверку подписки и её удаление при остановке workflow. Базовая policy для одного topic:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageVoiceAgentTopicSubscription",
      "Effect": "Allow",
      "Action": [
        "sns:Subscribe",
        "sns:GetTopicAttributes",
        "sns:ListSubscriptionsByTopic"
      ],
      "Resource": "arn:aws:sns:eu-central-1:ACCOUNT_ID:voiceagent-audio-uploaded"
    },
    {
      "Sid": "ManageVoiceAgentSubscription",
      "Effect": "Allow",
      "Action": [
        "sns:Unsubscribe",
        "sns:GetSubscriptionAttributes"
      ],
      "Resource": "arn:aws:sns:eu-central-1:ACCOUNT_ID:voiceagent-audio-uploaded:*"
    }
  ]
}
```

Некоторым версиям узла для выпадающего списка topic требуется sns:ListTopics с Resource "*". Добавить только если нужно выбрать topic из списка; если интерфейс допускает ARN, указать его напрямую. При AccessDenied проверить конкретное действие и ARN в ошибке: фактические вызовы зависят от версии узла.

Для AWS S3 Download выдать отдельное разрешение:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::BUCKET_NAME/incoming/*"
    }
  ]
}
```

ListBucket требуется при просмотре списка объектов, но не для скачивания по известному ключу. При SSE-KMS для объектов потребуется также соответствующий доступ к KMS.

Credentials загрузить в хранилище credentials n8n, не в JSON workflow. Для AWS deployment использовать role/temporary credentials, если выбранный способ авторизации узла их поддерживает; иначе выделенные credentials с ограниченными правами.

## 5. Добавить AWS SNS Trigger

Узел встроенный: устанавливать community package не требуется.

1. Создать workflow «VoiceAgentN8N — S3 audio received».
2. Нажать Add first step / «+».
3. Найти AWS SNS Trigger. Не путать с AWS SNS — обычным узлом публикации.
4. Выбрать AWS credentials и регион.
5. Указать созданный topic: по ARN либо из списка, в зависимости от версии интерфейса.
6. Сохранить и опубликовать/активировать workflow.

Узел создаёт HTTPS subscription на topic. SNS отправляет SubscriptionConfirmation, после подтверждения подписка должна иметь действительный ARN, а не PendingConfirmation.

Проверить в SNS → topic → Subscriptions:

- protocol: HTTPS;
- endpoint: внешний webhook n8n;
- status: Confirmed.

Не создавать вручную вторую подписку, если trigger уже создал её. Не включать Raw Message Delivery вручную: оставить формат, ожидаемый встроенным узлом.

При ручном режиме Listen for test event используется тестовый webhook. Production URL работает у опубликованного workflow. После тестирования проверить, что не осталось лишних тестовых подписок.

## 6. Включить уведомления S3

S3 → bucket → Properties → Event notifications → Create event notification:

| Поле | Значение |
| --- | --- |
| Event name | voiceagent-incoming-audio |
| Prefix | incoming/ |
| Suffix | Пусто |
| Event types | All object create events / s3:ObjectCreated:* |
| Destination | SNS topic |
| SNS topic | voiceagent-audio-uploaded |

Все события создания включают как обычный PUT, так и завершённую multipart-загрузку. Если используется только .m4a, можно задать suffix .m4a. Для разных форматов проще оставить suffix пустым и отфильтровать расширения в workflow.

При сохранении AWS проверяет destination и может отправить s3:TestEvent. Это служебное сообщение; его не нужно транскрибировать.

Не направлять сюда результаты из других префиксов: иначе запись результата может повторно запустить обработку.

## 7. Собрать следующие узлы

### 7.1 Извлечь сообщение S3

Сначала получить тестовое выполнение и посмотреть output AWS SNS Trigger: в разных версиях он может содержать уже разобранное сообщение либо SNS envelope с JSON-строкой Message.

Если Message остаётся строкой, в Edit Fields создать поле event выражением:

```javascript
{{ JSON.parse($json.Message) }}
```

Использовать фактический путь из output, если envelope вложен иначе. Если сообщение уже объект — JSON.parse не нужен.

### 7.2 Отфильтровать служебные сообщения

IF: проверить наличие массива event.Records. Сообщения без Records, включая s3:TestEvent, завершать без ошибки.

### 7.3 Разделить Records

Split Out → поле event.Records. Обрабатывать каждый record отдельно, даже если обычно приходит один.

### 7.4 Подготовить bucket и key

Edit Fields:

- bucket: значение record.s3.bucket.name;
- key: декодированное значение record.s3.object.key;
- size: record.s3.object.size;
- event_name: record.eventName;
- sequencer: record.s3.object.sequencer.

Для object key требуется URL-декодирование с обработкой "+" как пробела:

```javascript
{{ decodeURIComponent($json.record.s3.object.key.replace(/\+/g, ' ')) }}
```

Здесь record — условное имя поля. После Split Out взять фактический путь из output.

IF / Filter:

- имя события начинается с ObjectCreated:;
- bucket совпадает с настроенным бакетом;
- key начинается с incoming/;
- расширение входит в согласованный список аудио.

### 7.5 Защита от повторов

До транскрипции проверить upload_id / bucket + key в постоянном хранилище. Для уникальных неизменяемых ключей этого достаточно для идентификации; если разрешена перезапись, учитывать versionId и порядок событий.

Последовательность «прочитать статус → IF → записать running» не исключает одновременную обработку. Для надёжной схемы нужен условный захват записи, например DynamoDB conditional write, и восстановление зависших running.

Сохранять paid result до записи итоговых документов. Не включать слепой автоматический повтор всего workflow после частичного успеха.

### 7.6 Скачать аудио

Добавить AWS S3:

- Resource: File;
- Operation: Download;
- Bucket: подготовленное поле bucket;
- File Key: подготовленное поле key;
- Binary output: например data, если это поле доступно в версии узла.

Проверить, что выход содержит binary-файл. Далее подключить транскрипцию. Для длинных записей отдельно решить ограничения размера и разбиение аудио.

## 8. Проверка

1. Опубликовать workflow и проверить HTTPS subscription.
2. Загрузить короткий файл в incoming/test-<uuid>.m4a.
3. Убедиться, что n8n получил event с правильными bucket и key.
4. Проверить скачивание исходного аудио.
5. Загрузить файл за пределами incoming/: workflow не должен запускаться от этого правила.
6. Проверить имя с пробелом/кириллицей: key должен корректно декодироваться.
7. Повторно передать то же событие на этапе тестирования: платная обработка не должна повторяться.
8. Проверить реальную отправку через быструю команду iPhone.

S3 Event Notifications доставляются как минимум один раз, возможны повторы и изменение порядка. Обычно доставка быстрая, но мгновенное выполнение не гарантируется.

## 9. Диагностика

| Симптом | Что проверить |
| --- | --- |
| S3 не сохраняет notification configuration | Topic Standard, одинаковый регион, SNS access policy, KMS policy |
| Subscription PendingConfirmation | Публичный HTTPS, сертификат, WEBHOOK_URL, reverse proxy, опубликованный workflow |
| Trigger не запускается | incoming/ prefix, правильный topic, subscription endpoint, production/test режим |
| Приходит s3:TestEvent | Это ожидаемая проверка; пропустить |
| Download возвращает NoSuchKey | Правильный путь в JSON и декодирование key |
| AccessDenied при скачивании | IAM s3:GetObject и, при необходимости, KMS |
| Одна запись обрабатывается несколько раз | Дублирующиеся subscriptions и защита от повторов |
| SNS доставил event, но обработка потерялась | Сохранение задания до платной обработки, журнал ошибок и механизм повторов |

SNS Trigger не заменяет долговременную очередь задач. Для первой версии достаточно с постоянной регистрацией входящих заданий; при повышенных требованиях к восстановлению добавить SQS.

## Документация

- [n8n: AWS SNS Trigger](https://docs.n8n.io/integrations/builtin/trigger-nodes/n8n-nodes-base.awssnstrigger/)
- [n8n: AWS S3](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.awss3/)
- [n8n: AWS credentials](https://docs.n8n.io/integrations/builtin/credentials/aws/)
- [AWS: разрешения S3 на SNS destination](https://docs.aws.amazon.com/AmazonS3/latest/userguide/grant-destinations-permissions-to-s3.html)
- [AWS: события S3 и поддерживаемые destinations](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-event-types-and-destinations.html)
- [AWS: формат S3 event](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-content-structure.html)
