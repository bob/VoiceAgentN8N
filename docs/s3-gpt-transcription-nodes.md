# Скачивание аудио из S3 и транскрипция GPT в n8n

Продолжение [настройки SNS Trigger](s3-sns-n8n-setup.md).

## Схема

После извлечения bucket/key и проверки повторов: AWS S3 (Download) → OpenAI (Transcribe a Recording, gpt-4o-transcribe).

Если нужную модель нельзя выбрать в OpenAI node, заменить только узел транскрипции на HTTP Request по запасной инструкции ниже.

Используем модель gpt-4o-transcribe. Название «gpt-transcribe» здесь означает именно этот API model ID. Не использовать whisper-1 по умолчанию.

Сначала использовать встроенный OpenAI node. Если нужной модели нет в списке и её нельзя указать вручную, использовать HTTP Request. Не оставлять whisper-1 вместо требуемой модели.

Документ описывает настройку; узлы в работающий workflow автоматически не добавлены.

## 1. AWS S3 — Download Audio

Добавить встроенный узел AWS S3, назвать Download Audio.

| Поле | Значение |
| --- | --- |
| Credentials | AWS credentials с s3:GetObject для incoming/* |
| Resource | File |
| Operation | Download |
| Bucket Name | Имя бакета из подготовленного события |
| File Key | Декодированный ключ объекта |
| Put Output File in Field / Binary Property | data |

Названия полей могут немного отличаться между версиями. Значение data — имя бинарного поля, не текст файла и не ссылка.

Если предыдущий узел уже подготовил поля bucket и key, использовать:

- Bucket Name: {{ $json.bucket }}
- File Key: {{ $json.key }}

Если key берётся непосредственно из S3 event, URL-декодировать его один раз, предварительно заменив "+" на пробел. Не декодировать повторно уже подготовленное поле.

### Проверить скачивание

1. Выполнить узел через Execute step.
2. Справа открыть Output → Binary.
3. Должно присутствовать поле data с именем файла, MIME type и размером.
4. При необходимости воспользоваться Download, чтобы проверить файл.

Сохранить корректное имя с расширением, например recording.m4a. При отсутствии имени или расширения проверить метаданные скачанного binary до передачи OpenAI.

## 2. OpenAI — Transcribe Audio (основной вариант)

Добавить обычный встроенный узел OpenAI и назвать Transcribe Audio.

| Поле | Значение |
| --- | --- |
| Credentials | Твои OpenAI credentials |
| Resource | Audio |
| Operation | Transcribe a Recording |
| Model | gpt-4o-transcribe |
| Input Data Field Name | data |
| Language | ru при необходимости; иначе автоопределение |

1. Подключить Download Audio к этому узлу.
2. Проверить выбор модели. Если интерфейс позволяет собственный model ID, указать gpt-4o-transcribe.
3. Выполнить узел на короткой записи.
4. Открыть Output → JSON и проверить поле text.

Если модель недоступна для выбора или ввода в установленной версии узла, перейти к разделу 3. Не подключать OpenAI Chat Model: это другой тип узла. Ошибку доступа API-аккаунта к модели нельзя исправить заменой узла на HTTP Request.

## 3. HTTP Request — Transcribe Audio (запасной вариант)

Использовать только если OpenAI node не позволяет задать gpt-4o-transcribe. Этот узел заменяет OpenAI, а не запускается дополнительно после него.

Добавить HTTP Request и назвать Transcribe Audio.

### Основные параметры

| Поле | Значение |
| --- | --- |
| Method | POST |
| URL | https://api.openai.com/v1/audio/transcriptions |
| Authentication | Predefined Credential Type |
| Credential Type | OpenAI API |
| Credential | Твои OpenAI credentials |
| Send Body | Включено |
| Body Content Type | Form-Data |

Если OpenAI API credential отсутствует в списке установленной версии, использовать Generic Credential Type → Header Auth с заголовком Authorization: Bearer <API_KEY>. Ключ хранить только в credentials.

Не задавать Content-Type: application/json или multipart/form-data вручную: n8n должен сам сформировать multipart boundary.

### Body Parameters

| Parameter Type | Name | Value / Input Data Field Name |
| --- | --- | --- |
| n8n Binary File | file | data |
| Form Data | model | gpt-4o-transcribe |
| Form Data | response_format | json |
| Form Data | language | ru — только если язык заранее известен |

Для смешанной речи или автоопределения строку language удалить. При необходимости добавить Form Data → prompt с терминами/именами для распознавания, а не инструкциями по обработке заметок.

Не использовать JSON-body и не передавать S3 URL вместо binary file.

### Options

- Response → Response Format: JSON.
- Include Response Headers and Status: выключено, чтобы получить text прямо в корне ответа.
- Timeout: например 300000 мс для первоначального теста; согласовать с общим timeout workflow.
- Автоматические повторы платного запроса сначала оставить выключенными: при сетевом таймауте исход вызова может быть неизвестен.

### Ожидаемый результат

Пример, дополнительные поля возможны:

```json
{
  "text": "Сегодня я хочу записать идею для нового проекта."
}
```

## 4. Как посмотреть полученный текст

### После ручного запуска

1. Выполнить Download Audio.
2. Открыть Transcribe Audio.
3. Нажать Execute step и дождаться завершения.
4. Справа в Output выбрать JSON.
5. Найти поле text — это транскрипция.
6. Для удобного просмотра можно переключить Output в Table и раскрыть длинное значение text.

Исходное аудио смотреть в Binary узла Download Audio; распознанный текст — в JSON узла Transcribe Audio.

Для HTTP Request: если включено Include Response Headers and Status, текст окажется внутри body.text. Эту опцию оставить выключенной. Для OpenAI node проверить фактическую структуру Output; если версия возвращает другую вложенность, выбрать поле с транскрипцией и скорректировать выражение.

### После автоматического запуска от SNS

1. Открыть workflow → Executions.
2. Выбрать нужный запуск по времени.
3. Нажать узел Transcribe Audio на схеме.
4. В Output → JSON открыть text.

Чтобы результат был доступен позже, включить сохранение успешных production executions в настройках workflow. История может очищаться согласно политике pruning и не заменяет постоянное хранение транскрипта.

### Использовать текст дальше

В следующем узле:

```javascript
{{ $json.text }}
```

Для явной ссылки на конкретный узел в корректно связанном item:

```javascript
{{ $('Transcribe Audio').item.json.text }}
```

При обработке нескольких файлов сохранять соответствие item → исходный bucket/key; не использовать first() для всех записей.

## 5. Размер и длинные записи

Для стандартной загрузки в transcription API учитывать лимит 25 МБ на файл. Начать с короткого m4a. Часовая запись может требовать сжатия/разбиения до вызова.

AWS S3 Download, OpenAI и HTTP Request не нарезают аудио автоматически. Split Out делит JSON-массивы, а не аудиофайл. Разбиение требует отдельного media processing шага; затем транскрибировать части по порядку и объединять текст.

## 6. Проверка и ошибки

| Ситуация | Проверка |
| --- | --- |
| Нет binary data | Output → Binary у Download Audio; имя поля должно быть data |
| OpenAI не видит файл | OpenAI: Input Data Field Name = data; HTTP Request: file имеет тип n8n Binary File |
| 401 | OpenAI credentials, API key |
| 403 / model access error | Доступ API-проекта к gpt-4o-transcribe |
| Неверный формат | Имя/расширение файла, реальные аудиоданные |
| Файл слишком большой | Сжатие или разбиение до запроса |
| Пустой Output | Проверить завершённость execution и ошибку узла |
| Нет прошлых результатов | Сохранение executions и pruning |
| Вызов повторился | Защита от дублей SNS до платного запроса |

Критерий первого теста: короткое аудио скачивается в binary.data, запрос явно использует gpt-4o-transcribe, а Output содержит непустой text.

## Источники

- [n8n AWS S3](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.awss3/)
- [n8n HTTP Request](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/)
- [n8n OpenAI Audio operations](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-langchain.openai/audio-operations/)
- [OpenAI Speech to text](https://developers.openai.com/api/docs/guides/speech-to-text)
