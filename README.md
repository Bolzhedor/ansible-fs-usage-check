# Ansible FS Usage Check

Роль для проверки заполненности файловых систем на Linux-серверах (Debian, Ubuntu, WSL и т.д.).

## Функции
- Проверяет процент использования места
- Пороги warning/critical (настраиваемые)
- Игнорирует tmpfs, devtmpfs и т.п.
- Красивый отчёт в консоли
- Может падать с ошибкой при критической загрузке

## Запуск

```bash
cd /var/apps/ansible
ansible-playbook playbooks/check-fs.yml -K
