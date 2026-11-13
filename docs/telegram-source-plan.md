# Подключить Telegram к существующему workflow загрузки аудио

Форма и Telegram принимают текст и аудио. Они используют общие узлы транскрипции, классификации, оформления и сохранения в GitHub.

## 1. Импорт шаблонов

В один проект n8n импортируйте [Voice Agent Workflow](../workflows/Voice%20Agent%20Workflow.json) и [Notify Workflow Error](../workflows/Notify%20Workflow%20Error.json). Оба шаблона неактивны. Перед запуском настройте их в редакторе. Сохраняйте персональные значения только в своём экземпляре n8n.

| Где | Что настроить |
| --- | --- |
| On form submission | Сохраните **n8n User Auth** и **Require Workflow Execute Permission**. Если вход через n8n недоступен, настройте **Basic Auth** или отключите форму. |
| Telegram Trigger | Замените `TELEGRAM_USER_ID` и `TELEGRAM_CHAT_ID` на разрешённые числовые ID. Оставьте оба ограничения включёнными. |
| Prepare Telegram Input | В первой строке кода замените `TELEGRAM_BOT_ID` на числовой ID бота. Полный токен храните в credentials. |
| Notify Owner | Замените `TELEGRAM_OWNER_CHAT_ID` на ID личного чата с ботом. |
| Узлы Telegram, OpenAI и GitHub | Выберите свои credentials для каждого сервиса. |
| Create a diary file, Create a note file | Замените `RECORDS_OWNER` и `RECORDS_REPOSITORY` на владельца и имя приватного репозитория записей. |
| Data Table | Все семь узлов ищут таблицу `telegram_records` по имени. Создайте её по инструкции в разделе 3, если её ещё нет. |
| Settings → Error workflow | После настройки и публикации обработчика выберите **Notify Workflow Error** в основном workflow. |

