# Лабораторная работа №4. Безопасность системы и файловые системы

**Выполнил:** Фролов Владислав Валентинович, группа ИС-25  
**Стенд:** VMware Workstation Pro / Debian 13 (Trixie)  
**Учётная запись:** `zgu1@pc1`


## Цель работы

Освоить базовые механизмы защиты операционной системы Linux и управления дисковым пространством: настроить межсетевой экран UFW, автоматическое обновление пакетов безопасности, защиту SSH от перебора паролей с помощью Fail2ban, подключить дополнительный виртуальный диск в VMware с автомонтированием и реализовать скрипт мониторинга свободного места по расписанию.

---

## 1. Настройка межсетевого экрана (UFW)

### 1.1. Установка и настройка правил по умолчанию

Обновил индекс пакетов и установил утилиту `ufw`:

```bash
sudo apt update && sudo apt install ufw -y
```

![](Screenshots/01.png)

Задал базовую политику безопасности: весь входящий трафик блокируется, исходящий - разрешается:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

![](Screenshots/02.png)


### 1.2. Разрешение целевых служб и запуск файрвола

Чтобы не потерять удалённый доступ к виртуальной машине после активации фильтрации, предварительно разрешил соединения по протоколам SSH порт 22, HTTP порт 80 и HTTPS порт 443, после чего запустил файрвол:

```bash
sudo ufw allow ssh
sudo ufw allow http
sudo ufw allow https
sudo ufw enable
```

![](Screenshots/03.png)


### 1.3. Проверка правил в UFW и iptables

Проверил активные правила и статус службы с подробным выводом:

```bash
sudo ufw status verbose
```

В выводе подтверждено, что состояние - `active`, политика по умолчанию - `deny (incoming)`, разрешены только порты `22/tcp`, `80/tcp` и `443/tcp` для IPv4 и IPv6.

Поскольку UFW является надстройкой над `iptables`, проверил трансляцию правил в таблицы ядра:

```bash
sudo iptables -L -n -v
```

В цепочке `INPUT` установлена политика `DROP`, а пользовательские правила обрабатываются через вложенные цепочки `ufw-user-input`.

![](Screenshots/04.png)


---

## 2. Обеспечение безопасности системы

### 2.1. Автоматические обновления безопасности

Установил пакет `unattended-upgrades` для автоматической загрузки и установки критических обновлений безопасности:

```bash
sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure -plow unattended-upgrades
```

В интерактивном окне настройки подтвердил автоматическое скачивание и установку обновлений (**Yes**).

![](Screenshots/05.png)

![](Screenshots/06.png)

Проверил сгенерированный конфигурационный файл и убедился, что служба активна:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
sudo systemctl status unattended-upgrades
```

Значения `"1"` для параметров `Update-Package-Lists` и `Unattended-Upgrade` подтверждают ежедневную проверку и установку обновлений.


![](Screenshots/07.png)

### 2.2. Защита SSH от брутфорс-атак Fail2ban

Установил службу `fail2ban` совместно с пакетом `python3-systemd` необходим в Debian 13 для чтения логов напрямую из журнала `systemd`, так как файл логов по пути `/var/log/auth.log`  отсутствует:

```bash
sudo apt install fail2ban python3-systemd -y
```

![](Screenshots/08.png)


Чтобы системные обновления не перезаписали настройки в основном файле `jail.conf`, создал отдельный конфигурационный файл `/etc/fail2ban/jail.d/sshd.local`:

```bash
sudo nano /etc/fail2ban/jail.d/sshd.local
```

Добавил в него следующие параметры:

```ini
[sshd]
enabled = true
port = ssh
backend = systemd
maxretry = 4
findtime = 10m
bantime = 15m
```

При 4 неудачных попытках входа ближайшие 10 минут, IP-адрес блокируется на 15 минут.

![](Screenshots/09.png)


Включил автозапуск службы, перезапустил её и проверил состояние изолятора jail для SSH:

```bash
sudo systemctl enable --now fail2ban
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

![](Screenshots/10.png)


---

## 3. Управление файловыми системами

### 3.1. Подключение нового виртуального диска в VMware

Завершил работу виртуальной машины `sudo poweroff`. В VMware Workstation открыл настройки машины **VM → Settings → Hardware → Add → Hard Disk**, выбрал тип контроллера **SCSI**, создал новый виртуальный диск размером **5 ГБ** `zgudisk.vmdk` и запустил Debian.

![](Screenshots/11.png)


![](Screenshots/12.png)



![](Screenshots/13.png)



![](Screenshots/14.png)


### 3.2. Разметка диска и создание файловой системы

Проверил список блочных устройств в системе — новый диск определился как `/dev/sdb`:

```bash
lsblk
```

![](Screenshots/15.png)


Создал таблицу разделов MBR и один основной раздел на всё доступное пространство с помощью утилиты `fdisk`:

```bash
sudo fdisk /dev/sdb
```

*Последовательность команд в утилите: `n` - новый раздел, `p` - основной, `1` - номер раздела, `Enter` дважды для выбора границ по умолчанию, `w` - запись таблицы разделов на диск.*

<img width="1710" height="596" alt="image" src="https://github.com/user-attachments/assets/b7e8636e-8a8d-4f28-a00d-e1b8736199fb" />


Отформатировал созданный раздел `/dev/sdb1` в файловую систему `ext4`, создал каталог `/mnt/storage` и выполнил ручное монтирование:

