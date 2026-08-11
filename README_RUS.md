# 🚀 Инструкция по локальному запуску на CentOS 10

> **A股自选股智能分析系统** — интеллектуальная система анализа акций на основе AI для рынка A-акций, Hong Kong, США, Японии, Кореи и Тайваня.

Этот документ содержит подробное руководство по развертыванию и запуску приложения на **CentOS Stream 10**.

---

## 📋 Требования к системе

| Компонент | Минимальные требования | Рекомендуемые |
|-----------|----------------------|---------------|
| **ОС** | CentOS Stream 10 | CentOS Stream 10 (последняя версия) |
| **CPU** | 2 ядра | 4+ ядра |
| **RAM** | 2 GB | 4-8 GB (для полного анализа с изображениями) |
| **Диск** | 10 GB | 20+ GB |
| **Python** | 3.10+ | 3.11 |
| **Сеть** | Доступ к интернету | Стабильное соединение для API |

---

## 🔧 Варианты развертывания

| Вариант | Преимущества | Недостатки | Сценарий использования |
|---------|-------------|------------|------------------------|
| **Docker Compose** ⭐ | Быстрое развертывание, изоляция, легкая миграция | Требует установки Docker | **Рекомендуется** для большинства сценариев |
| **Прямая установка** | Простота, нет дополнительных зависимостей | Зависимости окружения, сложная миграция | Временное тестирование |
| **Systemd сервис** | Системное управление, автозапуск | Сложная настройка | Долгосрочная стабильная работа |

---

## 🐳 Вариант 1: Docker Compose (Рекомендуется)

### Шаг 1: Установка Docker

```bash
# Удалите старые версии, если есть
sudo dnf remove -y docker \
                 docker-client \
                 docker-client-latest \
                 docker-common \
                 docker-latest \
                 docker-latest-logrotate \
                 docker-logrotate \
                 docker-engine

# Добавьте репозиторий Docker
sudo dnf install -y dnf-utils
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

# Установите Docker CE и Docker Compose
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Запустите Docker
sudo systemctl start docker
sudo systemctl enable docker

# Добавьте текущего пользователя в группу docker (выйдите и войдите снова)
sudo usermod -aG docker $USER
```

Проверьте установку:
```bash
docker --version
docker compose version
```

### Шаг 2: Подготовка проекта

```bash
# Клонируйте репозиторий
cd /opt
sudo git clone https://github.com/ZhuLinsen/daily_stock_analysis.git
cd daily_stock_analysis

# Измените владельца на текущего пользователя
sudo chown -R $USER:$USER /opt/daily_stock_analysis
```

### Шаг 3: Настройка конфигурации

```bash
# Скопируйте файл конфигурации
cp .env.example .env

# Отредактируйте конфигурацию
vim .env
```

#### Обязательные настройки в `.env`:

```ini
# Список акций (обязательно)
STOCK_LIST=600519,300750,002594,hk00700,AAPL

# AI модель (хотя бы одна)
ANSPIRE_API_KEYS=sk_your_api_key_here
# или
GEMINI_API_KEY=your_gemini_key
# или
AIHUBMIX_KEY=your_aihubmix_key

# Канал уведомлений (хотя бы один)
WECHAT_WEBHOOK_URL=https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=your_key
# или
FEISHU_WEBHOOK_URL=https://open.feishu.cn/open-apis/bot/v2/hook/your_key
# или
TELEGRAM_BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrsTUVwxyz
TELEGRAM_CHAT_ID=123456789
```

### Шаг 4: Запуск контейнеров

```bash
# Перейдите в директорию docker
cd /opt/daily_stock_analysis/docker

# Запустите сервисы (анализ + Web интерфейс)
docker compose up -d

# Проверьте статус
docker compose ps

# Просмотр логов
docker compose logs -f
```

После запуска Web интерфейс доступен по адресу: `http://<IP_сервера>:8000`

> **Важно:** Если не удается подключиться, откройте порт 8000 в брандмауэре:
> ```bash
> sudo firewall-cmd --permanent --add-port=8000/tcp
> sudo firewall-cmd --reload
> ```

### Шаг 5: Управление сервисами

