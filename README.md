# MusicVault-Downloader

> Скачивание и воспроизведение музыки из различных источников

[![Discord.js](https://img.shields.io/badge/discord.js-v12.x-blue.svg)](https://discord.js.org)
[![Node.js](https://img.shields.io/badge/node.js-14.x-green.svg)](https://nodejs.org)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## 📋 О проекте

Скачивание и воспроизведение музыки из различных источников

Разработан в **2020 году** с использованием современных технологий Discord.js. Этот бот был создан для решения конкретных задач и прошел проверку временем на реальных серверах.

## ✨ Основные возможности

🎵 Поддержка YouTube и SoundCloud
📻 Качественное воспроизведение через Opus
📝 Система очередей треков
🔊 Регулировка громкости
⏯️ Управление воспроизведением (pause/resume/skip)
🔍 Поиск треков по названию

## 🛠 Технологии

- **Discord.js 12, YouTube API, SoundCloud API**
- **База данных:** Отсутствует / File-based
- **Архитектура:** Event-driven с queue системой

## 📦 Установка

```bash
# 1. Клонируйте репозиторий
git clone https://github.com/uwu-loli/musicvault-downloader.git
cd musicvault-downloader

# 2. Установите зависимости
npm install

# 3. Создайте .env файл (см. .env.example)
cp .env.example .env
nano .env

# 4. Запустите бота
npm start
```

## ⚙️ Настройка

1. Установите FFmpeg:
   - Linux: `sudo apt-get install ffmpeg`
   - Windows: Скачайте с https://ffmpeg.org

2. Получите YouTube API ключ (опционально):
   - Перейдите в https://console.developers.google.com
   - Создайте проект и активируйте YouTube Data API

3. Конфигурация:
   ```env
   DISCORD_TOKEN=ваш_токен_бота
   YOUTUBE_API_KEY=ваш_youtube_ключ
   ```

## 🚀 Запуск

### Режим разработки
```bash
npm run dev
```

### Production режим
```bash
npm start
```

### С PM2 (рекомендуется для продакшена)
```bash
pm2 start ecosystem.config.js
pm2 save
```

## 📝 Команды

См. полный список команд в файле `COMMANDS.md` или используйте команду `!help` в Discord.

## 🔧 Конфигурация

Основные настройки находятся в:
- `.env` - токены и ключи API
- `config.json` - параметры бота
- `config/` - дополнительные конфигурации модулей

## 🐛 Известные проблемы

- Бот разработан для Discord.js 12.x, может требовать обновления для новых версий
- Некоторые зависимости могут быть устаревшими - обновите их осторожно

## 📚 Полезные ссылки

- [Discord.js Documentation](https://discord.js.org)
- [Discord Developer Portal](https://discord.com/developers)
- [MongoDB Documentation](https://docs.mongodb.com) (если используется)

## 🤝 Автор

**uwu-loli**
- GitHub: [@uwu-loli](https://github.com/uwu-loli)
- Discord: uwu-loli

## 📄 Лицензия

Этот проект распространяется под лицензией MIT. См. файл [LICENSE](LICENSE) для деталей.

## ⚠️ Disclaimer

Это архивный проект 2020 года, предоставляется "как есть" без гарантий. Используйте на свой риск.

---

**Сделано с ❤️ для Discord сообщества**

*Если проект был полезен - поставьте ⭐ на GitHub!*
