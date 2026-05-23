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
brew install ansible        # macOS
# или
pip install ansible         # Linux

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
```

Если ключа нет — сгенерировать:
```bash
ssh-keygen -t ed25519 -C "devops"
```

### 4. Запустить playbook

```bash
ansible-playbook -i inventory.ini playbook.yml
```

---

## Что делает playbook — пошагово

| Шаг | Модуль | Действие |
|-----|--------|----------|
| 1 | `ansible.builtin.user` | Создаёт пользователя с домашней директорией и `/bin/bash` |
| 2 | `ansible.builtin.copy` + `validate` | Записывает судоерс-правило, проверяет через `visudo -c` |
| 3 | `ansible.posix.authorized_key` | Добавляет публичный ключ в `~/.ssh/authorized_keys` |
| 4 | `ansible.builtin.lineinfile` × 3 | Выставляет `PasswordAuthentication no`, `ChallengeResponseAuthentication no`, `PubkeyAuthentication yes` |
| — | handler: Restart sshd | Перезагружает конфиг через `kill -HUP` — без разрыва текущих соединений |
| 5 | `ansible.builtin.file` | Создаёт `/opt/devops_data` с правами `660`, владелец — пользователь |

---

## Результат выполнения

Тест запускался против Docker-контейнера Ubuntu 22.04 с SSH-сервером.

### Первый запуск

```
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

RUNNING HANDLER [Restart sshd] *************************************************
changed: [server01]

PLAY RECAP *********************************************************************
server01    : ok=9    changed=8    unreachable=0    failed=0    skipped=0
```

### Повторный запуск — идемпотентность

```
PLAY RECAP *********************************************************************
server01    : ok=8    changed=0    unreachable=0    failed=0    skipped=0
```

`changed=0` — playbook идемпотентен, повторный запуск ничего не меняет.

---

## Проверка на сервере

### 1. Пользователь создан

```bash
id devops
```
```
uid=1000(devops) gid=1000(devops) groups=1000(devops)
```

### 2. Sudo без пароля

```bash
cat /etc/sudoers.d/devops
```
```
devops ALL=(ALL) NOPASSWD: ALL
```

### 3. SSH-ключ добавлен

```bash
cat /home/devops/.ssh/authorized_keys
```
```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJTlv... devops-ansible
```

### 4. Парольная авторизация отключена

```bash
grep -E "PasswordAuthentication|ChallengeResponse|PubkeyAuthentication" /etc/ssh/sshd_config
```
```
PubkeyAuthentication yes
PasswordAuthentication no
ChallengeResponseAuthentication no
```

### 5. Директория создана с правами 660

```bash
ls -la /opt/
```
```
drw-rw---- 2 devops devops 4096 May 23 13:40 devops_data
```

### 6. Подключение по ключу работает

```bash
ssh -i ~/.ssh/id_ed25519 devops@<IP>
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
- Ubuntu 22.04 / Debian 12 (для других дистрибутивов имя сервиса SSH может отличаться)