```bash
# Остановка сервисов
docker compose down

# Перезапуск
docker compose restart

# Обновление кода
cd /opt/daily_stock_analysis
git pull
docker compose build --no-cache
docker compose up -d

# Вход в контейнер для отладки
docker compose exec -u dsa stock-analyzer bash

# Ручной запуск анализа
docker compose exec -u dsa stock-analyzer python main.py --no-notify
```

### Рекомендации по ресурсам

По умолчанию `docker-compose.yml` устанавливает:
- **limits.memory**: 1G
- **reservations.memory**: 512M

| Сценарий | Память | Примечания |
|----------|--------|------------|
| Минимальный | 512M | Только Web/API, одна акция, MAX_WORKERS=1 |
| Рекомендуемый | 1G | Обычный анализ (server ИЛИ analyzer) |
| Высокая нагрузка | 2G+ | server + analyzer, много акций, отчеты с изображениями |

---

## 💻 Вариант 2: Прямая установка

### Шаг 1: Установка системных зависимостей

```bash
# Обновите систему
sudo dnf update -y

# Установите необходимые пакеты
sudo dnf install -y \
    python3.11 \
    python3.11-pip \
    python3.11-devel \
    gcc \
    make \
    git \
    wget \
    curl \
    wkhtmltopdf \
    fontconfig \
    libjpeg-turbo \
    libXrender \
    libXext \
    nodejs \
    npm
```

### Шаг 2: Создание виртуального окружения

```bash
cd /opt/daily_stock_analysis

# Создайте виртуальное окружение
python3.11 -m venv venv

# Активируйте окружение
source venv/bin/activate

# Обновите pip
pip install --upgrade pip
```

### Шаг 3: Установка зависимостей Python

```bash
# Установите зависимости
pip install -r requirements.txt

# Для ускорения загрузки можно использовать зеркало Tsinghua
# pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### Шаг 4: Сборка Web интерфейса (опционально)

```bash
# Перейдите в директорию Web приложения
cd /opt/daily_stock_analysis/apps/dsa-web

# Установите Node.js зависимости
npm ci

# Соберите фронтенд
npm run build

# Вернитесь в корень проекта
cd /opt/daily_stock_analysis
```

### Шаг 5: Настройка конфигурации

```bash
# Скопируйте файл конфигурации
cp .env.example .env

# Отредактируйте конфигурацию
vim .env
```

Минимальная конфигурация:
```ini
STOCK_LIST=600519,300750
ANSPIRE_API_KEYS=sk_your_key_here
WECHAT_WEBHOOK_URL=https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=xxx
```

### Шаг 6: Запуск приложения

```bash
# Активируйте виртуальное окружение
source /opt/daily_stock_analysis/venv/bin/activate

# Одноразовый запуск
python main.py

# Режим планировщика (фоновый режим)
python main.py --schedule

# Запуск Web интерфейса
python main.py --webui-only

# Web интерфейс + анализ при старте
python main.py --webui
```

###常用 команды

```bash
# Отладочный режим
python main.py --debug

# Тестовый запуск без уведомлений
python main.py --dry-run

# Анализ конкретных акций
python main.py --stocks 600519,hk00700,AAPL

# Только обзор рынка
python main.py --market-review

# Запуск только API сервера
python main.py --serve-only
```

---

## 🔧 Вариант 3: Systemd сервис

### Шаг 1: Создание файла сервиса

```bash
sudo vim /etc/systemd/system/stock-analyzer.service
```

### Шаг 2: Содержимое файла сервиса

```ini
[Unit]
Description=Система анализа акций на основе AI
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/daily_stock_analysis
Environment="PATH=/opt/daily_stock_analysis/venv/bin"
ExecStart=/opt/daily_stock_analysis/venv/bin/python main.py --schedule
Restart=always
RestartSec=30
StandardOutput=journal
StandardError=journal
SyslogIdentifier=stock-analyzer

[Install]
WantedBy=multi-user.target
```

### Шаг 3: Запуск сервиса

```bash
# Перезагрузите конфигурацию systemd
sudo systemctl daemon-reload

# Запустите сервис
sudo systemctl start stock-analyzer

# Включите автозапуск при загрузке
sudo systemctl enable stock-analyzer

# Проверьте статус
sudo systemctl status stock-analyzer

