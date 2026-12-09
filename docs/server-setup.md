# Настройка учебного сервера

## 10. Ansible

Проект находится в каталоге `ansible/`. Управляющий узел — macOS с Ansible;
управляемый узел — Ubuntu 26.04.1 ARM64 в UTM, рабочая копия `11-ansible`
из сохранённой `01-clean-install`. Предыдущие VM сохранены.
Подключение идёт напрямую по Host-only: `192.168.128.2:22`, без NAT-проброса.
Если адрес VM изменился, обновляются оба inventory.

`inventory/bootstrap.ini` использует `student` и пароль, вводимый интерактивно.
`inventory/prod.ini` использует `devops` и существующий ключ `~/.ssh/devops_vm`.
Пароль и закрытый ключ не входят в репозиторий. После bootstrap парольный SSH
отключён, пользователь `devops` имеет `sudo` без интерактивного запроса для
учебной автоматизации; ключ следует защищать как административный доступ.

Роли выполняются в порядке `base`, `ssh`, `nginx`, `app`:

- `base`: проверка ОС, зависимости удалённых модулей, официальный Docker Engine,
  пакет QEMU для запуска проверенного amd64-образа на ARM64.
- `ssh`: пользователь, открытый ключ, sudo с `visudo`, SSH с `sshd -t`, UFW.
- `nginx`: reverse proxy и handlers `nginx -t` → reload.
- `app`: загрузка образа до изменения контейнера, запуск, ожидание `/health`.

Образ: `ghcr.io/asdfh08/devops-ci-app`.
Полный проверенный SHA из работы №10: `22d333a041a7d29c05cc8cef2c6f5f618b37ebc5`.
Архитектура образа — `linux/amd64`, поэтому на ARM64 применяется пакет
`qemu-user-binfmt` из Ubuntu, проверяется регистрация `qemu-x86_64` с флагом `F`.
Приложение на сервере не собирается. Docker устанавливается для архитектуры
самой VM (`arm64`) и её выпуска Ubuntu (`resolute`).

Контейнер: `devops-ci-app`, порт `127.0.0.1:5000:5000`,
перезапуск `unless-stopped`. Nginx принимает HTTP на порту 80.
Проверки: `http://192.168.128.2/health` через Nginx и
`http://127.0.0.1:5000/health` на VM напрямую; ожидается `{"status":"ok"}`.
Внешняя публикация Docker ограничена loopback, поэтому порт 5000 не обходит
Nginx и UFW. HTTPS в этой работе не настраивается.

Из каталога `ansible/`:

```bash
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass
ansible-playbook site.yml
ansible-playbook verify.yml
```

Первый запуск переводит доступ на ключ; последующие не требуют пароля.
`force_handlers = True` гарантирует выполнение уведомлённых обработчиков и при
ошибке поздней задачи. Повторный запуск без расхождений должен давать `changed=0`.
`verify.yml` читает effective SSH configuration, состояние контейнера и `/health`;
он не исправляет конфигурацию. Проверка `sshd -T` имеет `changed_when: false`.

Host-only доступен с Mac, но недоступен напрямую GitHub-hosted runner.
Подключение CI к VM, runner и Secrets относятся к следующей работе.

Подтверждённые результаты 09.12.2026: первый запуск ok=31 changed=19 failed=0;
повторный ok=28 changed=0 failed=0. После drift восстановлены Nginx и контейнер
(changed=3); несуществующий тег дал 404 при сохранении доступного сервиса.
Аудит дважды дал ok=7 changed=0 failed=0, обнаружил остановленный контейнер
(ok=4 failed=1). После site.yml контейнер восстановлен (changed=1), аудит
снова дал ok=7 changed=0 failed=0, внешний /health вернул status=ok.
