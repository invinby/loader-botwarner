Бот Telegram скачивает медиа по ссылкам, превращает видео в кружки, фото в ASCII, а текст в QR-коды.

**Русский** · [English](README.en.md)

## Запуск

Скопируй `.env.example` в `.env` и задай `BOT_TOKEN` и `MAIN_ADMIN_ID`. Установи зависимости и запусти бота:

```sh
python -m pip install -r requirements.txt
python main.py
```

## Требования

Нужны Python 3.11 или новее и токен бота Telegram. Для обработки видео нужен FFmpeg.

## Ограничения

Скачивание зависит от поддержки площадки в `yt-dlp` и доступности ссылки.

Лицензия [MIT](LICENSE). Автор исходного DepBank Bot указан в истории проекта: [TAIIENT](https://github.com/TAIIENT).
