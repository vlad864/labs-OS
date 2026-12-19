# Лабораторная работа № 2. Управление учётными записями, группами и правами доступа в ОС Linux

**Выполнил:** Фролов Владислав Валентинович

**Цель работы:** освоить базовые средства администрирования пользователей и групп в Debian Linux, научиться разграничивать права доступа к каталогам с помощью `chmod` и `chown`, проводить аудит активных сессий и автоматизировать создание учётных записей через bash-скрипты.

---

## 1. Работа с учётными записями и группами

### 1.1. Регистрация новых пользователей

С помощью утилиты `adduser` (автоматически формирует домашний каталог, пароль и т.п.) в систему добавлены три учётные записи: `admin`, `user1` и `user2`.

```bash
sudo adduser admin
sudo adduser user1
sudo adduser user2
```

<img width="464" height="578" alt="image" src="https://github.com/user-attachments/assets/426515a3-3242-4d83-8b9c-53ad95d050e5" />

```bash
sudo useradd -m test
```

<img width="401" height="48" alt="image" src="https://github.com/user-attachments/assets/aa48a8fb-d20c-4b85-8981-53eaa1b10f79" />

### 1.2. Формирование групп и распределение ролей

С помощью утилиты `groupadd` в систему добавлены две рабочие группы: `developers` и `testers`.

```bash
sudo groupadd developers
sudo groupadd testers
```
<img width="524" height="90" alt="image" src="https://github.com/user-attachments/assets/b3955047-ae83-4640-ac6f-6c958406de8a" />


Далее созданные пользователи распределены по группам:
* учётная запись `admin` включена в группу `developers`;
* учётные записи `user1` и `user2` добавлены в группу `testers`.

Для привязки использовались команды `usermod -aG` (ключ `-a` сохраняет текущие группы пользователя, не перезаписывая их) и `gpasswd -a`.

```bash
sudo usermod -aG developers admin
sudo usermod -aG testers user1
sudo gpasswd -a user2 testers
```

<img width="565" height="103" alt="image" src="https://github.com/user-attachments/assets/7dba8f5a-9e5e-48a6-9c4a-bfaacb36a588" />


Проверка корректности привязки выполнена через системную базу данных командой `getent group`:

```bash
getent group developers testers
```

<img width="523" height="65" alt="image" src="https://github.com/user-attachments/assets/f92bceda-b3db-4d51-a00f-c51b4ee9647f" />


---

## 2. Разграничение прав доступа к каталогам

### 2.1. Подготовка директорий

Внутри домашнего каталога `/home/admin` созданы две рабочие директории: `data` и `logs`.

```bash
sudo mkdir -p /home/admin/data /home/admin/logs
```

<img width="734" height="64" alt="image" src="https://github.com/user-attachments/assets/1d290394-f6a7-4ca0-af03-93b904987c07" />


### 2.2. Назначение владельцев и числовых масок доступа

Для защиты данных с помощью `chown` назначены владельцы, а через числовую маску `chmod` (`r=4`, `w=2`, `x=1`) заданы права:

1. **Каталог `/home/admin/data`:** назначен владелец `admin:admin` и права `700` (`drwx------`). Читать, изменять файлы и входить в директорию может только сам `admin`, для остальных доступ закрыт.
2. **Каталог `/home/admin/logs`:** назначен владелец `admin:developers` и права `770` (`drwxrwx---`). Полный доступ открыт для `admin` и всех участников группы `developers`.

```bash
sudo chown admin:admin /home/admin/data
sudo chmod 700 /home/admin/data

sudo chown admin:developers /home/admin/logs
sudo chmod 770 /home/admin/logs
```
<img width="602" height="58" alt="image" src="https://github.com/user-attachments/assets/3b2ce33b-1957-4676-9861-7185d0d02a9e" />

<img width="666" height="72" alt="image" src="https://github.com/user-attachments/assets/90496acd-f197-4435-bed6-fb775f94062d" />


Итоговые атрибуты директорий проверены командой `ls -ld`:

```bash
sudo ls -ld /home/admin/data /home/admin/logs
```

<img width="761" height="89" alt="image" src="https://github.com/user-attachments/assets/c7fb9c7e-7b71-452d-b197-902eccc1c0df" />


---

## 3. Пароли и блокировка учётных записей

### 3.1. Справочник основных утилит администрирования

Для управления пользователями, группами и правами доступа в ходе работы использовались следующие системные команды:

| Утилита | Назначение в системе | Пример из лабораторной работы |
| :--- | :--- | :--- |
| `useradd` | Интерактивное создание пользователя с домашней папкой | `sudo useradd -m test` |
| `groupadd` | Регистрация новой пользовательской группы | `sudo groupadd developers` |
| `usermod` | Изменение параметров учётки, добавление в группы, блокировка | `sudo usermod -aG developers admin` |
| `gpasswd` | Администрирование состава групп | `sudo gpasswd -a user2 testers` |
| `getent` | Просмотр записей из системных баз данных (`passwd`, `group`) | `getent group developers testers` |
| `passwd` | Установка или смена пароля пользователя в `/etc/shadow` | `sudo passwd user1` |
| `chown` | Смена пользователя-владельца и группы для файла или каталога | `sudo chown admin:developers /home/admin/logs` |
| `chmod` | Изменение числовых или символьных прав доступа (`r`, `w`, `x`) | `sudo chmod 770 /home/admin/logs` |