# Просмотр логов
journalctl -u stock-analyzer -f
```

---

## 🔑 Конфигурация环境变量

### Обязательные переменные

| Переменная | Описание | Где получить |
|------------|----------|--------------|
| `STOCK_LIST` | Список акций (через запятую) | Коды акций |
| `ANSPIRE_API_KEYS` / `GEMINI_API_KEY` / `AIHUBMIX_KEY` | Ключ API AI модели | [Anspire](https://open.anspire.cn/?share_code=QFBC0FYC), [Google AI Studio](https://aistudio.google.com), [AIHubMix](https://inferera.com/?aff=CfMq) |
| Канал уведомлений | Хотя бы один канал | Соответствующая платформа |

### Опциональные переменные

| Переменная | По умолчанию | Описание |
|------------|--------------|----------|
| `SCHEDULE_ENABLED` | `false` | Включить планировщик |
| `SCHEDULE_TIME` | `18:00` | Время ежедневного выполнения |
| `MARKET_REVIEW_ENABLED` | `true` | Включить обзор рынка |
| `WEBUI_ENABLED` | `false` | Включить Web интерфейс |
| `WEBUI_HOST` | `127.0.0.1` | Адрес прослушивания (0.0.0.0 для внешнего доступа) |
| `WEBUI_PORT` | `8000` | Порт Web интерфейса |
| `MAX_WORKERS` | `3` | Максимальное количество потоков |
| `LOG_LEVEL` | `INFO` | Уровень логирования |

### Пример полной конфигурации

```ini
# Список акций
STOCK_LIST=600519,300750,002594,hk00700,AAPL,2330.TW

# AI модель
ANSPIRE_API_KEYS=sk_your_api_key_here

# Уведомления (Telegram)
TELEGRAM_BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrsTUVwxyz
TELEGRAM_CHAT_ID=123456789

# Планировщик
SCHEDULE_ENABLED=true
SCHEDULE_TIME=18:00
MARKET_REVIEW_ENABLED=true

# Web интерфейс
WEBUI_ENABLED=true
WEBUI_HOST=0.0.0.0
WEBUI_PORT=8000

# Производительность
MAX_WORKERS=3
LOG_LEVEL=INFO
```

---

## 🌐 Настройка брандмауэра

### Открытие портов

```bash
# Откройте порт Web интерфейса
sudo firewall-cmd --permanent --add-port=8000/tcp

# Перезагрузите брандмауэр
sudo firewall-cmd --reload

# Проверьте открытые порты
sudo firewall-cmd --list-ports
```

### Если используете прокси

Для доступа к Gemini API из Китая может потребоваться прокси:

```bash
# В .env добавьте
USE_PROXY=true
PROXY_HOST=127.0.0.1
PROXY_PORT=10809
```

Или в Docker Compose:
```yaml
environment:
  - http_proxy=http://your-proxy:port
  - https_proxy=http://your-proxy:port
```

---

## 📊 Мониторинг и обслуживание

### Просмотр логов

```bash
# Docker способ
docker compose logs -f --tail=100

# Прямая установка
tail -f /opt/daily_stock_analysis/logs/stock_analysis_*.log

# Systemd сервис
journalctl -u stock-analyzer -f
```

### Проверка здоровья

```bash
# Проверка процесса
ps aux | grep main.py

# Проверка последних отчетов
ls -la /opt/daily_stock_analysis/reports/

# Проверка базы данных
ls -la /opt/daily_stock_analysis/data/
```

### Регулярное обслуживание

```bash
# Очистка старых логов (хранить 7 дней)
find /opt/daily_stock_analysis/logs -mtime +7 -delete

# Очистка старых отчетов (хранить 30 дней)
find /opt/daily_stock_analysis/reports -mtime +30 -delete

# Очистка кэша Docker
docker system prune -af
```

---

## ❓ Решение проблем

### 1. Ошибка сборки Docker

```bash
# Очистите кэш и пересоберите
docker compose build --no-cache
docker compose up -d
```

### 2. Таймаут API

Проверьте подключение к интернету и настройки прокси:
```bash
ping api.openai.com
curl -I https://aistudio.google.com
```

### 3. Блокировка базы данных

```bash
# Остановите сервис
docker compose down
# или
sudo systemctl stop stock-analyzer

