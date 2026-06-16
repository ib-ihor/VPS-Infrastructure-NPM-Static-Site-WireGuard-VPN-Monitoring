# 🌐 VPS Infrastructure Orchestration

> Автоматизированный шаблон для развертывания безопасной и изолированной инфраструктуры на чистом VPS-сервере с помощью Docker Compose.

---

## 🔒 Концепция безопасности

* **Публичная зона (Интернет):** Открыт только ваш статический сайт-портфолио (Порты `80` / `443`).
* **Приватная зона (VPN):** Панель управления Nginx Proxy Manager, Portainer, Grafana и VPN-менеджер полностью скрыты файрволом и доступны **только** после авторизации в вашем личном `WireGuard VPN`.

---

## 📁 Структура репозитория

Для удобства управления, масштабирования и обновления каждый модуль вынесен в отдельную директорию со своим `docker-compose.yml` файлом:

```text
.
├── proxy/
│   └── docker-compose.yml      # Nginx Proxy Manager (Маршрутизация и SSL)
├── vpn/
│   └── docker-compose.yml      # WireGuard (WG-Easy + Web UI)
├── portfolio/
│   ├── docker-compose.yml      # Nginx (Раздача статики)
│   └── html/                   # Папка для ваших файлов (index.html, css, js)
└── monitoring/
    └── docker-compose.yml      # Portainer, Prometheus, Grafana, Node-Exporter
```

---

## 🚀 Быстрый старт

### 1. Подготовка сервера и Firewall (UFW)
Подключитесь к свежей ОС Ubuntu по SSH и выполните базовую настройку безопасности:

```bash
# Обновление пакетов и установка Docker
sudo apt update && sudo apt upgrade -y
sudo apt install docker.io docker-compose-v2 -y
sudo systemctl enable --now docker

# Настройка файрвола
sudo ufw allow ssh          # Порт для подключения по SSH
sudo ufw allow 80/tcp       # Публичный HTTP
sudo ufw allow 443/tcp      # Публичный HTTPS
sudo ufw allow 51820/udp    # Порт для работы WireGuard VPN
sudo ufw enable
```

### 2. Инициализация сети и структуры папок
Создайте виртуальную сеть Docker, которая объединит все независимые compose-файлы, а также создайте необходимые директории:

```bash
docker network create proxy-net
mkdir -p ~/projects/proxy ~/projects/vpn ~/projects/portfolio/html ~/projects/monitoring
```

### 3. Развертывание модулей
Скопируйте файлы `docker-compose.yml` из соответствующих папок данного репозитория в аналогичные папки на вашем сервере. Запустите каждый модуль командой:

```bash
# Пример для модуля VPN (выполнить для каждого модуля в его папке)
cd ~/projects/vpn
docker compose up -d
```

---

## 🔧 Настройка маршрутизации и VPN

1. **Вход в админку NPM (Первый раз):** Пробросьте порт через SSH-туннель: `ssh -L 8181:127.0.0.1:81 root@IP_ВАШЕГО_VPS`. Откройте в браузере `http://127.0.0.1:8181` (Дефолтные данные: `admin@example.com` / `changeme`).
2. **Активация VPN:** Временно откройте порт панели VPN на сервере (`sudo ufw allow 51821/tcp`), зайдите на `http://IP_ВАШЕГО_VPS:51821`, создайте клиента, скачайте `.conf` файл для приложения WireGuard. После подключения закройте порт (`sudo ufw delete allow 51821/tcp`).
3. **Защита админок:** При добавлении Proxy Host для Portainer/Grafana/VPN, обязательно перейдите во вкладку **Advanced** в NPM и добавьте директиву блокировки внешнего трафика:
   ```nginx
   allow 10.8.0.0/24;
   allow 172.16.0.0/12;
   deny all;
   ```

---


