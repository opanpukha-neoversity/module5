# Панпуха Олексій — Homework Module 5
## Завдання 1. Мережева діагностика
### Виконані команди
```bash
ip a
ip -br a
ping -c 4 8.8.8.8
ss -tulpn
```

або для перегляду назв процесів:
```bash
sudo ss -tulpn
```

### Результат

Локальна IP-адреса мого активного інтерфейсу: `192.168.0.38/24 2a02:a318:21ef:9880:9280:e9e3:72e4:893c/64 2a02:a318:21ef:9880:227:1302:c28e:79e7/64 fe80::105:2e81:6d9f:97c0/64`, інтерфейс: `enp2s0`.

Команда `ping -c 4 8.8.8.8` показала успішні відповіді, тому доступ до інтернету є.

Команда `ss -tulpn` показала listening-порти. сервіс `users:(("spotify",pid=15019,fd=189))`, слухає порт `1900`.

## Завдання 2. SSH-доступ з ключами та config
### Виконані команди

Перевірка наявності SSH-ключа:

```bash
ls -l ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub
```

Генерація SSH-ключа:

```bash
ssh-keygen -t ed25519 -C "o.panpukha@student.neoversity.com.ua"
```

Копіювання ключа на сервер:
```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub oleksii
```

Створення або редагування SSH config:

```bash
nano ~/.ssh/config
```

Вміст файлу `~/.ssh/config`:

```
Host oleksii
    HostName 46.224.43.225
    User oleksii
    IdentitiesOnly yes
    IdentityFile ~/.ssh/id_ed25519
```

Налаштування прав доступу:
```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
```

Підключення короткою командою:

```bash
ssh oleksii
```

Перевірка підключення без пароля:
```bash
ssh -o PasswordAuthentication=no oleksii "echo SSH connection without password works"
```

Результат

У файлі `~/.ssh/config` було створено Host-запис з іменем oleksii.

Підключення командою ssh myserver працює. Перевірка з параметром PasswordAuthentication=no виконалась успішно, тому SSH-доступ через ключ працює без введення пароля.

## Завдання 3. Копіювання файлів між машинами
### Виконані команди

Створення локальної папки та тестового файлу:

```bash
mkdir -p ~/module5_local
echo "test" > ~/module5_local/test.txt
```

Створення директорії на сервері для SCP:

```bash
ssh oleksii "mkdir -p ~/module5_scp"
```

Копіювання файлу на сервер через SCP:
```bash
scp ~/module5_local/test.txt oleksii:~/module5_scp/
```

Створення директорії на сервері для rsync:

```bash
ssh oleksii "mkdir -p ~/module5_rsync"
```

Створення додаткового локального файлу:

```bash
echo "rsync test" > ~/module5_local/rsync_test.txt
```

Синхронізація локальної папки з сервером через rsync:

```bash
rsync -av ~/module5_local/ myserver:~/module5_rsync/
```

Підключення через SFTP:

```bash
sftp oleksii
```

Команди всередині SFTP:

```bash
ls module5_scp
ls module5_rsync
bye
```

Результат

Файл `test.txt` було передано на сервер у директорію:

`~/module5_scp/test.txt`

Локальна папка `~/module5_local/` була синхронізована з сервером у директорію:

`~/module5_rsync/`

Для перевірки наявності файлів використовувалась команда:

```bash
sftp myserver
```

та команди всередині SFTP:

```bash
ls module5_scp
ls module5_rsync
```

Файли присутні на сервері, отже передача через scp та синхронізація через rsync виконані успішно.