# Удалите lock файлы
rm /opt/daily_stock_analysis/data/*.lock

# Запустите снова
```

### 4. Недостаточно памяти

Если контейнер останавливается с OOM:

```yaml
# В docker-compose.yml увеличьте лимит
deploy:
  resources:
    limits:
      memory: 2G
    reservations:
      memory: 1G
```

Также уменьшите `MAX_WORKERS=1` в `.env`.

### 5. Проблемы с Web интерфейсом

**Симптомы:** Страница загружается, но элементы UI отображаются неправильно.

**Причина:** Отсутствуют CSS/JS файлы в `static/assets/`.

**Решение:**

```bash
# Для Docker
docker compose down
docker compose build --no-cache
docker compose up -d

# Для прямой установки
cd /opt/daily_stock_analysis/apps/dsa-web
npm ci
npm run build
cd /opt/daily_stock_analysis
python main.py --webui-only
```

Проверьте в браузере (F12 → Network) наличие 404 ошибок для `/assets/index-*.js` и `/assets/index-*.css`.

### 6. Ошибки efinance (PermissionError)

В Docker контейнере efinance записывает кэш в свой пакет, который принадлежит root. Исправлено автоматически в entrypoint.sh.

Если проблема сохраняется:
```bash
docker compose exec -u root stock-analyzer chown -R dsa:dsa $(python -c 'import efinance, pathlib; print(pathlib.Path(efinance.__file__).parent / "data")')
```

---

## 🔄 Миграция на другой сервер

### Резервное копирование

```bash
cd /opt/daily_stock_analysis
tar -czvf stock-analyzer-backup.tar.gz .env data/ logs/ reports/
```

### Восстановление на новом сервере

```bash
# Создайте директорию
mkdir -p /opt/daily_stock_analysis
cd /opt/daily_stock_analysis

# Клонируйте репозиторий
git clone https://github.com/ZhuLinsen/daily_stock_analysis.git .

# Распакуйте резервную копию
tar -xzvf /path/to/stock-analyzer-backup.tar.gz

# Запустите Docker
docker compose up -d

# Или активируйте прямую установку
source venv/bin/activate
python main.py --schedule
```

---

## 📈 Полезные скрипты

### Скрипт проверки статуса

Создайте `/opt/daily_stock_analysis/check_status.sh`:

```bash
#!/bin/bash

echo "=== Статус сервиса ==="
systemctl is-active stock-analyzer || docker compose ps

echo -e "\n=== Последние логи ==="
journalctl -u stock-analyzer -n 20 --no-pager || docker compose logs --tail=20

echo -e "\n=== Последние отчеты ==="
ls -lt /opt/daily_stock_analysis/reports/ | head -10

echo -e "\n=== Использование диска ==="
du -sh /opt/daily_stock_analysis/{data,logs,reports}
```

Сделайте исполняемым:
```bash
chmod +x /opt/daily_stock_analysis/check_status.sh
```

### Скрипт обновления

Создайте `/opt/daily_stock_analysis/update.sh`:

```bash
#!/bin/bash

cd /opt/daily_stock_analysis

echo "Обновление кода..."
git pull

echo "Пересборка контейнеров..."
docker compose build --no-cache

echo "Перезапуск сервисов..."
docker compose up -d

echo "Готово!"
```

---

## 📚 Дополнительные ресурсы

- [Полное руководство по конфигурации](docs/full-guide.md)
- [Руководство по LLM моделям](docs/LLM_CONFIG_GUIDE.md)
- [Настройка уведомлений](docs/full-guide.md#通知渠道详细配置)
- [Web интерфейс на облачном сервере](docs/deploy-webui-cloud.md)
- [FAQ](docs/FAQ.md)

---

## 📞 Поддержка

- **Email:** zhuls345@gmail.com
- **GitHub Issues:** https://github.com/ZhuLinsen/daily_stock_analysis/issues
- **Документация:** https://github.com/ZhuLinsen/daily_stock_analysis/tree/main/docs

---

## ⚠️ Отказ от ответственности

Этот проект предназначен только для образовательных и исследовательских целей. Он не является финансовой рекомендацией. Рынок акций сопряжен с рисками, инвестируйте осторожно. Авторы не несут ответственности за любые убытки, возникшие в результате использования этого проекта.

---

**Успешного развертывания! 🎉**
