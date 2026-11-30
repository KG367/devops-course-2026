## 8. Веб-сервер
(устанавливаемый пакет; путь к конфигурации ресурса; каталог ресурса, его владелец
и права; пути к сертификату и ключу, их права; команда формирования сертификата,
срок его действия)

## 10. Ansible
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