```bash
sudo mkfs.ext4 /dev/sdb1
sudo mkdir -p /mnt/storage
sudo mount /dev/sdb1 /mnt/storage
df -h /mnt/storage
```

<img width="1710" height="414" alt="image" src="https://github.com/user-attachments/assets/8ee3517f-0573-4e5e-8013-c37ca7bb9468" />


### 3.3. Настройка автоматического монтирования

Узнал уникальный идентификатор (`UUID`) нового раздела:

```bash
sudo blkid /dev/sdb1
```

Сделал резервную копию файла `/etc/fstab` и открыл его для редактирования:

```bash
sudo cp /etc/fstab /etc/fstab.bak
sudo nano /etc/fstab
```

Добавил в конец файла строку монтирования по `UUID` использование `UUID` гарантирует корректное подключение диска даже при изменении порядка устройств, а опция `nofail` предотвращает зависание загрузки ОС при отсутствии диска:

```text
UUID=вставьте-ваш-UUID-раздела-sdb1  /mnt/storage  ext4  defaults,nofail  0  2
```

<img width="1710" height="154" alt="image" src="https://github.com/user-attachments/assets/206d6f94-02a0-4d36-9bf2-5c09e00b8320" />


Проверил корректность записи без перезагрузки: отмонтировал раздел, применил конфигурацию `fstab` и проверил таблицу монтирования:

```bash
sudo umount /mnt/storage
sudo mount -a
lsblk
```

<img width="1710" height="321" alt="image" src="https://github.com/user-attachments/assets/e2ebf313-9ea8-47f2-b2bb-e3bb34ff16f1" />

---

## 4. Мониторинг дискового пространства

### 4.1. Анализ дисков и каталогов

Изучил состояние дисковой подсистемы с помощью стандартных утилит:

* `lsblk` - отображает древовидную структуру всех блочных устройств, их размеры и точки монтирования.
* `df -h` - выводит статистику по смонтированным файловым системам (общий объём, занятое и доступное пространство в человекочитаемом формате).
* `du -sh /var/log` - подсчитывает суммарный объём, занимаемый конкретным каталогом на диске.
* `sudo fdisk -l` - выводит детальную техническую информацию о геометрии дисков, секторах и типах разделов.

```bash
lsblk
df -h
du -sh /var/log
sudo fdisk -l /dev/sdb
```

<img width="1710" height="920" alt="image" src="https://github.com/user-attachments/assets/f0d96711-46d3-42c0-99af-1dea58047c2b" />


### 4.2. Автоматическое оповещение при заполнении 80% 

Создал исполняемый bash-скрипт `/usr/local/bin/disk_monitor.sh`, который отслеживает процент заполнения корневого раздела `/` и при достижении порога 80% записывает предупреждение в лог-файл и системный журнал:

```bash
sudo nano /usr/local/bin/disk_monitor.sh
```

Код скрипта:

```bash
#!/bin/bash

THRESHOLD=80
TARGET_FS="/"
ALERT_LOG="/var/log/disk_alert.log"

CURRENT_USE=$(df -P "$TARGET_FS" | awk 'NR==2 {print $5}' | tr -d '%')

if [ "$CURRENT_USE" -ge "$THRESHOLD" ]; then
    MSG="$(date '+%Y-%m-%d %H:%M:%S') [WARNING] Раздел $TARGET_FS заполнен на ${CURRENT_USE}% (порог: ${THRESHOLD}%)"
    echo "$MSG" >> "$ALERT_LOG"
    logger -t disk_monitor "$MSG"
fi
```

Выдал права на исполнение:

```bash
sudo chmod +x /usr/local/bin/disk_monitor.sh
```

Для проверки работоспособности скрипта временно изменил значение `THRESHOLD=1`, запустил скрипт вручную и проверил появление записи в журнале `/var/log/disk_alert.log`, после чего вернул `THRESHOLD=80`:

```bash
sudo /usr/local/bin/disk_monitor.sh
cat /var/log/disk_alert.log
```

<img width="1710" height="793" alt="image" src="https://github.com/user-attachments/assets/62b1f801-0dd3-4c39-a087-15972b0f7ebd" />


Настроил регулярный запуск скрипта каждые 15 минут через планировщик задач `cron` от имени суперпользователя:

```bash
sudo crontab -e
```

<img width="1718" height="920" alt="image" src="https://github.com/user-attachments/assets/9dd872fb-d80b-486a-b786-d60137b9fb03" />


Добавленная строка расписания сканирование свободного места на диске каждые 15 минут:

```cron
*/15 * * * * /usr/local/bin/disk_monitor.sh
```

Проверил список активных задач планировщика:

```bash
sudo crontab -l
```

<img width="1710" height="621" alt="image" src="https://github.com/user-attachments/assets/63c104bd-9d7f-4b5c-b3f5-66b2201bd344" />


---

## Вывод

В ходе выполнения лабораторной работы были настроены базовые механизмы защиты ОС Debian 13 в среде VMware Workstation: активирован межсетевой экран UFW с блокировкой всех входящих соединений, кроме SSH, HTTP и HTTPS, включена автоматическая установка обновлений безопасности и настроена защита службы SSH от перебора паролей с помощью fail2ban. К виртуальной машине подключён дополнительный диск, выполнена его разметка, форматирование в ext4 и автоматическое монтирование в каталог /mnt/storage по UUID через /etc/fstab. Также освоены утилиты анализа дискового пространства: df, du, lsblk, fdisk и реализовано автоматическое журналирование при достижении 80% заполнения диска с помощью bash-скрипта и планировщика cron.
