# Лабораторная работа № 3. Управление пакетами, системными службами и настройка сети в Debian

**Выполнил:** Фролов Владислав Валентинович, группа ИС-25  
**Стенд:** VMware Workstation Pro / Debian 13 (Trixie)  
**Учётная запись:** `zgu1@pc1`

---

## Цель работы

Изучить механизмы управления программным обеспечением через менеджер пакетов APT, освоить базовую автоматизацию администрирования с помощью Bash-скриптов и планировщика `cron`, научиться управлять системными демонами через `systemd`, а также настроить статическую сетевую конфигурацию и провести диагностику соединений.

---

## 1. Администрирование пакетов и репозиториев

### 1.1. Конфигурация источников пакетов (`/etc/apt/sources.list`)

Для ускорения загрузки обновлений и доступа к актуальным веткам ПО конфигурационный файл `/etc/apt/sources.list` был отредактирован в консольном редакторе `nano` (`sudo nano /etc/apt/sources.list`). Помимо стандартных серверов безопасности (`security.debian.org`), в список добавлено российское зеркало **Яндекс** (`mirror.yandex.ru`) для дистрибутива `trixie`.

<img width="1710" height="920" alt="vmware_zkpn4XP5Rz" src="https://github.com/user-attachments/assets/162181bf-ada6-4ac6-afbd-768f04c4e29e" />


После сохранения конфигурации выполнена синхронизация локального индекса пакетов с серверами репозиториев:

```bash
sudo apt update
```

<img width="1710" height="875" alt="vmware_q6NiILazQC" src="https://github.com/user-attachments/assets/93a0db89-3ee4-4f32-947d-b56c69dc7bfd" />


---

### 1.2. Установка базовых утилит и веб-сервера

Для дальнейшей работы с конфигурациями и сетевой диагностикой установлены текстовый редактор `vim`, консольный HTTP-клиент `curl`, набор сетевых утилит `net-tools` и веб-сервер `apache2`. Ключ `-y` использован для автоматического подтверждения установки:

```bash
sudo apt install -y vim curl net-tools apache2
```

<img width="1710" height="920" alt="vmware_pV6Nw5HIVv" src="https://github.com/user-attachments/assets/480eae48-9bcf-4351-b877-14d392e161df" />

<img width="1710" height="920" alt="vmware_ul1UCNkutJ" src="https://github.com/user-attachments/assets/0d2100b9-4bfe-4775-b0d6-21f1cac99508" />

<img width="1700" height="628" alt="vmware_2kuUe3iMCP" src="https://github.com/user-attachments/assets/53e9a919-4d38-40e3-abb1-f7402a0789d9" />


---

### 1.3. Автоматизация установки через Bash-скрипт

Чтобы исключить ручной ввод команд при развёртывании аналогичных виртуальных машин, в домашней директории (`/home/zgu1`) создан каталог `~/scripts` и написан сценарий `setup_env.sh`.

```bash
mkdir -p ~/scripts
nano ~/scripts/setup_env.sh
```

Листинг сценария `~/scripts/setup_env.sh`:

```bash
#!/bin/bash
# Скрипт обновления индексов и развёртывания базового ПО
apt-get update
apt-get install -y vim curl net-tools apache2
```

Скрипту назначены права на исполнение (`chmod +x`), после чего он был запущен с правами суперпользователя (`sudo ~/scripts/setup_env.sh`).

<img width="1710" height="428" alt="vmware_BaY6J7oRme" src="https://github.com/user-attachments/assets/af76450f-a6e4-49c9-8086-97b58f4b417f" />


---

## 2. Управление системными сервисами (`systemd` и `cron`)

### 2.1. Настройка автозапуска демонов

Чтобы веб-сервер `apache2` и служба удалённого доступа `ssh` стартовали автоматически при загрузке операционной системы, созданы соответствующие символические ссылки в `systemd`:

```bash
sudo systemctl enable apache2
sudo systemctl enable ssh
```

<img width="1710" height="173" alt="vmware_wHwlZvnOXF" src="https://github.com/user-attachments/assets/e21f8b91-41ba-48a5-8226-38a0cda5c2f4" />


---

### 2.2. Контроль состояния и управление жизненным циклом Apache

Текущее состояние веб-сервера проверено командой:

```bash
sudo systemctl status apache2
```

<img width="1710" height="406" alt="vmware_23KuV5GOb5" src="https://github.com/user-attachments/assets/076d0c7e-abb4-4a64-9161-c9237bf91f57" />


