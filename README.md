# Hystoff

**Hystoff** — универсальный десктопный инструмент. В одном окне собраны инструменты  Zapret, локальный прокси для Telegram и Cloudflare WARP. Приложение создано для удобства и упрощения обновления всех перечисленных инструментов и использовании в одном окне. 

## Что внутри

Hystoff использует открытые проекты:

- [Zapret](https://github.com/Flowseal/zapret-discord-youtube)
- [TgWsProxy](https://github.com/Flowseal/tg-ws-proxy)
- Cloudflare WARP 

## Системные требования

- Windows 10 / 11 (64-bit).
- Для работы WARP требуется установленный клиент Cloudflare WARP.

## Установка

Скачайте последний релиз и запустите `Hystoff.exe` (требуются права администратора для работы с сетевыми компонентами).

## Сборка из исходников

```bash
cd Hystoff-ultra
python -m PyInstaller --clean --noconfirm hystoff.spec
```

Используется Python 3.14+, PyQt6, psutil, requests.
