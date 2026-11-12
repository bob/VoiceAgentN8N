# Роутинг транскрипции через Text Classifier

Продолжение [скачивания и транскрипции](s3-gpt-transcription-nodes.md).

## Текущая схема: два направления

- diary — дневниковые записи.
- notes — все остальные записи, включая записи с неустановленным направлением.

Ранее предложенные отдельные категории upwork и todo пока не используются: их материал идёт в notes.

Одна транскрипция направляется в одну смысловую ветку. Это инструкция; workflow автоматически не изменяется.

Оба направления сохраняют записи в один приватный RECORDS_REPOSITORY, в Git-ветку main: diary — в директорию diary/, notes и Other — в notes/. Подготовка общего репозитория описана в [инструкции diary](diary-github-branch.md#1-подготовить-общий-репозиторий-записей).

## 1. Text Classifier — Route Transcript

После Transcribe Audio добавить Text Classifier. Input Prompt:

```javascript
{{ $json.text }}
```

Проверить фактическую структуру Output узла транскрипции.

Категории:

| Name | Description |
| --- | --- |
| diary | Личный дневник: события своей жизни, чувства, впечатления и размышления. Явное назначение «в дневник» имеет приоритет. При неоднозначном назначении не выбирать diary. |
| notes | Всё, что не предназначено для diary: идеи, информация, рабочие темы, задачи и записи с неустановленным направлением. Направление по умолчанию. Явное назначение «в заметки» имеет приоритет. |

## 2. Модель и Options

К разъёму Model подключить OpenAI Chat Model с OpenAI credentials и совместимой текстовой моделью. gpt-4o-transcribe используется только на этапе аудио.

| Опция | Значение |
| --- | --- |
| Allow Multiple Classes To Be True | Выключено |
| When No Clear Match | Output on Extra, 'Other' Branch |
| Enable Auto-Fixing | Можно оставить выключенным для первого теста |

Не выбирать Discard Item. Auto-Fixing исправляет формат ответа дополнительным обращением к модели, а не правильность категории.

При изменении System Prompt Template сохранять стандартные инструкции формата и placeholder {categories}. Учитывать явное назначение пользователя; неопределённое назначение трактовать как notes.

## 3. Подключить выходы

| Выход классификатора | Обработчик | Директория в RECORDS_REPOSITORY |
| --- | --- | --- |
| diary | [Format Diary → GitHub](diary-github-branch.md) | diary/ |
| notes | [Format Notes → GitHub](notes-github-branch.md) | notes/ |
| Other | Тот же Format Notes → GitHub | notes/ |

Технический выход Other не является третьим направлением: это вход в notes. Подключить notes и Other напрямую к одному Format Notes; Merge с ожиданием обеих веток не нужен.

Text Classifier классифицирует весь входной item и не создаёт заметку самостоятельно. Ошибки вызова модели обрабатывать отдельно, не отбрасывая транскрипцию.

## 4. Посмотреть результат

Вручную: выполнить Route Transcript → Output → выбрать выход категории и проверить item. В остальных выходах для этой записи items отсутствуют.

Автоматически: Executions → нужный запуск → Route Transcript → Output. Включить сохранение executions для отладки с учётом pruning.

Категория определяется выбранным выходом; отдельного поля category в JSON может не быть.

## 5. Проверки

| Пример | Маршрут |
| --- | --- |
| «В дневник: сегодня гуляли с дочкой» | diary |
| «В заметки: сегодня гуляли с дочкой» | notes |
| «Идея для портфолио Upwork» | notes |
| «Купить батарейки» | notes |
| Неустановленное направление | notes либо Other → notes |

Fallback не гарантирует правильность классификации: модель может ошибочно выбрать diary. Проверить на личных примерах.

## 6. Ограничение и альтернатива

Text Classifier не разделяет длинную диктовку на темы. Allow Multiple Classes To Be True направляет полный item в несколько веток, а не выделяет фрагменты. Сейчас опция выключена.

Если понадобится разделение:

1. Basic LLM Chain с текстовой моделью и Structured Output Parser либо узел модели со structured output возвращает массив entries.
2. Split Out превращает entries в отдельные items.
3. Switch маршрутизирует category: diary либо notes.
4. Fallback Switch также направляется в notes.
5. Обработчики получают только свой фрагмент; оригинальная транскрипция сохраняется отдельно.

Пример ответа модели:

```json
{
  "entries": [
    {"category": "diary", "text": "Сегодня гуляли с дочкой."},
    {"category": "notes", "text": "Идея для портфолио."}
  ]
}
```

Это будущая альтернатива. Первый вариант остаётся Text Classifier с двумя направлениями.

## Документация

- [Text Classifier](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.text-classifier/)
- [Split Out](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.splitout/)
- [Switch](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.switch/)