Далее протестированы остановка, повторный запуск и временное исключение службы из автозагрузки:

```bash
sudo systemctl stop apache2
sudo systemctl start apache2
sudo systemctl disable apache2
```
<img width="1710" height="425" alt="vmware_OxxjfNJXty" src="https://github.com/user-attachments/assets/4f800807-e382-4e34-b20c-e0453e0a8a8b" />


<img width="1710" height="450" alt="vmware_QVzC1aCsWs" src="https://github.com/user-attachments/assets/a53e2f7a-9767-441f-9ccd-8e22fc259ae0" />


<img width="1710" height="492" alt="vmware_Dmd0vjoyGy" src="https://github.com/user-attachments/assets/91253fa5-3b44-4c0d-af22-f45a371982b4" />


**Анализ изменений в выводе `systemctl status`:**

* **После `stop`:** поле `Active` переходит в состояние `inactive (dead)`, основной процесс (`Main PID`) завершается с кодом `0/SUCCESS`, а выделенная оперативная память освобождается.
* **После `start`:** параметр `Active` снова принимает значение `active (running)`, система выделяет новый идентификатор `Main PID` и порождает дочерние рабочие процессы в секции `CGroup`.
* **После `disable`:** служба продолжает работать в текущей сессии (`active (running)`), однако в строке `Loaded` статус меняется с `enabled` на `disabled` — при следующей перезагрузке ВМ веб-сервер не запустится.

*(После фиксации результатов автозапуск веб-сервера был возвращён командой `sudo systemctl enable apache2`).*

---

### 2.3. Планирование периодических задач (`cron`)

Для профилактического перезапуска веб-сервера открыт планировщик задач суперпользователя:

```bash
sudo crontab -e
```

В конфигурацию добавлено правило, выполняющее перезапуск службы `apache2` ежедневно в **04:15**:

```cron
15 4 * * * /usr/bin/systemctl restart apache2
```

<img width="1710" height="920" alt="vmware_bJMEEEu0GY" src="https://github.com/user-attachments/assets/fde59143-1421-41bf-b89b-fdf27c485099" />


---

## 3. Конфигурация сетевого интерфейса

### 3.1. Перевод интерфейса на статическую адресацию

Перед внесением изменений проанализированы текущие сетевые параметры: интерфейс `ens33` (сетевой адаптер VMware в режиме NAT) получал динамический IP-адрес `192.168.255.129/24` через DHCP, а шлюзом по умолчанию выступал узел `192.168.255.2`.

<img width="1710" height="425" alt="vmware_zALy2MIeka" src="https://github.com/user-attachments/assets/e759a5db-b26e-472a-9f82-5af98dc07135" />


Для закрепления постоянного адреса за сервером отредактирован файл `/etc/network/interfaces` (`sudo nano /etc/network/interfaces`). Интерфейсу `ens33` назначен статический адрес **`192.168.255.150`**:

```text
auto ens33
iface ens33 inet static
    address 192.168.255.150
    netmask 255.255.255.0
    gateway 192.168.255.2
    dns-nameservers 8.8.8.8 1.1.1.1
```

<img width="1710" height="920" alt="vmware_KLd0weSYcX" src="https://github.com/user-attachments/assets/558405e1-4711-465f-b6cf-37d93dcb127e" />


**Назначение использованных директив:**

* `auto ens33` — автоматическая активация сетевого интерфейса при старте системы;
* `iface ens33 inet static` — перевод интерфейса в режим статической IPv4-конфигурации;
* `address` и `netmask` — фиксированный IP-адрес хоста и маска подсети;
* `gateway` — IP-адрес шлюза VMware NAT для выхода во внешние сети;
* `dns-nameservers` — адреса публичных DNS-серверов для разрешения доменных имён.

Для применения новой конфигурации выполнена перезагрузка сетевой подсистемы:

```bash
sudo systemctl restart networking
```

*(Примечание: при смене IP-адреса ВМ в правиле Port Forwarding настроек VMware NAT также обновлён адрес назначения на `192.168.255.150`).*

---

### 3.2. Верификация сетевых настроек

1. **Проверка параметров интерфейса (`ifconfig`):** подтверждает присвоение адреса `192.168.255.150` и маски `255.255.255.0` адаптеру `ens33`.

```bash
sudo ifconfig ens33
```