### 3.2. Смена пароля и блокировка входа

Для проверки управления паролями у учётной записи `user1` был обновлён пароль с помощью утилиты `passwd` (система записывает новый зашифрованный хеш в `/etc/shadow`):

```bash
sudo passwd user1
```

<img width="449" height="90" alt="image" src="https://github.com/user-attachments/assets/c9980281-0e6a-4f71-8f2b-330862d65baf" />


Учётная запись `user2` заблокирована командой `usermod -L`, которая добавляет символ `!` перед хешем пароля и запрещает авторизацию. Попытка переключиться в сессию этого пользователя через `su - user2` завершилась ошибкой аутентификации, что подтверждает корректную работу блокировки:

```bash
sudo usermod -L user2
su - user2
```
<img width="454" height="85" alt="image" src="https://github.com/user-attachments/assets/a9213f5d-c782-42e4-aa81-a05f3dbd1673" />



## 4. Аудит и мониторинг активности пользователей

Для отслеживания подключений и текущей нагрузки на систему применялись три утилиты:
1. **`who`** — отображает список авторизованных в данный момент пользователей, используемые терминалы (`tty`/`pts`), время старта сессии и IP-адрес клиента.
2. **`w`** — расширяет вывод `who`, добавляя информацию о текущей активности каждого пользователя (запущенных процессах), времени простоя (`IDLE`) и средней нагрузке на систему (`load average`).
3. **`last`** — считывает журнал `/var/log/wtmp`, показывая хронологию входов, выходов и перезагрузок системы.

```bash
who
w
```

<img width="1138" height="155" alt="image" src="https://github.com/user-attachments/assets/d61e4632-a5dd-48d8-9876-e690982a15f5" />

```bash
last -n 10
```

<img width="861" height="272" alt="image" src="https://github.com/user-attachments/assets/24fda3b1-1623-4014-8f6e-e5f2308789db" />

---

## 5. Пакетное создание пользователей через Bash-скрипт

### 5.1. Подготовка исходного файла

В рабочей директории `~/bash_script` создан текстовый файл `create_users.txt`. Каждая строка файла содержит имя нового пользователя и его целевую группу, разделённые двоеточием (`логин:группа`).

```bash
mkdir -p ~/bash_script && cd ~/bash_script
echo "vlad:developers" > create_users.txt
echo "nikita:testers" >> create_users.txt
echo "artem:testers" >> create_users.txt
cat create_users.txt
```

<img width="799" height="180" alt="image" src="https://github.com/user-attachments/assets/ed3ea3f8-6516-4e2a-9812-b28bfac4c6b0" />


### 5.2. Разработка и запуск сценария

Для автоматизации написан bash-скрипт `create_user.sh`. Алгоритм его работы включает следующие этапы:
1. Запрос имени входного файла у пользователя (`read -p`) и проверка его наличия в системе (`if [ ! -f "$file" ]`).
2. Построчное чтение файла в цикле `while` с разделением строки по символу `:` (`IFS=:`).
3. Создание целевой группы с ключом `-f`, чтобы избежать ошибки, если такая группа уже существует.
4. Проверка через `id`, заведён ли уже пользователь: если его нет — регистрация с домашним каталогом (`-m`) и добавлением в указанную группу (`-G`).

```bash
#!/bin/bash

read -p "Введите имя файла: " file

if [ ! -f "\$file" ]; then
    echo "Файл \$file не найден!"
    exit 1
fi

while IFS=: read -r username group; do
    [ -z "\$username" ] && continue
    groupadd -f "\$group"
    if id "\$username" &>/dev/null; then
        echo "Пользователь \$username уже существует"
    else
        useradd -m -G "group" "username"
        echo "Пользователь username создан и добавлен в группу group"
    fi
done < "\$file"
```

<img width="835" height="455" alt="image" src="https://github.com/user-attachments/assets/02e5c310-d5bb-4c13-8aa0-faacca0a6450" />


Скрипту выданы права на выполнение (`chmod +x`), после чего он запущен с привилегиями суперпользователя (`sudo`). При запросе введено имя файла `create_users.txt`:

```bash
chmod +x create_user.sh
sudo ./create_user.sh
```

<img width="658" height="154" alt="image" src="https://github.com/user-attachments/assets/8f11afbd-9edc-4f99-bdfc-fae805af842c" />


Проверка системных файлов `/etc/passwd` и базы групп подтвердила создание учётных записей `vlad`, `nikita` и `artem` и их распределение по группам `developers` и `testers`:

```bash
tail -n 3 /etc/passwd
getent group developers testers
```

<img width="530" height="151" alt="image" src="https://github.com/user-attachments/assets/b25e94f8-ec81-4b45-8791-989b4e7f37b5" />


## Вывод

В результате выполнения лабораторной работы достигнута поставленная цель: на практике отработаны навыки управления учётными записями и группами в Debian Linux (`adduser`, `useradd`, `groupadd`, `usermod`, `gpasswd`, `passwd`). С помощью утилит `chown` и `chmod` настроено разграничение прав доступа для каталогов `/home/admin/data` (режим `700` только для владельца) и `/home/admin/logs` (режим `770` для владельца и группы `developers`). Также изучены инструменты аудита активных сессий (`who`, `w`, `last`) и реализован bash-скрипт `create_user.sh` для пакетного заведения пользователей из текстового файла.