Фильтры Telegram действуют только на сообщения бота. Для [веб-формы](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.formtrigger/#using-n8n-user-auth) проверка доступа выполняется отдельно. Проверьте адреса формы и Telegram в своём экземпляре. Для Telegram нужен доступный по HTTPS адрес из [локальной конфигурации](local-docker-and-lightsail-deployment.md).

Ниже приведён план ручной сборки и проверки. В шаблонах узлы уже соединены. При импорте не дублируйте их. В режиме **Expression** вставляйте `{{ ... }}`, в **Fixed** — обычный текст, в **Code** — JavaScript без внешних `{{ ... }}`.

## 2. Итоговая схема

```text
On form submission → Edit Fields → Form Input Type
    text → Prepare Recording
    file → Prepare Audio Context

Prepare Audio Context → Transcribe a recording → Restore Audio Context → Prepare Recording
Prepare Recording → Save Source → Route Transcript

Telegram Trigger → Prepare Telegram Input → Only New Message
  → Register Message → Input Type
    text     → Prepare Recording
    voice    → Download Voice → Check Voice Binary → Prepare Audio Context
    fallback → Show Help → конец

Route Transcript [diary] → Format Diary → Save Diary Draft → Create a diary file ─┐
Route Transcript [notes] → Format Notes → Save Notes Draft → Create a note file ──┤
Route Transcript [Other] → тот же Format Notes                                  ↓
                                                                          Saved File
                                                                              ↓
                                                                          Mark Saved
                                                                              ↓
                                                                    Telegram Reply Needed
                                                                      true → Confirm
                                                                      false → конец
```

**Новые узлы:** Prepare Audio Context, Check Voice Binary, Restore Audio Context, Prepare Recording, Save Source, Save Diary Draft, Save Notes Draft, Saved File, Mark Saved, Telegram Reply Needed, Confirm.

В одном execution работает один источник. Альтернативные ветки соединяются с одним обычным входом узла; Merge с ожиданием двух источников здесь не нужен. Отдельный workflow обработки Telegram и копии классификатора/форматировщиков не создаём.

## 3. Подготовить существующий workflow и таблицу

### Перед изменениями

1. Сохранить резервный экспорт текущего workflow в игнорируемой папке `backups/`.
2. Если он опубликован, сделать **Unpublish** и дождаться завершения активных executions. Это временно отключит и production-форму, и Telegram-вход этого workflow.
3. Выбрать credentials Telegram, OpenAI и GitHub. Во всех Telegram-узлах использовать credentials одного бота. Токены в поля узлов и код не вставлять.
4. В обоих GitHub-узлах заменить `RECORDS_OWNER` и `RECORDS_REPOSITORY` на владельца и имя приватного репозитория записей. Выбрать ветку `main` для обеих директорий `diary/` и `notes/`.

### Таблица telegram_records

В Only New Message и Register Message уже выбрана **telegram_records**. Продолжаем работать с ней; повторно импортировать CSV и создавать telegram_records_ready не требуется.

В Register Message экспорт содержит mapping для 17 столбцов. Проверить их наличие в Data tables:

```text
recording_id, source, input_type, chat_id, message_id, update_id,
voice_file_id, voice_size, caption, text, path_prefix, status,
category, markdown, file_path, file_url, commit_sha
```

`voice_size` — Number, остальные — String. Системные `id`, `createdAt`, `updatedAt` не изменять. Все новые Data Table-узлы направить в **эту же таблицу**.

Таблица будет хранить результаты обоих входов: `source = telegram` или `source = local-form`. Это позволяет сохранить общую обработку и восстанавливать готовый Markdown после ошибки GitHub. Имя telegram_records оставляем существующим.

Только при переносе в другой экземпляр, где таблицы ещё нет: импортировать [telegram_records.csv](../imports/telegram_records.csv), назвать таблицу telegram_records, проверить типы и удалить техническую строку `__schema_template__`. Экспорт workflow не переносит строки таблицы.

### Повторы production-сообщений

Пара **Only New Message → Register Message** проверяет наличие строки и затем вставляет её. Для последовательной обработки в одном self-hosted экземпляре regular mode добавить в `environment` n8n в [compose.yaml](../deploy/local/compose.yaml):

```yaml
N8N_CONCURRENCY_PRODUCTION_LIMIT: "1"
```

В текущем Compose этой настройки нет. После изменения применить конфигурацию из корня проекта:

```bash
docker compose -f deploy/local/compose.yaml --env-file deploy/local/.env up -d n8n
```

Лимит распространяется на все production workflows экземпляра, включая форму. Ручные executions им не ограничиваются: при Unpublish тестировать по одному. Проверка таблицы без сериализации не является атомарной блокировкой. Для нескольких экземпляров/queue mode нужна отдельная схема защиты от гонок. См. [Control concurrency](https://docs.n8n.io/hosting/scaling/concurrency-control/).

Если Telegram Trigger уже принимает сообщения, существующее HTTPS-подключение оставить. Один бот имеет один webhook: тестовый URL заменяет production URL. На время теста использовать Unpublish либо отдельного тестового бота, затем снова Publish. См. [Telegram Trigger: test и production](https://docs.n8n.io/integrations/builtin/trigger-nodes/n8n-nodes-base.telegramtrigger/common-issues/).

## 4. Проверить уже собранный Telegram-вход

Эти узлы уже есть — добавлять заново не нужно.

### Telegram Trigger и Prepare Telegram Input

В Telegram Trigger оставить **Updates → Message** и **Download Images/Files → выключено**. Проверить, что в **Restrict to User IDs** и **Restrict to Chat IDs** стоят разрешённые числовые ID.

В Prepare Telegram Input сохранить существующий JavaScript и **Run Once for Each Item**. Проверить:

- `BOT_ID` — числовой ID именно выбранного бота; полный токен здесь не нужен;
- `recording_id` имеет вид `tg-<bot_id>-<chat_id>-<message_id>`;
- обычный непустой текст → `input_type = text`;
- `message.voice.file_id` → `voice`, известный размер свыше 20 000 000 байт → `too_large`;
- команды, фото, документы, обычные аудиофайлы и стикеры → `help`;
- `PATH_PREFIX` — пустая строка: файлы сохраняются сразу в diary/ или notes/.

В существующем коде Prepare Telegram Input задать:

```javascript
const PATH_PREFIX = '';
```

Поле `path_prefix` оставляем пустым для совместимости с существующей таблицей. Дополнительная директория перед diary/ и notes/ не используется.

Повтор одного update даёт прежний recording_id. Новая отправка того же текста или аудио получает новый message ID и создаёт отдельную запись.

### Only New Message и Register Message

В **Only New Message** оставить:

| Поле | Значение |
| --- | --- |
| Operation | If Row Does Not Exist |
| Data table | telegram_records |
| Must Match | All Conditions |
| Column, Fixed из списка | recording_id (string) |
| Value, Expression | `{{ $('Prepare Telegram Input').item.json.recording_id }}` |
| Settings → Always Output Data | Выключено |

Если версия UI показывает отдельный Condition, выбрать Equals; если видны только Column и Value, равенство применяется самой операцией. Если recording_id отсутствует в списке, проверить столбцы **выбранной таблицы** и заново выбрать её в узле. Поле во входном JSON не создаёт столбец автоматически.

В **Register Message** оставить **Insert**, **Map Automatically**, **Optimize Bulk → выключено**. Output должен содержать вставленную строку с исходными полями. Повтор зарегистрированного ID, в том числе незавершённого, должен останавливаться на Only New Message с **0 items**. См. [операции Data Table](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.datatable/rows/).

### Input Type, Show Help, Download Voice

В **Input Type** оставить Rules, сравнение `input_type` с `text` и `voice`, имена выходов text/voice, **Fallback Output → Extra Output**, **Send data to all matching outputs → выключено**.

| Выход | Подключение |
| --- | --- |
| text, индекс 0 | Новый Prepare Recording, шаг 7 |
| voice, индекс 1 | Существующий Download Voice |
| fallback, индекс 2 | Существующий Show Help, его выход оставить свободным |

В **Show Help** оставить **Message → Send Message**, Chat ID `{{ $('Input Type').item.json.chat_id }}` и существующий текст подсказки. В Additional Fields явно выключить **Append n8n Attribution**. Модели и GitHub из этой ветки не вызываются, строка остаётся `ignored`.

В **Download Voice** проверить **File → Get**, File ID `{{ $('Input Type').item.json.voice_file_id }}`, **Download → включено**. После Execute step в Output → Binary должен появиться **data**. Пустой `additionalFields` в экспорте сам по себе не доказывает, что Download выключен: проверить переключатель и реальный output. См. [Telegram File Get](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.telegram/file-operations/).

## 5. Привести аудио обоих входов к binary.audio

### Существующий Edit Fields после формы

Оставить соединение **On form submission → Edit Fields**. В Edit Fields оставить **Manual Mapping**, **Include Other Input Fields → включено** и сохранение binary (**Include Binary Data → включено**, если опция показана).

| Name | Type | Значение в шаблоне |
| --- | --- | --- |
| recording_id | String | `{{ 'form-' + $execution.id }}` |
| source | String | local-form |
| input_type | String | `file` при наличии аудио, иначе `text` |
| caption | String | Текст подписи к аудио, если есть |
| text | String | Текст из формы |
| path_prefix | String | Пустая строка |

После Edit Fields проверить Output → Binary → **audio**. Поле формы уже называется audio; переименовывать его не нужно. См. [Edit Fields: сохранение binary](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.set/).

### Новый Code → Check Voice Binary

Подключить **Download Voice → Check Voice Binary**. Language → JavaScript, Mode → **Run Once for All Items**. Здесь Code нужен для чтения реального buffer через binary helper и сохранения binary-ссылки.

```javascript
const items = $input.all();
const output = [];

for (let i = 0; i < items.length; i++) {
    const file = items[i].binary?.data;
    if (!file) throw new Error('Download Voice не вернул binary.data');

    const buffer = await this.helpers.getBinaryDataBuffer(i, 'data');
    if (buffer.length === 0 || buffer.length > 20_000_000) {
        throw new Error('Аудио пустое или превышает 20 000 000 байт');
    }

    const audio = { ...file };
    // Нормализуем расширение только после проверки контейнера OGG.
    if (buffer.subarray(0, 4).toString('ascii') === 'OggS') {
        audio.fileName = 'voice.ogg';
        audio.mimeType = 'audio/ogg';
        audio.fileExtension = 'ogg';
    }

    output.push({
        json: { ...$('Input Type').itemMatching(i).json },
        binary: { audio },
        pairedItem: { item: i },
    });
}

return output;
```

Узел возвращает метаданные из Input Type через [itemMatching](https://docs.n8n.io/code/cookbook/builtin/itemmatching/) и передаёт файл под именем **audio**. Он не конвертирует OGG в M4A и не создаёт Base64 в JSON. Байты читаются через [getBinaryDataBuffer](https://docs.n8n.io/code/cookbook/code-node/get-binary-data-buffer/). Лимит скачивания облачного Bot API — [20 МБ](https://core.telegram.org/bots/api#getfile).

### Новый No Operation, do nothing → Prepare Audio Context

Добавить узел типа **No Operation, do nothing** и переименовать его в **Prepare Audio Context**. Внутри узла ничего настраивать не нужно.

На схеме протянуть три соединения:

1. От выхода **справа** у существующего **Edit Fields** — ко входу **слева** у **Prepare Audio Context**.
2. От выхода **справа** у нового **Check Voice Binary** — к **тому же входу слева** у **Prepare Audio Context**. В один вход будут приходить две линии.
3. От выхода **справа** у **Prepare Audio Context** — ко входу **слева** у существующего **Transcribe a recording**.

```text
Edit Fields ──────────┐
                     ├→ Prepare Audio Context → Transcribe a recording
Check Voice Binary ──┘
```

Удалить прежнюю прямую линию **Edit Fields → Transcribe a recording**. Теперь оба источника аудио идут через Prepare Audio Context. Этот узел пропускает данные пришедшей ветки дальше и не ждёт вторую: при загрузке через форму срабатывает Edit Fields, при голосовом из Telegram — Check Voice Binary.

Prepare Audio Context — общая точка ссылки на метаданные для аудио. На любом входе у него должны быть `recording_id`, `source`, `input_type`, `caption`, `path_prefix` и **binary.audio**.

## 6. Переиспользовать Transcribe a recording и вернуть контекст

В существующем **Transcribe a recording** сохранить credentials, **Resource → Audio**, **Operation → Transcribe a Recording**, **Input Data Field Name → audio**. Не добавлять отдельную транскрипцию Telegram. Обычный Telegram-текст этот узел обходит.

В экспорте у узла нет параметра `model`: из JSON нельзя заключить, что он использует `gpt-4o-transcribe`. Настройку модели не переносить из старого Telegram-плана как якобы уже выполненную. Если требуется именно модель из [инструкции транскрипции](s3-gpt-transcription-nodes.md), проверить возможности установленного узла и при необходимости заменить **этот один общий узел** HTTP-вариантом из той инструкции, сохранив имя **Transcribe a recording** и входное поле **audio**. Вторую цепочку транскрипции не создавать.

### Новый Edit Fields (Set) → Restore Audio Context

Подключить **Transcribe a recording → Restore Audio Context**. Mode → **JSON Output**, Include Other Input Fields → **выключено**. Всё поле JSON переключить в Expression:

```javascript
{{ (() => {
    const context = $('Prepare Audio Context').item.json;
    const transcript = $('Transcribe a recording').item.json.text;
    if (typeof transcript !== 'string' || !transcript.trim()) {
        throw new Error('Транскрипция пуста или отсутствует поле text');
    }

    // Подпись голосового дополняет текст, но не заменяет транскрипцию.
    const text = [context.caption, transcript]
        .filter(value => typeof value === 'string' && value.trim())
        .join('\n\n');
    return { ...context, text };
})() }}
```

В Output проверить `text`, `recording_id`, `source`, `path_prefix`. Для формы source должен быть local-form, для голосового — telegram с исходным chat_id. После транскрипции binary дальше не требуется.

## 7. Собрать общий контекст текста → Prepare Recording

Добавить **Edit Fields (Set)** с именем **Prepare Recording**. Подключить к одному входу:

- выход **text** существующего Input Type;
- новый Restore Audio Context.

Mode → **JSON Output**, Include Other Input Fields → **выключено**, поле JSON → Expression:

```javascript
{{ (() => {
    // Здесь сходятся текст Telegram и результат общей транскрипции.
    const input = $json;
    if (typeof input.text !== 'string' || !input.text.trim()) {
        throw new Error('Пустой исходный текст');
    }
    if (!['telegram', 'local-form'].includes(input.source)) {
        throw new Error('Неизвестный источник записи');
    }
    const validId = input.source === 'telegram'
        ? /^tg-[0-9]+-[-0-9]+-[0-9]+$/.test(input.recording_id ?? '')
        : /^[A-Za-z0-9_-]+$/.test(input.recording_id ?? '');
    if (!validId) throw new Error('Некорректный recording_id');

    return {
        recording_id: input.recording_id,
        source: input.source,
        input_type: input.input_type,
        chat_id: String(input.chat_id ?? ''),
        message_id: String(input.message_id ?? ''),
        update_id: String(input.update_id ?? ''),
        voice_file_id: input.voice_file_id ?? '',
        voice_size: Number(input.voice_size ?? 0),
        caption: input.caption ?? '',
        text: input.text,
        path_prefix: '',
        status: 'transcribed',
    };
})() }}
```

`$json` здесь используется на границе нормализации: пришёл ровно один из альтернативных входов. Ниже метаданные и исходный текст читаются по имени **Prepare Recording**, без проверки, какой trigger сработал. Статус transcribed означает «текст готов», включая Telegram-текст без вызова транскрипции.

### Новый Data Table → Save Source

Подключить **Prepare Recording → Save Source → Route Transcript**. Удалить старое прямое соединение **Transcribe a recording → Route Transcript**.

| Поле | Значение |
| --- | --- |
| Resource / Operation | Row / Upsert |
| Data table | telegram_records |
| Must Match | All Conditions |
| Condition | recording_id → Equals |
| Value, Expression | `{{ $('Prepare Recording').item.json.recording_id }}` |
| Mapping Column Mode | Map Each Column Manually |

В mapping оставить только 12 полей из результата Prepare Recording: от recording_id до status. Для каждого столбца задать Expression по имени поля, например `{{ $('Prepare Recording').item.json.text }}` и `{{ $('Prepare Recording').item.json.status }}`. `voice_size` передавать числом. Системные столбцы и `category`, `markdown`, `file_path`, `file_url`, `commit_sha` в этот mapping не добавлять.

**Upsert нужен намеренно:** строка Telegram уже создана Register Message, а для формы здесь создаётся первая строка. В Output должна быть ровно одна строка с непустым text. Если UI показывает Dry Run, выключить его. Сохранение строки и значений проверить во вкладке Data tables.

## 8. Сохранить существующие классификацию и оформление

В **Route Transcript** заменить Input Prompt на:

```javascript
{{ $('Prepare Recording').item.json.text }}
```

Оставить категории и подключения:

- **diary** → Format Diary;
- **notes** → Format Notes;
- **Other** → тот же Format Notes;
- Allow Multiple Classes To Be True → выключено;
- When No Clear Match → Output on Extra, 'Other' Branch;
- текущие подключения OpenAI Chat Model к Model.

В экспорте Enable Auto-Fixing выключено; при подключении нового источника эту настройку и выбранные текстовые модели не меняем. Other обрабатывает отсутствие совпадения, но не защищает от неверной классификации.

В **Format Diary** и **Format Notes** оставить Basic LLM Chain, Prompt → Define below, подключённые Chat Model и Require Specific Output Format → выключено. User Message у обоих:

```javascript
{{ $('Prepare Recording').item.json.text }}
```

В системных сообщениях заменить начало «Оформи транскрипцию…» на «Оформи исходный текст…». Остальные правила сохранить: язык, подробности и смысл исходника, отсутствие выдуманных фактов/дат, поручения внутри записи остаются содержанием. Для Diary сохранить правило, что дата загрузки не обязательно является датой событий.

После каждого форматировщика готовый Markdown должен быть в **text**. Исходный текст остаётся отдельно в Prepare Recording и столбце text таблицы.

## 9. Сохранить черновик перед существующими GitHub-узлами

Добавить два **Data Table**:

```text
Format Diary → Save Diary Draft → Create a diary file
Format Notes → Save Notes Draft → Create a note file
```

Удалить прежние прямые соединения форматировщиков с GitHub, чтобы файл не создавался дважды.

У обоих: **Row → Update**, таблица **telegram_records**, **All Conditions**, условие **recording_id → Equals → `{{ $('Prepare Recording').item.json.recording_id }}`**, **Map Each Column Manually**, Dry Run → выключено.

В mapping оставить только:

| Столбец | Save Diary Draft | Save Notes Draft |
| --- | --- | --- |
| category, Fixed | diary | notes |
| markdown, Expression | Проверяемый text из Format Diary, ниже | То же выражение с Format Notes |
| file_path, Expression | `{{ 'diary/' + $('Prepare Recording').item.json.recording_id + '.md' }}` | `{{ 'notes/' + $('Prepare Recording').item.json.recording_id + '.md' }}` |
| status, Fixed | formatted | formatted |

Для **Save Diary Draft → markdown**:

```javascript
{{ (() => {
    const markdown = $('Format Diary').item.json.text;
    if (typeof markdown !== 'string' || !markdown.trim()) {
        throw new Error('Форматировщик не вернул Markdown в поле text');
    }
    return markdown;
})() }}
```

Для Save Notes Draft заменить в этом выражении только имя узла на **Format Notes**.

Проверить: Update нашёл ровно одну строку и вернул её, `text` содержит исходник, `markdown` — готовую запись, путь начинается с diary/ или notes/. **Always Output Data оставить выключенным**: если строки нет, пустой item не должен попасть в GitHub.

### Изменить Create a diary file и Create a note file

Сохранить существующие owner, repository и credentials. У обоих выставить:

| Поле | Значение |
| --- | --- |
| Resource / Operation | File / Create |
| Binary File | Выключено |
| File Path, Expression | `{{ $json.file_path }}` |
| File Content, Expression | `{{ $json.markdown }}` |
| Commit Message, Expression | `{{ 'Add ' + $json.category + ' entry ' + $json.recording_id }}` |
| Additional Parameters → Branch | main |

Здесь `$json` — непосредственный вход GitHub: строка сохранённого черновика. Такой же формат можно подать при восстановлении без запуска форматировщиков. Старые ссылки на **Edit Fields** удалить из **обоих** GitHub-узлов. Прежнее File Content = `$json.text` тоже заменить: после Data Table это исходник, готовый файл теперь находится в markdown.

Операцию Create сохранить. Путь задаётся выражениями с фиксированными diary/notes, а не моделью; существующий файл автоматически не перезаписывается. См. [GitHub node](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.github/).

## 10. Общий результат и ответ только в Telegram

### Новый No Operation, do nothing → Saved File

Подключить выходы **Create a diary file** и **Create a note file** к одному входу нового **Saved File**. В одном execution выполняется только одна категория. Output должен содержать ответ GitHub: **content.path**, **content.html_url**, **commit.sha**.

### Новый Data Table → Mark Saved

Подключить **Saved File → Mark Saved**. **Row → Update**, таблица telegram_records, All Conditions, Map Each Column Manually, Dry Run → выключено.

| Что настроить | Значение |
| --- | --- |
| Condition | file_path → Equals |
| Value, Expression | `{{ $('Saved File').item.json.content.path }}` |
| status, Fixed | saved |
| file_url, Expression | `{{ $('Saved File').item.json.content.html_url }}` |
| commit_sha, Expression | `{{ $('Saved File').item.json.commit.sha }}` |

Обновлять только эти три столбца. Проверить, что вернулась ровно одна строка, включая source, chat_id, file_path. Статус saved означает, что commit создан и его результат записан в таблицу.

### Новый IF → Telegram Reply Needed

Подключить **Mark Saved → Telegram Reply Needed**. Условия с объединением **AND**:

| Left Value, Expression | Сравнение | Right Value, Fixed |
| --- | --- | --- |
| `{{ $json.source }}` | String → is equal to | telegram |
| `{{ $json.chat_id }}` | String → is not empty | Без правого значения |

True → Confirm; False оставить без подключения. На входе IF находится сохранённая строка, а не ответ GitHub. После загрузки через форму отправки в Telegram не будет.

### Новый Telegram → Confirm

| Поле | Значение |
| --- | --- |
| Credentials | Тот же Telegram-бот |
| Resource / Operation | Message / Send Message |
| Chat ID, Expression | `{{ $('Telegram Reply Needed').item.json.chat_id }}` |
| Text, Expression | `{{ 'Сохранено: ' + $('Telegram Reply Needed').item.json.file_path + '\n' + $('Telegram Reply Needed').item.json.file_url }}` |
| Additional Fields → Parse Mode | HTML |
| Additional Fields → Append n8n Attribution | Выключено |

Выход Confirm оставить свободным. Подтверждение отправляется после commit и Mark Saved. Ошибка отправки не должна приводить к повторной транскрипции или Create.

## 11. Ошибки и восстановление

В каждом узле основного workflow оставить **Settings → On Error → Stop Workflow**. Если узел завершится ошибкой, выполнение остановится, и n8n сможет вызвать служебный обработчик.

### Создать обработчик ошибок

В том же проекте n8n создать отдельный workflow **Notify Workflow Error**:

```text
Error Trigger → Notify Owner
```

1. Добавить узел типа **Error Trigger**, оставить имя **Error Trigger**. Специальных параметров для него не требуется.
2. Добавить узел типа **Telegram**, переименовать в **Notify Owner** и подключить выход Error Trigger к его входу.
3. В Notify Owner выбрать:

| Поле | Значение |
| --- | --- |
| Credential | Тот же Telegram account, что в Telegram Trigger и Confirm |
| Resource | Message |
| Operation | Send Message |
| Chat ID, Fixed | Заменить `TELEGRAM_OWNER_CHAT_ID` на числовой ID личного чата владельца с ботом |
| Text | Expression ниже |
| Additional Fields → Parse Mode | HTML |
| Additional Fields → Append n8n Attribution | Выключено |

В **Text → Expression** вставить:

```javascript
{{ (() => {
    const data = $('Error Trigger').item.json;
    const execution = data.execution ?? {};
    const error = execution.error ?? data.trigger?.error ?? {};
    const text = [
        'Ошибка в n8n: ' + (data.workflow?.name ?? '—'),
        'Узел: ' + (execution.lastNodeExecuted ?? error.node?.name ?? '—'),
        'Причина: ' + (error.message ?? '—'),
        'Execution ID: ' + (execution.id ?? '—'),
        'Ссылка: ' + (execution.url ?? 'недоступна'),
    ].join('\n').slice(0, 3500);

    // Экранируем текст ошибки для Parse Mode = HTML.
    return text
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;');
})() }}
```

Chat ID задан фиксированно: Error Trigger получает сведения об ошибке, а не исходное сообщение Telegram с chat_id. При ошибке триггера поля execution могут отсутствовать — выражение учитывает этот случай.

После настройки **Notify Workflow Error нажать Publish** в правом верхнем углу и подтвердить публикацию, если редактор предложит отдельный диалог. В используемом экземпляре одного сохранения недостаточно: в списке Error Workflow неопубликованный обработчик серый, а предупреждение говорит: «Not published. Can be used for manual testing, but must be published before running in production». Это требование проверено в текущем редакторе n8n. До публикации проверить credentials, фиксированный Chat ID и выражение уведомления.

Примечание о версиях: [документация Error Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.errortrigger/) пока утверждает, что обработчик не нужно публиковать; это расходится с поведением установленного экземпляра. Для этой настройки следовать требованию текущего редактора: **Publish обработчика обязателен**.

### Назначить обработчик основному workflow

1. Открыть основной **Voice Agent Workflow**.
2. Открыть меню **⋯ → Settings** на уровне workflow, рядом с его названием.
3. В **Error workflow** выбрать опубликованный **Notify Workflow Error**. Если список был открыт до публикации, закрыть настройки и открыть их заново; если пункт всё ещё недоступен — обновить страницу и повторно открыть Settings.
4. Сохранить настройки. Проверить, что сохранение ошибочных production executions включено: ссылка и execution ID доступны, когда запуск сохранён.
5. После остальных проверок опубликовать основной workflow.

Теперь ошибка автоматического запуска основного workflow должна вызвать уведомление с именем workflow, упавшим узлом, причиной и ссылкой на execution. Настройка выполняется на уровне всего workflow; соединять каждый его узел линиями с Error Trigger не требуется. См. [Error workflows](https://docs.n8n.io/flow-logic/error-handling/).

Для проверки автоматического вызова обработчика ошибка должна произойти в **автоматическом запуске**, например при получении нового сообщения опубликованным Telegram-workflow. Ошибка после ручного Execute step / Execute workflow обработчик автоматически не запускает. Этот обработчик отправляет уведомление; восстановление записи выполняется отдельно по разделу ниже.

Для Download Voice можно включить Retry On Fail: Max Tries 3, Wait Between Tries 5000 ms. Для платной транскрипции, LLM, GitHub Create и Telegram Send Message в первом варианте оставить автоматические повторы выключенными: при неизвестном результате запроса повтор может вызвать повторную оплату или отправку. Восстанавливать с последнего сохранённого этапа.

Only New Message блокирует любой зарегистрированный Telegram ID, включая received/transcribed/formatted. Для восстановления не удалять строку и не пересылать запись заново.

### Ручной вход в тот же workflow

1. Сделать Unpublish и дождаться окончания executions.
2. При необходимости добавить **Manual Trigger → Read Recovery Row**. Read Recovery Row — Data Table, Row → Get, telegram_records, All Conditions, recording_id → Equals → **Fixed ID нужной записи**, Return All → выключено, Limit → 1.
3. Сначала отдельно выполнить чтение и проверить строку. Его выход подключить **к одному** узлу по таблице ниже и выполнить один ручной запуск.

| status | Продолжить с узла | Результат |
| --- | --- | --- |
| received, только Telegram | Input Type | Снова получить текст либо скачать и транскрибировать voice |
| transcribed | Prepare Recording | Использовать сохранённый text, повторить классификацию и оформление |
| formatted, category = diary | Create a diary file | Использовать сохранённые markdown/file_path, без моделей |
| formatted, category = notes | Create a note file | То же для заметки |
| saved | Telegram Reply Needed | Только подтверждение, если source = telegram |
| ignored | Никуда | Запись не требует восстановления |

У формы до Save Source нет строки таблицы. При повторной загрузке форма выдаёт новый recording_id. Перед повтором проверить, что запись ещё не сохранена. Защита Only New Message действует только в Telegram.

Для formatted **до повторного Create** проверить путь file_path в GitHub/main. После таймаута сначала дождаться исходного запроса:

- файла нет — устранить причину ошибки и выполнить соответствующий Create;
- файл есть и совпадает с markdown — Create не выполнять, вручную записать saved, file_url и commit_sha в строку, затем при необходимости повторить только Telegram Reply Needed → Confirm;
- файл отличается — разобраться с расхождением, не включать автоматическую перезапись.

Если ошибка случилась в Confirm, строка уже saved: повторять только подтверждение. Если платный вызов завершился, но сохранение результата не успело выполниться, повтор этапа может потребовать новой оплаты.

После восстановления отключить ручной вход, снять pin data и вернуть Publish.

## 12. Проверить оба входа перед публикацией

Проверки проводить по одному execution с пустым path_prefix. Они вызывают реальные модели, записывают строки таблицы, создают файлы сразу в diary/ или notes/ в GitHub и отправляют ответы бота.

| Проверка | Ожидаемый результат |
| --- | --- |
| Форма без входа в n8n или без права запуска | Доступ к отправке закрыт, платные узлы не запускаются |
| Файл `.m4a` через форму с правом запуска | binary.audio до транскрипции, source = local-form, файл в diary/ или notes/, строка saved, без ответа в Telegram |
| Telegram: «В заметки: идея для проекта» | Input Type/text → Prepare Recording; транскрипция не запускалась; файл в notes/; один Confirm |
| Telegram: «В дневник: сегодня гуляли с дочкой» | Файл в diary/ |
| Telegram: «Купить батарейки» | Файл в notes/ |
| Голосовое «В заметки: …» | Download Voice даёт data, Check Voice Binary — audio; выполняется существующий Transcribe a recording |
| Голосовое «В дневник: …» | Сохранились tg-ID и chat_id; файл в diary/; один Confirm |
| Голосовое с подписью | Подпись входит в исходный text; пустая транскрипция всё равно вызывает ошибку |
| `/start`, фото, стикер, документ, обычный audio-файл | Show Help; status = ignored; модели/GitHub не запускались |
| Повтор того же Telegram update при Unpublish | Only New Message возвращает 0 items, новых платных вызовов и файлов нет |
| Два разных сообщения подряд | Разные recording_id, текст и метаданные не перепутаны |
| Чужой user ID / другой chat ID | Trigger не передаёт сообщение в обработку |
| Пустой text на входе Prepare Recording | Ошибка до классификации и GitHub |
| Пустой text от форматировщика | Ошибка в Save Diary Draft / Save Notes Draft до GitHub |
| Восстановление formatted для обеих категорий | Создаётся сохранённый markdown без транскрипции и LLM |
| Сбой Confirm после commit | Строка saved, восстановление отправляет только подтверждение |

После проверки соединений убедиться, что прежние прямые пути **Edit Fields → Transcribe a recording**, **Transcribe a recording → Route Transcript**, **Format Diary → Create a diary file**, **Format Notes → Create a note file** заменены указанными цепочками, и обе ссылки GitHub на Edit Fields удалены.

Для запуска:

1. В Prepare Telegram Input проверить `PATH_PREFIX = ''`, в Edit Fields — пустой path_prefix. Пути в GitHub начинаются сразу с diary/ или notes/.
2. Если меняется бот, выбрать credentials во всех Telegram-узлах, обновить BOT_ID и разрешённые user/chat IDs.
3. Удалить pinned data, отключить Recovery-вход, проверить Error workflow и ограничение production concurrency.
4. Выполнить Publish **этого общего workflow**. Отправить новое сообщение и проверить Markdown в директории diary/ или notes/ ветки main, строку saved и подтверждение.
5. Сохранить полный экспорт в `backups/`. В Git отправлять только [очищенные шаблоны](local-docker-and-lightsail-deployment.md#3-подготовить-workflows-к-переносу). Таблицу резервировать отдельно вместе с данными n8n.

Если до исправления префикса уже были сохранены строки с другим file_path, проверить их отдельно: изменение выражения не переносит созданные файлы и не меняет автоматически пути в старых строках. Восстановление formatted использует сохранённый file_path, поэтому перед Create проверить и при необходимости исправить этот путь.
