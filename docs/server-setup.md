## 8. Веб-сервер

- **Устанавливаемый пакет:** `nginx`.
- **Путь к конфигурации ресурса:** `/etc/nginx/sites-available/devops-site`.
- **Каталог ресурса, владелец, права:** `/var/www/devops-site`, `devops:devops`, каталоги `755`, файлы `644`.
- **Сертификат:** `/etc/ssl/certs/devops.crt`, `root:root`, `644`.
- **Ключ:** `/etc/ssl/private/devops.key`, `root:root`, `600`.
- **Срок действия сертификата:** 365 дней.
- **Команда формирования сертификата:**

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/devops.key \
  -out /etc/ssl/certs/devops.crt \
  -subj "/CN=devops.local" \
  -addext "subjectAltName=DNS:devops.local"
```
## 9. Контейнеризация

- **Способ установки Docker Engine:** официальный репозиторий Docker.
- **Участники группы `docker`:** `devops`.
- **Расположение проекта на сервере:** `/home/devops/app`.
- **Расположение файла `.env` и права:** `/home/devops/app/.env`, права `600`.
- **Публикуемые порты и адреса:** `127.0.0.1:5000:5000` (приложение); `80`, `443` (Nginx).
- **Именованные тома:** `app_db_data` → `/var/lib/postgresql/data`.

**Конфигурация обратного прокси-сервера**:
```nginx
location /app/ {
    proxy_pass http://127.0.0.1:5000/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```## 10. Ansible
- проект: `~/devops-course-2026/ansible`;
- управляющий узел: WSL Ubuntu; управляемый узел: `devops-vm`, Ubuntu 24.04, `192.168.56.101:22`;
- inventory: `bootstrap.ini` — первичный вход `student`, `prod.ini` — `devops` по ключу `~/.ssh/devops_vm`;
- роли: `base` — пакеты и Docker Engine; `ssh` — пользователь `devops`, ключ, sudo, UFW; `nginx` — reverse proxy; `app` — образ GHCR и контейнер;
- образ: `ghcr.io/kg367/devops-ci-app`;
- SHA: `ea7106c3d6cafd9d6407101baa58bbc07eb3f623`;
- контейнер: `devops-ci-app`, `127.0.0.1:5000`, health endpoint `/health`;
- первичный запуск: `ansible-playbook -i inventory/bootstrap.ini site.yml --become-password-file <файл>`;
- повторный запуск: `ansible-playbook site.yml`;
- read-only аудит: `ansible-playbook verify.yml`.
