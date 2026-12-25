# Лабораторная работа №2. Управление системой и пользователями

## 1. Создание пользователей и групп

Мною были созданы пользователи: `admin`, `user1` и `user2`

А также группы: `developers` и `testers`

При помощи команд:
```bash
sudo useradd -m -s /bin/bash admin
sudo useradd -m -s /bin/bash user1
sudo useradd -m -s /bin/bash user2
sudo groupadd developers
sudo groupadd testers
```
![Добавление пользователей](Screenshots/useradd.png)

**Скриншот 1. Добавление пользователей**

![Добавление групп](Screenshots/groupadd.png)

**Скриншот 2. Добавление Групп**

После этого пользователи были распределены по группам следующи образом: `admin` и `user1` в `developers`, а `user2` - в `testers` При помощи команды, где `-a` - добавляет в группу, не удаляя пользователя из остальных групп:
```bash
sudo usermod -aG developers admin
```

![Распределение пользователей по группам](Screenshots/usermod.png)

**Скриншот 3. Распределение пользователей по группам**

Проверка распределения пользователей была проведена при помощи команды:
```bash
id admin
id user1
id user2
```
![Проверка распределения пользователей по группам](Screenshots/id.png)

**Скриншот 4. Проверка распределения пользователей по группам**

## 2. Настройка прав доступа

Были созданы два каталога: `/home/admin/data` и `/home/admin/logs`
При помощи команды:
```bash
sudo mkdir -p /home/admin/data
sudo mkdir -p /home/admin/logs
```
![Создание каталогов](Screenshots/mkdir.png)

**Скриншот 5. Создание каталогов**

После этого были изменены владельцы и группы:
```bash
sudo chown admin:admin /home/admin/data
sudo chown admin:developers /home/admin/logs
```
Команда `chown` изменяет владельца и группу каталога.

Затем изменены права:
```bash
sudo chmod 700 /home/admin/data
sudo chmod 770 /home/admin/logs
```
Команда `chmod` меняет права доступа.

Теперь каталог `data` даступен только для пользователя `admin`, а к каталогу `logs` полный доступ предоставлен группе `developers` и пользователю `admin`

Числовая запись `700` = `rwx------` — доступ к каталогу имеет только его владелец `admin`: он может просматривать содержимое, создавать и удалять файлы, а также входить в каталог.

`770` = `rwxrwx---` — полный доступ к каталогу предоставлен владельцу `admin` и группе `developers`: они могут просматривать содержимое, создавать и удалять файлы и входить в каталог.

![Изменение владельцев и групп, а также прав](Screenshots/chownandchmod.png)

**Скриншот 6. Изменение владельцев и групп, а также прав**

![Изменение владельцев и групп, а также прав](Screenshots/proverka.png)

**Скриншот 7. Проверка**

## 3. Команды для работы с пользователями

`useradd` - создаёт новую учётную запись пользователя;
`usermod` - изменяет параметры существующей учётной записи пользователя;
`groupadd` - создаёт новую группу пользователей;
`passwd` - устанавливает или изменяет пароль пользователя;
`chown` - изменяет владельца и группу файла или каталога;
`chmod` - изменяет права доступа к файлу или каталогу.

Для `user1` был изменен пароль командой:
```bash
sudo passwd user1
```
Учётная запись `user2` была заблокирована:
```bash
sudo usermod -L user2
```
После чего была выполнена проверка:
```bash
sudo passwd -S user2
```
![Изменение пароля, блокировка учетной записи и проверка](Screenshots/passwd.png)

**Скриншот 8. Изменение пароля, блокировка учетной записи и проверка**

## 4. Мониторинг активности пользователей

`who` - показывает пользователей, которые сейчас находятся в системе, их терминал и время входа

`w` - показывает текущих пользователей, время их входа, время бездействия и выполняемые команды

`last` - показывает историю входов пользователей

![Команда who](Screenshots/who.png)

**Скриншот 9. Команда `who`**

![Команда w](Screenshots/who.png)

**Скриншот 10. Команда `w`**

![Команда last](Screenshots/who.png)

**Скриншот 11. Команда `last`**

## 5. Автоматизация управления пользователями

Создан файл `users.txt` (формат строки: `логин группа`):
```bash
dev1 developers
dev2 developers
tester1 testers
tester2 testers
```
Скрипт create_users.sh:
```bash
#!/bin/bash

USERS_FILE="users.txt"

if [ "$EUID" -ne 0 ]; then
    echo "Error: run this script with sudo"
    exit 1
fi

if [ ! -f "$USERS_FILE" ]; then
    echo "Error: file $USERS_FILE not found!"
    exit 1
fi

while read -r username group; do
    [ -z "$username" ] && continue          # пропуск пустых строк

    # создать группу, если её ещё нет
    if ! getent group "$group" >/dev/null; then
        echo "Creating group $group..."
        groupadd "$group"
    fi

    # создать пользователя, если его ещё нет
    if id "$username" >/dev/null 2>&1; then
        echo "User $username already exists, skip"
    else
        echo "Creating user $username (group $group)..."
        useradd -m -s /bin/bash -G "$group" "$username"
        echo "User $username was successfully created"
    fi
done < "$USERS_FILE"

echo "Program end"
```

Запуск скрипта:
```bash
chmod +x create_users.sh
sudo ./create_users.sh
```
![Работа скрипта](Screenshots/script.png)

**Скриншот 12. Работа скрипта**

## Вывод
В ходе лабораторной работы были созданы пользователи и группы Linux, настроены права доступа к каталогам с помощью `chown` и `chmod`. Выполнены смена пароля и блокировка учётной записи, изучены команды мониторинга `who`, `w`, `last`. Также разработан Bash-скрипт для автоматизации создания пользователей и управления группами.