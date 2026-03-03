# Установка Docker

Для ЛР-4 нужен Docker — он используется для запуска PostgreSQL через `docker-compose`.

---

## Linux (Ubuntu / Fedora)

### Ubuntu / Debian
```bash
# Удалить старые версии (если были)
sudo apt remove docker docker-engine docker.io containerd runc

# Установить зависимости
sudo apt update
sudo apt install ca-certificates curl gnupg

# Добавить GPG-ключ Docker
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Добавить репозиторий
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Установить Docker Engine + Docker Compose
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

### Fedora
```bash
sudo dnf install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo
sudo dnf install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

### После установки (любой дистрибутив)
```bash
# Запустить Docker
sudo systemctl start docker
sudo systemctl enable docker

# Добавить текущего пользователя в группу docker (чтобы не писать sudo)
sudo usermod -aG docker $USER

# Перелогиниться или выполнить
newgrp docker

# Проверить
docker --version
docker compose version
```

---

## Windows

### Вариант 1: Docker Desktop (рекомендуется)
1. Для начала установить `WSL 2`. Для этого нужно открыть PowerShell от имени администратора и выполнить команду ниже
```shell
wsl --install

# Ну или если первый вариант не работает
wsl.exe --install
```
1. Скачать установщик: https://www.docker.com/products/docker-desktop/
2. Запустить `.exe`, следовать инструкциям.
3. При установке выбрать **WSL 2 backend** (не Hyper-V).
4. После установки перезагрузить компьютер.
5. Запустить Docker Desktop, дождаться зелёного индикатора.

### Вариант 2: Docker Engine через WSL 2
Если не хотите Docker Desktop:
1. Установить WSL 2 (см выше).
2. Установить Ubuntu из Microsoft Store.
3. Внутри Ubuntu выполнить команды из секции **Linux (Ubuntu)** выше.

### Проверка (PowerShell или WSL-терминал)
```bash
docker --version
docker compose version
docker run hello-world
```

---

## Проверка для ЛР-4

После установки Docker убедитесь, что он работает:

```bash
# В директории проекта (где лежит docker-compose.yml)
docker compose up -d

# Проверить, что контейнер запущен
docker compose ps

# Подключиться к БД (опционально)
docker compose exec postgres psql -U postgres

# Остановить
docker compose down
```

Если `docker compose ps` показывает контейнер `postgres` в статусе `running` — всё готово.