<img width="1710" height="241" alt="vmware_jNYu4YzIym" src="https://github.com/user-attachments/assets/d2238207-4e77-4dcc-8303-18f66da3078b" />


2. **Проверка таблицы маршрутизации (`ip r`):** подтверждает наличие маршрута по умолчанию (`default via 192.168.255.2`).

```bash
ip r
```

<img width="1710" height="114" alt="vmware_FB2dmO3HvD" src="https://github.com/user-attachments/assets/cd11c756-0e1f-4816-be97-ca9eb3521925" />


3. **Проверка внешней связности (`ping`):** отправка 4 контрольных ICMP-пакетов до узла `8.8.8.8` прошла без потерь (`0% packet loss`).

```bash
ping -c 4 8.8.8.8
```

<img width="1710" height="261" alt="vmware_jJyKGowA9p" src="https://github.com/user-attachments/assets/e0c0ca95-6392-4b86-89ef-38e44c856cda" />


---

## 4. Диагностика сетевых проблем

### 4.1. Смысл команд и примеры использования

| Команда | Назначение | Популярные ключи и примеры использования |
|---|---|---|
| `traceroute` | Отслеживает полный маршрут пакетов до целевого узла через промежуточные маршрутизаторы и замеряет время отклика на каждом участке (помогает локализовать обрыв или задержку). | • `traceroute 8.8.8.8` — стандартная трассировка до узла;<br>• `traceroute -n 8.8.8.8` — вывод только IP-адресов без DNS-запросов (быстрее);<br>• `traceroute -I ya.ru` — трассировка через ICMP вместо UDP. |
| `netstat` | Классическая утилита из набора `net-tools` для просмотра активных сетевых соединений, открытых портов и прослушивающих служб. | • `sudo netstat -tulnp` — прослушиваемые TCP/UDP-порты с указанием PID и имени процесса;<br>• `netstat -ant` — все текущие TCP-сессии и их статусы (`LISTEN`, `ESTABLISHED`);<br>• `netstat -r` — вывод таблицы маршрутизации. |
| `ss` | Современная и быстрая замена `netstat`, считывающая статистику сетевых сокетов напрямую из пространства ядра Linux (через `netlink`). | • `ss -tuln` — открытые TCP и UDP сокеты в числовом формате;<br>• `ss -tp` — установленные TCP-соединения с привязкой к программам;<br>• `ss -s` — общая сводная статистика по всем сокетам. |

---

### 4.2. Результаты выполнения команд

#### 1) Трассировка маршрута (`traceroute 8.8.8.8`)
*(На скриншоте зафиксирован первый узел — шлюз VMware NAT `192.168.255.2`; последующие хопы отображаются как `* * *` из-за фильтрации транзитных ICMP-ответов виртуальным маршрутизатором NAT).*

```bash
traceroute 8.8.8.8
```

<img width="1710" height="725" alt="vmware_d3EcYs7O4Z" src="https://github.com/user-attachments/assets/00c329c0-74a5-43b7-99eb-e498fbd94a19" />


#### 2) Мониторинг портов и служб (`sudo netstat -tulnp`)
*(В выводе отображаются службы, ожидающие входящих подключений: `sshd` на порту `22` и веб-сервер `apache2` на порту `80`).*

```bash
sudo netstat -tulnp
```

<img width="1710" height="430" alt="vmware_xvbkIuz6i8" src="https://github.com/user-attachments/assets/2c73a4c4-4e95-434b-af2f-11178a3bfba0" />


#### 3) Анализ сетевых сокетов (`ss -tuln`)

```bash
ss -tuln
```

<img width="1710" height="405" alt="vmware_onpTvooj2X" src="https://github.com/user-attachments/assets/7dff8ced-5501-47ce-9164-7cdd866f2c46" />



## Вывод

В ходе лабораторной работы освоены базовые задачи системного администрирования в ОС Debian 13 Trixie: настроены локальные зеркала репозиториев в `/etc/apt/sources.list`, выполнена ручная и автоматизированная (через скрипт `setup_env.sh`) установка пакетов `vim`, `curl`, `net-tools` и `apache2`. Изучено управление жизненным циклом сервисов через `systemctl` и настроено расписание перезапуска веб-сервера в `cron`. Интерфейс `ens33` переведён на статический адрес `192.168.255.150`, а работоспособность сети и активные сокеты подтверждены утилитами `ifconfig`, `ip`, `ping`, `traceroute`, `netstat` и `ss`.

