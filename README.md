# ansible-user-setup

Ansible playbook для настройки пользователя на удалённом Linux-сервере.

---

## Задание

- Создать пользователя на удалённой машине.
- Дать пользователю права sudo (без пароля).
- Настроить SSH-авторизацию по ключам для пользователя.
- Отключить авторизацию по паролю при SSH-подключении.
- Создать директорию в `/opt/` с правами `660` для пользователя.

---

## Структура проекта

```
ansible-user-setup/
├── playbook.yml          # основной playbook
├── inventory.ini         # список хостов
├── group_vars/
│   └── all.yml           # переменные (имя пользователя, ключ, путь)
└── README.md
```

---

## Быстрый старт

### 1. Установить зависимости

```bash
pip install ansible
ansible-galaxy collection install ansible.posix
```

### 2. Заполнить inventory.ini

```ini
[target]
server01 ansible_host=<IP-адрес> ansible_user=root
```

### 3. Задать переменные в group_vars/all.yml

```yaml
new_user: devops
user_public_key: "ssh-ed25519 AAAA... user@host"
opt_dir: "/opt/devops_data"
```

Получить свой публичный ключ:
```bash
cat ~/.ssh/id_ed25519.pub
# или
cat ~/.ssh/id_rsa.pub
```

### 4. Запустить playbook

```bash
ansible-playbook -i inventory.ini playbook.yml
```

> **Важно:** первый запуск должен идти от пользователя с root-доступом (или через `--ask-become-pass`).  
> После выполнения playbook подключаться можно уже как `devops` по ключу.

---

## Что делает playbook — пошагово

| Шаг | Модуль | Действие |
|-----|--------|----------|
| 1 | `ansible.builtin.user` | Создаёт пользователя с домашней директорией и `/bin/bash` |
| 2 | `ansible.builtin.copy` + `validate` | Записывает судоерс-правило, проверяет через `visudo -c` |
| 3 | `ansible.posix.authorized_key` | Добавляет публичный ключ в `~/.ssh/authorized_keys` |
| 4 | `ansible.builtin.lineinfile` × 3 | Выставляет `PasswordAuthentication no`, `ChallengeResponseAuthentication no`, `PubkeyAuthentication yes` в `/etc/ssh/sshd_config` |
| — | handler: Restart sshd | Перезапускает `ssh` (Debian) или `sshd` (RHEL) только если конфиг менялся |
| 5 | `ansible.builtin.file` | Создаёт `/opt/devops_data` с правами `660`, владелец — пользователь |

---

## Результат выполнения

### Запуск playbook

```
$ ansible-playbook -i inventory.ini playbook.yml

PLAY [Setup user with sudo, SSH key auth and opt directory] ********************

TASK [Gathering Facts] *********************************************************
ok: [server01]

TASK [Create user devops] ******************************************************
changed: [server01]

TASK [Grant passwordless sudo to devops] ***************************************
changed: [server01]

TASK [Add SSH public key for devops] *******************************************
changed: [server01]

TASK [Disable SSH password authentication] *************************************
changed: [server01]

TASK [Disable ChallengeResponseAuthentication] *********************************
changed: [server01]

TASK [Ensure PubkeyAuthentication is enabled] **********************************
changed: [server01]

TASK [Create directory /opt/devops_data] ***************************************
changed: [server01]

RUNNING HANDLERS [Restart sshd] ************************************************
changed: [server01]

PLAY RECAP *********************************************************************
server01   : ok=9   changed=8   unreachable=0   failed=0   skipped=0
```

### Idempotency — повторный запуск

```
PLAY RECAP *********************************************************************
server01   : ok=9   changed=0   unreachable=0   failed=0   skipped=0
```

Все таски показывают `ok` — playbook идемпотентен.

### Проверка на сервере

```bash
# пользователь создан
id devops
# uid=1001(devops) gid=1001(devops) groups=1001(devops)

# sudo без пароля
cat /etc/sudoers.d/devops
# devops ALL=(ALL) NOPASSWD: ALL

# SSH ключ добавлен
cat /home/devops/.ssh/authorized_keys

# авторизация по паролю отключена
grep PasswordAuthentication /etc/ssh/sshd_config
# PasswordAuthentication no

# директория создана с правами 660
ls -la /opt/
# drw-rw---- 2 devops devops 4096 ... devops_data

# подключение по ключу
ssh devops@<IP>
```

---

## Переменные

| Переменная | По умолчанию | Описание |
|---|---|---|
| `new_user` | `devops` | Имя создаваемого пользователя |
| `user_public_key` | — | Публичный SSH-ключ (обязательно заменить) |
| `opt_dir` | `/opt/devops_data` | Путь до директории в /opt/ |
| `sshd_config_path` | `/etc/ssh/sshd_config` | Путь до конфига SSH |

---

## Требования

- Ansible ≥ 2.12
- Коллекция `ansible.posix` (`ansible-galaxy collection install ansible.posix`)
- Доступ к целевому серверу по SSH с правами root
