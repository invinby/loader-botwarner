This Telegram bot downloads media from links, converts videos into video notes and photos into ASCII art, and makes QR codes from text.

[Русский](README.md) · **English**

## Start

Copy `.env.example` to `.env` and set `BOT_TOKEN` and `MAIN_ADMIN_ID`. Install the dependencies and start the bot:

```sh
python -m pip install -r requirements.txt
python main.py
```

## Requirements

Python 3.11 or later and a Telegram bot token. Video processing requires FFmpeg.

## Limitations

Downloads depend on link availability and site support in `yt-dlp`.

[MIT license](LICENSE). The original DepBank Bot was written by [TAIIENT](https://github.com/TAIIENT).
