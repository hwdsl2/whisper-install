[English](../README.md) | [简体中文](README-zh.md) | [繁體中文](README-zh-Hant.md) | [Русский](README-ru.md)

# Установщик API транскрипции Whisper

[![Build Status](https://github.com/hwdsl2/whisper-install/actions/workflows/main.yml/badge.svg)](https://github.com/hwdsl2/whisper-install/actions/workflows/main.yml) &nbsp;[![License: MIT](images/license.svg)](https://opensource.org/licenses/MIT)

Установщик сервера Whisper speech-to-text для Ubuntu, Debian, AlmaLinux, Rocky Linux, CentOS, RHEL и Fedora.

Этот скрипт устанавливает и настраивает самостоятельно размещаемый сервер [Whisper](https://github.com/openai/whisper) speech-to-text API на базе [faster-whisper](https://github.com/SYSTRAN/faster-whisper), предоставляя совместимые с OpenAI конечные точки `/v1/audio/transcriptions` и `/v1/audio/translations`. Транскрибируйте и переводите аудиофайлы с помощью любого приложения, поддерживающего OpenAI audio API.

**Возможности:**

- **Автоматическая установка:** Полностью автоматическая установка сервера Whisper без участия пользователя
- **Интерактивная установка:** Поддержка интерактивной установки с пользовательскими параметрами
- **Совместимый с OpenAI API:** `POST /v1/audio/transcriptions` и `POST /v1/audio/translations` для совместимых OpenAI SDK и приложений.
- **Конфиденциальная локальная обработка:** Аудио остаётся на вашем сервере — данные не передаются третьим сторонам
- **Потоковые результаты:** получайте сегменты через SSE по мере декодирования, не дожидаясь полного файла
- **Временны́е метки слов:** время начала/конца и оценки уверенности для каждого слова в выводе `verbose_json`
- **Гибкие форматы вывода:** `json`, `text`, `verbose_json`, `srt`, `vtt`
- **Работа без интернета:** работа без доступа к интернету с предварительно загруженными моделями (`WHISPER_LOCAL_ONLY`)
- **Служба systemd:** Установка Whisper как службы systemd с выделенным системным пользователем

Для полного развёртывания с Docker см. [Self-Hosted AI Stack](https://github.com/hwdsl2/self-hosted-ai-stack/blob/main/docs/README-ru.md), который включает ScribeCrate и другие AI-сервисы.

> 📘 **The Self-Hosted AI Builder’s Guide** описывает, как использовать Whisper для распознавания речи в собственном стеке ИИ. **Электронная книга сейчас за $0.99** ([Kindle](https://books2read.com/aiguide?store=amazon) и [Google Play](https://books2read.com/aiguide?store=google)) · [Книга в мягкой обложке](https://books2read.com/aiguide?store=amazon-paperback&format=PAPERBACK)

## Требования

- Linux-сервер (облачный сервер, VPS, выделенный сервер или домашний сервер)
- Python 3.9 или выше (скрипт устанавливает его автоматически на поддерживаемых дистрибутивах)
- Не менее **700 МБ RAM** для модели `base` по умолчанию (см. [таблицу моделей](#доступные-модели))
- Доступ к интернету для первоначальной загрузки модели (после загрузки модель кэшируется локально). Не требуется при использовании `WHISPER_LOCAL_ONLY` с предварительно загруженными моделями.

> [!NOTE]
> Для развёртываний с доступом из интернета используйте [обратный прокси](#использование-обратного-прокси) для добавления HTTPS. При использовании обратного прокси задайте `WHISPER_LISTEN_ADDR=127.0.0.1` в `/etc/whisper/whisper.conf`, чтобы незашифрованный порт не был доступен напрямую.

## Установка

Загрузите скрипт на ваш Linux-сервер:

```bash
wget -O whisper.sh https://github.com/hwdsl2/whisper-install/raw/main/whisper-install.sh
```

**Вариант 1:** Автоматическая установка с параметрами по умолчанию.

```bash
sudo bash whisper.sh --auto
```

Устанавливает модель `base` (~145 МБ) на порту `9000`. Модель загружается с HuggingFace при первом запуске.

**Вариант 2:** Автоматическая установка с пользовательскими параметрами.

```bash
sudo bash whisper.sh --auto --model small --port 9000
```

**Вариант 3:** Интерактивная установка с пользовательскими параметрами.

```bash
sudo bash whisper.sh
```

<details>
<summary>
Нажмите здесь, если не удаётся загрузить.
</summary>

Также можно использовать `curl` для загрузки:

```bash
curl -fL -o whisper.sh https://github.com/hwdsl2/whisper-install/raw/main/whisper-install.sh
```

Если загрузить не удаётся, откройте [whisper-install.sh](../whisper-install.sh), затем нажмите кнопку `Raw` справа. Нажмите `Ctrl/Cmd+A` для выделения всего, `Ctrl/Cmd+C` для копирования, затем вставьте в любой текстовый редактор.
</details>

<details>
<summary>
Просмотреть справку по использованию скрипта.
</summary>

```
Использование: bash whisper.sh [параметры]

Параметры:

  --showinfo                           показать информацию о сервере (модель, endpoint, API docs)
  --showkey                            показать API-ключ, если он настроен
  --getkey                             вывести API-ключ (машиночитаемо, без лишнего текста)
  --listmodels                         список доступных моделей Whisper с размерами
  --downloadmodel <модель>             предварительно загрузить модель в каталог кэша
  --uninstall                          удалить Whisper и всю конфигурацию
  -y, --yes                            отвечать «да» на все запросы
  -h, --help                           показать это сообщение и выйти

Параметры установки (необязательные):

  --auto                               автоматически установить с параметрами по умолчанию или пользовательскими
  --model      <название>              модель Whisper для использования (по умолчанию: base)
  --port       <число>                 TCP-порт для API-сервера (по умолчанию: 9000)
  --listenaddr [адрес]                 адрес прослушивания (по умолчанию: 0.0.0.0, используйте 127.0.0.1 только для локального доступа)

Доступные модели: tiny, tiny.en, base, base.en, small, small.en,
                  medium, medium.en, large-v1, large-v2, large-v3,
                  large-v3-turbo (или: turbo)
```
</details>

## После установки

При первом запуске скрипт:
1. Устанавливает системные пакеты: `python3`, `python3-venv`, `curl`
2. Создаёт системного пользователя и группу `whisper`
3. Создаёт виртуальное окружение Python в `/opt/whisper/venv`
4. Устанавливает `faster-whisper`, `fastapi`, `uvicorn` и `python-multipart`
5. Генерирует API-ключ для новых установок
6. Записывает конфигурацию в `/etc/whisper/whisper.conf`
7. Устанавливает и запускает службу systemd `whisper`

При первом запуске выбранная модель загружается с HuggingFace. В зависимости от размера модели и скорости сети это может занять несколько минут. Модель кэшируется в `/var/lib/whisper` и повторно используется при последующих запусках.

Проверка статуса службы и просмотр логов:

```bash
sudo systemctl status whisper
sudo journalctl -u whisper -n 50
```

После появления сообщения «Whisper speech-to-text server is ready» транскрибируйте первый аудиофайл:

```bash
whisper_api_key="$(sudo bash whisper.sh --getkey)"

curl http://<ip-сервера>:9000/v1/audio/transcriptions \
  -H "Authorization: Bearer $whisper_api_key" \
  -F file=@audio.mp3 -F model=whisper-1
```

**Ответ:**
```json
{"text": "Здесь появится транскрибированный текст."}
```

**Совет:** Нужен образец аудиофайла для тестирования? Можно использовать этот образец английской речи (WAV, лицензия MIT) из репозитория [Azure Samples](https://github.com/Azure-Samples/cognitive-services-speech-sdk):

```bash
curl -L -o sample_speech.wav \
    "https://github.com/Azure-Samples/cognitive-services-speech-sdk/raw/master/sampledata/audiofiles/katiesteve.wav"

curl http://<ip-сервера>:9000/v1/audio/transcriptions \
  -H "Authorization: Bearer $whisper_api_key" \
  -F file=@sample_speech.wav \
  -F model=whisper-1
```

## Сообщество

- 📬 [Получайте новости проектов и бесплатные руководства по развёртыванию](https://selfhostedstack.beehiiv.com/subscribe?utm_campaign=ai-ru) (1–2 письма в месяц; руководства в формате PDF на английском языке)
- 💬 Присоединяйтесь к сообществу [r/selfhostedstack](https://www.reddit.com/r/selfhostedstack/) для обсуждений и демонстрации проектов
- ⭐ Поставьте звезду репозиторию, если он оказался вам полезен — это поможет другим пользователям его найти.

<details>
<summary>Самостоятельно размещаемые VPN и сетевые проекты</summary>

- [Setup IPsec VPN](https://github.com/hwdsl2/setup-ipsec-vpn/blob/master/README-ru.md)
- [IPsec VPN на Docker](https://github.com/hwdsl2/docker-ipsec-vpn-server/blob/master/README-ru.md)
- [WireGuard](https://github.com/hwdsl2/docker-wireguard/blob/main/docs/README-ru.md)
- [OpenVPN](https://github.com/hwdsl2/docker-openvpn/blob/main/docs/README-ru.md)
- [Headscale](https://github.com/hwdsl2/docker-headscale/blob/main/docs/README-ru.md)

</details>

## Справочник API

API совместим с конечными точками OpenAI для [транскрипции аудио](https://developers.openai.com/api/reference/resources/audio/subresources/transcriptions/methods/create) и [перевода аудио](https://developers.openai.com/api/reference/resources/audio/subresources/translations/methods/create). Для клиентов, использующих OpenAI SDK, задайте базовый URL API и API-ключ вашего сервера:

Параметры транскрибирования, специфичные для OpenAI, такие как `gpt-4o-transcribe-diarize`, `response_format=diarized_json`, `include=logprobs`, `chunking_strategy`, `known_speaker_names` и `known_speaker_references`, не поддерживаются и возвращают `400`.

Установщик по умолчанию включает аутентификацию по API-ключу. Получите ключ для следующих примеров:

```bash
whisper_api_key="$(sudo bash whisper.sh --getkey)"

export OPENAI_BASE_URL="http://<ip-сервера>:9000/v1"
export OPENAI_API_KEY="$whisper_api_key"
```

Если аутентификация по API-ключу отключена, опустите заголовок `Authorization` в примерах curl. Клиентам OpenAI SDK по-прежнему нужен непустой ключ; в этом случае задайте `OPENAI_API_KEY=unused`.

### Транскрипция аудио

```
POST /v1/audio/transcriptions
Content-Type: multipart/form-data
```

**Параметры:**

| Параметр | Тип | Обязательный | Описание |
|---|---|---|---|
| `file` | файл | ✅ | Аудиофайл. Поддерживаемые форматы: `mp3`, `mp4`, `m4a`, `wav`, `webm`, `ogg`, `flac` и все другие форматы, поддерживаемые ffmpeg. |
| `model` | строка | ✅ | Передайте `whisper-1` (значение принимается, но всегда используется активная модель). |
| `language` | строка | — | BCP-47 код языка (например, `en`, `fr`, `ru`). Переопределяет `WHISPER_LANGUAGE` для этого запроса. |
| `prompt` | строка | — | Необязательный текст для управления стилем модели или продолжения предыдущего сегмента. |
| `response_format` | строка | — | Формат вывода. По умолчанию: `json`. См. [форматы ответа](#форматы-ответа). Игнорируется при `stream=true`. Специфичный для OpenAI `diarized_json` не поддерживается. |
| `temperature` | число с плавающей точкой | — | Температура выборки (0–1). По умолчанию: `0`. |
| `stream` | булево значение | — | Включить SSE-стриминг. При значении `true` сегменты возвращаются как события `text/event-stream` по мере декодирования. По умолчанию: `false`. |
| `timestamp_granularities[]` | массив | — | Гранулярность временны́х меток. Значения: `word`, `segment`. При включении `word` вывод `verbose_json` содержит массив `words` верхнего уровня с временны́ми метками и оценками уверенности для каждого слова. По умолчанию: `["segment"]`. |

**Локальное расширение faster-whisper:** можно задать `beam`, чтобы переопределить `WHISPER_BEAM` для отдельного запроса транскрибирования или перевода. Это не часть схемы OpenAI API, поэтому не отправляйте этот параметр в размещённый OpenAI API или строгие OpenAI-совместимые шлюзы. Лимит по умолчанию для одного запроса — `10` (`WHISPER_MAX_REQUEST_BEAM`); установите эту переменную в `0`, чтобы отключить лимит. Beam search в основном влияет на детерминированное декодирование при `temperature=0`.

**Пример:**

```bash
whisper_api_key="$(sudo bash whisper.sh --getkey)"

curl http://<ip-сервера>:9000/v1/audio/transcriptions \
  -H "Authorization: Bearer $whisper_api_key" \
  -F file=@meeting.m4a \
  -F model=whisper-1 \
  -F language=ru
```

Если аутентификация по API-ключу отключена, не указывайте заголовок `Authorization`.

### Форматы ответа

| `response_format` | Описание |
|---|---|
| `json` | `{"text": "..."}` — по умолчанию, соответствует базовому ответу OpenAI |
| `text` | Простой текст без JSON-обёртки |
| `verbose_json` | Полный JSON с языком, длительностью, временными метками по сегментам и логарифмическими вероятностями |
| `srt` | Формат субтитров SubRip (`.srt`) |
| `vtt` | Формат субтитров WebVTT (`.vtt`) |

**Пример — потоковая передача сегментов по мере декодирования:**

```bash
curl http://<ip-сервера>:9000/v1/audio/transcriptions \
  -H "Authorization: Bearer $whisper_api_key" \
  -F file=@long-audio.mp3 \
  -F model=whisper-1 \
  -F stream=true
```

**SSE-ответ** (используется [протокол потоковой транскрипции OpenAI](https://developers.openai.com/api/docs/guides/speech-to-text#streaming)):

```
data: {"type":"transcript.text.delta","delta":"Hello, how are you?"}

data: {"type":"transcript.text.delta","delta":" I'm doing well, thank you."}

data: {"type":"transcript.text.done","text":"Hello, how are you? I'm doing well, thank you."}

data: [DONE]
```

Первый инкрементальный текст обычно приходит через 1–3 секунды после загрузки. Каждое событие `transcript.text.delta` содержит инкрементальный текст только что декодированного сегмента. Финальное событие `transcript.text.done` содержит полный собранный текст транскрипции — аналог стандартного ответа `json`.

<details>
<summary><strong>Пример — потоковая передача из браузера с помощью <code>fetch</code></strong></summary>

```javascript
const form = new FormData();
form.append("file", audioBlob, "audio.webm");
form.append("model", "whisper-1");
form.append("stream", "true");

const res = await fetch("http://<ip-сервера>:9000/v1/audio/transcriptions", {
  method: "POST",
  headers: { Authorization: `Bearer ${apiKey}` },
  body: form,
});

const reader = res.body.getReader();
const decoder = new TextDecoder();
let buffer = "";

while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  buffer += decoder.decode(value, { stream: true });
  // SSE-кадры разделяются "\n\n"; разбиваем и обрабатываем полные кадры
  const frames = buffer.split("\n\n");
  buffer = frames.pop(); // сохраняем незавершённый хвостовой кадр
  for (const frame of frames) {
    if (!frame.startsWith("data: ")) continue;
    const payload = frame.slice(6);
    if (payload.startsWith("[DONE]")) break;
    const event = JSON.parse(payload);
    if (event.type === "transcript.text.delta") console.log(event.delta);
    if (event.type === "transcript.text.done") console.log("Полный текст:", event.text);
  }
}
```

</details>

**Пример — получение субтитров SRT:**

```bash
curl http://<ip-сервера>:9000/v1/audio/transcriptions \
  -H "Authorization: Bearer $whisper_api_key" \
  -F file=@video.mp4 \
  -F model=whisper-1 \
  -F response_format=srt
```

**Пример — подробный JSON с временными метками:**

```bash
curl http://<ip-сервера>:9000/v1/audio/transcriptions \
  -H "Authorization: Bearer $whisper_api_key" \
  -F file=@audio.mp3 \
  -F model=whisper-1 \
  -F response_format=verbose_json
```

**Пример — временны́е метки на уровне слов:**

```bash
curl http://<ip-сервера>:9000/v1/audio/transcriptions \
  -H "Authorization: Bearer $whisper_api_key" \
  -F file=@audio.mp3 \
  -F model=whisper-1 \
  -F response_format=verbose_json \
  -F "timestamp_granularities[]=word"
```

При включении `word` в `timestamp_granularities[]` ответ `verbose_json` содержит массив `words` верхнего уровня:

```json
{
  "text": "Hello world.",
  "words": [
    {"word": "Hello", "start": 0.0, "end": 0.42, "probability": 0.98},
    {"word": "world.", "start": 0.42, "end": 0.88, "probability": 0.97}
  ],
  "segments": [...]
}
```

### Перевод аудио

```
POST /v1/audio/translations
Content-Type: multipart/form-data
```

Переводит аудио на любом языке в английский текст. Совместим с [конечной точкой перевода аудио OpenAI](https://developers.openai.com/api/reference/resources/audio/subresources/translations/methods/create). Принимает обычные параметры перевода. Вывод всегда на английском языке.

> **Примечание:** Для перевода речи на английский используйте многоязычную модель без turbo, например `base`, `small`, `medium` или `large-v3`. Англоязычные модели (`.en`) не поддерживают эту задачу, а `large-v3-turbo` / `turbo` не обучены для перевода. Если на сервере загружена такая неподдерживаемая для перевода модель, обычные и потоковые запросы перевода возвращают HTTP 400. Поле `model` запроса не переопределяет серверную настройку `WHISPER_MODEL`.

**Пример:**

```bash
curl http://<ip-сервера>:9000/v1/audio/translations \
  -H "Authorization: Bearer $whisper_api_key" \
  -F file=@french-audio.mp3 \
  -F model=whisper-1
```

### Список моделей

```
GET /v1/models
```

Возвращает активную модель в формате, совместимом с OpenAI.

```bash
curl http://<ip-сервера>:9000/v1/models \
  -H "Authorization: Bearer $whisper_api_key"
```

### Интерактивная документация API

Интерактивный Swagger UI доступен по адресу:

```
http://<ip-сервера>:9000/docs
```

## Доступные модели

| Название | Диск | RAM (прибл.) | Примечания |
|---|---|---|---|
| `tiny` | ~75 МБ | ~250 МБ | Самая быстрая; низкая точность |
| `tiny.en` | ~75 МБ | ~250 МБ | Только английский |
| `base` | ~145 МБ | ~700 МБ | Хороший баланс — **по умолчанию** |
| `base.en` | ~145 МБ | ~700 МБ | Только английский |
| `small` | ~465 МБ | ~1.5 ГБ | Более высокая точность |
| `small.en` | ~465 МБ | ~1.5 ГБ | Только английский |
| `medium` | ~1.5 ГБ | ~5 ГБ | Высокая точность |
| `medium.en` | ~1.5 ГБ | ~5 ГБ | Только английский |
| `large-v1` | ~3 ГБ | ~10 ГБ | Старая большая модель |
| `large-v2` | ~3 ГБ | ~10 ГБ | Очень высокая точность |
| `large-v3` | ~3 ГБ | ~10 ГБ | Наилучшая точность |
| `large-v3-turbo` | ~1.6 ГБ | ~6 ГБ | Быстрая + высокая точность ⭐; только транскрипция |
| `turbo` | ~1.6 ГБ | ~6 ГБ | Псевдоним для `large-v3-turbo`; только транскрипция |

> **Совет:** Для транскрипции `large-v3-turbo` служит более быстрой альтернативой `large-v3` при достаточных ресурсах оборудования. Для перевода речи на английский выберите многоязычную модель без turbo, например `base`, `small`, `medium` или `large-v3`.

**Примечания:**
- Варианты только для английского (`.en`) немного быстрее для английской речи.
- Квантизация INT8 (по умолчанию) снижает использование RAM примерно на 50%.

## Управление Whisper

После установки запустите скрипт снова для управления сервером.

**Показать информацию о сервере:**

```bash
sudo bash whisper.sh --showinfo
```

**Показать API-ключ:**

```bash
sudo bash whisper.sh --showkey
```

Для скриптов выведите только исходный ключ:

```bash
sudo bash whisper.sh --getkey
```

**Список доступных моделей:**

```bash
sudo bash whisper.sh --listmodels
```

**Предварительная загрузка модели:**

```bash
sudo bash whisper.sh --downloadmodel large-v3-turbo
```

Предварительная загрузка модели позволяет избежать задержки при смене моделей. После загрузки обновите `WHISPER_MODEL` в файле конфигурации и перезапустите службу.

**Удалить Whisper:**

```bash
sudo bash whisper.sh --uninstall
```

Файлы моделей в `/var/lib/whisper` сохраняются. Для их удаления выполните:

```bash
sudo rm -rf /var/lib/whisper
```

**Показать справку:**

```bash
sudo bash whisper.sh --help
```

Также можно запустить скрипт без аргументов для интерактивного меню управления.

## Конфигурация

Файл конфигурации находится по адресу `/etc/whisper/whisper.conf`. Отредактируйте его для изменения настроек, затем перезапустите службу:

```bash
sudo systemctl restart whisper
```

Все переменные необязательны. Если не заданы, значения по умолчанию используются автоматически.

| Переменная | Описание | По умолчанию |
|---|---|---|
| `WHISPER_MODEL` | Модель Whisper для использования. Варианты см. в [таблице моделей](#доступные-модели). | `base` |
| `WHISPER_PORT` | TCP-порт для API-сервера (1–65535). | `9000` |
| `WHISPER_LISTEN_ADDR` | Адрес прослушивания API-сервера. Используйте `0.0.0.0` для всех интерфейсов или `127.0.0.1` только для локального доступа. | `0.0.0.0` |
| `WHISPER_LANGUAGE` | Язык транскрипции по умолчанию. BCP-47 код (например, `en`, `fr`, `ru`) или `auto` для автоопределения. | `auto` |
| `WHISPER_DEVICE` | Вычислительное устройство. | `cpu` |
| `WHISPER_COMPUTE_TYPE` | Тип квантизации. Для CPU рекомендуется `int8`. | `int8` |
| `WHISPER_THREADS` | Потоки CPU для инференса. Установите равным числу физических ядер для минимальной задержки. | `2` |
| `WHISPER_BEAM` | Размер луча для декодирования при транскрибировании и переводе. Большие значения могут повысить точность за счёт скорости. Используйте `1` для наиболее быстрого (жадного) декодирования. | `5` |
| `WHISPER_MAX_REQUEST_BEAM` | Максимальная ширина луча, разрешённая для переопределения `beam` в отдельном запросе. Установите `0`, чтобы отключить этот лимит. | `10` |
| `WHISPER_CONDITION_ON_PREVIOUS_TEXT` | Использовать предыдущий текст как контекст окна декодирования. `false` может уменьшить циклические повторы, но снизить согласованность между окнами. | `true` |
| `WHISPER_NO_REPEAT_NGRAM_SIZE` | Ограничить повторяющиеся токеновые n-граммы при декодировании. `0` отключает ограничение; целое десятичное число от `0` до `2147483647` без знака и ведущих нулей. N-граммы состоят из токенов, не обязательно слов. | `0` |
| `WHISPER_MAX_UPLOAD_MB` | Максимальный размер загружаемого аудиофайла в МБ. Запросы сверх этого лимита возвращают HTTP 413. Установите `0`, чтобы отключить лимит. | `1024` |
| `WHISPER_API_KEY` | Необязательный Bearer-токен. Для новых установок генерируется автоматически. Если задан, все API-запросы должны содержать `Authorization: Bearer <key>`. Явно задайте пустое значение, чтобы отключить аутентификацию. | Генерируется автоматически для новых установок |
| `WHISPER_LOG_LEVEL` | Уровень логирования: `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`. | `INFO` |
| `WHISPER_LOCAL_ONLY` | При установке любого непустого значения отключает все загрузки моделей с HuggingFace. Для офлайн или изолированных развёртываний с предварительно загруженными моделями. | *(не задано)* |
| `WHISPER_WORD_TIMESTAMPS` | При значении `true` глобально включает временны́е метки на уровне слов для всех запросов. Вывод `verbose_json` будет содержать массив `words` верхнего уровня с временны́ми метками и оценками уверенности для каждого слова. Также можно включить для отдельного запроса через `timestamp_granularities[]=word`. | *(не задано)* |

Оба параметра применяются к транскрипции и переводу как в пакетном режиме, так и в режиме SSE. Для записей с повторами можно попробовать `WHISPER_CONDITION_ON_PREVIOUS_TEXT=false` и `WHISPER_NO_REPEAT_NGRAM_SIZE=3`. Это может подавить реальные повторы речи или снизить согласованность текста между окнами и не устраняет все галлюцинации.

Значения этих параметров могут содержать пробельные символы ASCII по краям и не более одной пары совпадающих внешних кавычек. Пустые значения используют настройки по умолчанию. Для булевых значений допустимы `true`/`false` без учёта регистра букв ASCII; целые числа должны содержать только цифры ASCII, без знака и ведущих нулей. Некорректные непустые значения останавливают запуск до загрузки модели.

В `/etc/whisper/whisper.conf` используйте присваивания в формате `NAME=value`; значения можно заключать в кавычки. Не используйте `export` или выражения командной оболочки.

Удаление этих параметров возвращает настройки декодирования по умолчанию.

## Смена модели

1. Предварительно загрузите новую модель (необязательно, но рекомендуется):
   ```bash
   sudo bash whisper.sh --downloadmodel small
   ```
2. Отредактируйте файл конфигурации:
   ```bash
   sudo nano /etc/whisper/whisper.conf
   # Задайте: WHISPER_MODEL=small
   ```
3. Перезапустите службу:
   ```bash
   sudo systemctl restart whisper
   ```

## Защита сервера

Если ваш сервер Whisper доступен из публичной сети — даже кратковременно — примените как минимум следующие меры защиты. Whisper требует значительных ресурсов CPU/GPU, поэтому неаутентифицированная конечная точка может быть использована для расходования ваших вычислительных ресурсов.

**1. Используйте API-ключ.** Для новых установок API-ключ генерируется автоматически. Покажите его командой `sudo bash whisper.sh --showkey` или используйте `sudo bash whisper.sh --getkey` в скриптах. Существующие файлы конфигурации не изменяются автоматически; если в существующей установке нет ключа, задайте `WHISPER_API_KEY` в `/etc/whisper/whisper.conf`, чтобы включить аутентификацию вручную. Все аутентифицированные запросы должны содержать `Authorization: Bearer <key>`.

```bash
# Сгенерировать 32-байтовый случайный ключ
openssl rand -hex 32
```

**2. Привяжите к localhost при использовании обратного прокси.** Установите `WHISPER_LISTEN_ADDR=127.0.0.1` в `/etc/whisper/whisper.conf`, чтобы незашифрованный порт нельзя было достичь напрямую снаружи хоста. Перезапустите командой `sudo systemctl restart whisper`.

**3. Ограничьте размер загружаемых файлов.** Сервер отклоняет загрузки больше `WHISPER_MAX_UPLOAD_MB` (по умолчанию `1024`). Для развёртываний, доступных из интернета, также настройте обратный прокси на отклонение слишком больших загрузок до того, как они достигнут приложения (например, nginx `client_max_body_size 100M;`).

**4. Следите за уровнем журналирования.** При `WHISPER_LOG_LEVEL=DEBUG` текст транскрипции может попадать в журналы. На общих системах сохраняйте уровень `INFO` или выше.

**5. Включите CORS на прокси при вызове из браузера.** Сервер по умолчанию не устанавливает заголовки `Access-Control-Allow-Origin`; добавьте их на обратном прокси, если планируете вызывать API напрямую с веб-страницы другого источника.

**6. Рассмотрите ограничение частоты запросов.** Разместите перед сервером ограничитель частоты (например, nginx `limit_req_zone`, Caddy `rate_limit`), чтобы ограничить количество одновременных запросов транскрипции на один IP-адрес клиента.

## Использование обратного прокси

Для развёртываний с доступом из интернета разместите обратный прокси перед Whisper для обработки HTTPS-терминации.

**Пример с [Caddy](https://caddyserver.com/docs/)** (автоматический TLS через Let's Encrypt):

```
whisper.example.com {
  reverse_proxy localhost:9000
}
```

**Пример с nginx:**

```nginx
server {
    listen 443 ssl;
    server_name whisper.example.com;

    ssl_certificate     /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    # Аудиофайлы могут быть большими — увеличьте лимит загрузки при необходимости
    client_max_body_size 100M;

    location / {
        proxy_pass http://127.0.0.1:9000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;       # требуется для потоковой передачи SSE
        proxy_read_timeout 300s;
    }
}
```

## Использование с другими AI-сервисами

Whisper можно использовать как службу распознавания речи в более широком self-hosted AI-стеке.

Готовые полные и облегчённые стеки Docker Compose, примеры ручного запуска через `docker run`, а также примеры голосовых, RAG- и MCP-конвейеров с SpeakCrate, EmbedCrate, GatewayCrate, InferCrate, ParseCrate и UplinkCrate см. в [Self-Hosted AI Stack](https://github.com/hwdsl2/self-hosted-ai-stack/blob/main/docs/README-ru.md).

**AI-сервисы на базе Docker:**

- **Речь:** [ScribeCrate](https://github.com/hwdsl2/scribecrate/blob/main/docs/README-ru.md), [SpeakCrate](https://github.com/hwdsl2/speakcrate/blob/main/docs/README-ru.md)
- **Документы и поиск:** [ParseCrate](https://github.com/hwdsl2/parsecrate/blob/main/docs/README-ru.md), [EmbedCrate](https://github.com/hwdsl2/embedcrate/blob/main/docs/README-ru.md)
- **Модели и шлюзы:** [InferCrate](https://github.com/hwdsl2/infercrate/blob/main/docs/README-ru.md), [GatewayCrate](https://github.com/hwdsl2/gatewaycrate/blob/main/docs/README-ru.md), [UplinkCrate](https://github.com/hwdsl2/uplinkcrate/blob/main/docs/README-ru.md)

## Автоматическая установка с пользовательскими параметрами

```bash
sudo bash whisper.sh --auto --model base --port 9000
```

При использовании `--auto` все параметры установки необязательны. Значения по умолчанию: модель `base`, порт `9000`, адрес прослушивания `0.0.0.0`.

## Технические детали

- Поддержка ОС: Ubuntu 22.04+, Debian 12+, AlmaLinux/Rocky/CentOS 9+, RHEL 9+, Fedora
- Среда выполнения: Python 3.9+ (виртуальное окружение в `/opt/whisper/venv`)
- STT-движок: [faster-whisper](https://github.com/SYSTRAN/faster-whisper) с CTranslate2 (INT8 по умолчанию)
- API-фреймворк: [FastAPI](https://fastapi.tiangolo.com/) + [Uvicorn](https://www.uvicorn.org/)
- API-сервер: [`api_server.py`](../api_server.py) (устанавливается в `/opt/whisper/api_server.py`)
- Декодирование аудио: [PyAV](https://github.com/PyAV-Org/PyAV) (встроенные библиотеки FFmpeg — системный `ffmpeg` не требуется)
- Каталог данных: `/var/lib/whisper` (кэш моделей, сохраняется при обновлениях)
- Файл конфигурации: `/etc/whisper/whisper.conf`
- Служба: `whisper.service` (systemd, работает от имени выделенного системного пользователя `whisper`)

## Лицензия

Copyright (C) 2026 Lin Song   
Эта работа распространяется под [лицензией MIT](https://opensource.org/licenses/MIT).

**faster-whisper** является Copyright (C) SYSTRAN, и распространяется под [лицензией MIT](https://github.com/SYSTRAN/faster-whisper/blob/master/LICENSE).

Данный проект является независимой установкой для Whisper и не связан с OpenAI или SYSTRAN, не одобрен и не спонсируется ими.
