# Лабораторная работа № 5. Настройка сетевых служб и мониторинг системы в Debian

**Выполнил:** Фролов Владтслав ИС-25
**ОС:** Debian GNU/Linux 13 (Trixie)  
**Гипервизор:** VMware Workstation  

## Цель работы

Изучить настройку локальной сети между двумя виртуальными машинами, организацию удалённого доступа по протоколу SSH и фильтрацию трафика с помощью UFW, развёртывание сетевых служб (веб-сервер Nginx, сетевая файловая система NFS, файловый сервер Samba), а также мониторинг сетевой активности (`tcpdump`) и ресурсов системы (`top`, `ab`).

## Параметры стенда

* **Сервер (`pc1`):** пользователь `zgu1`, интерфейс `ens33`, IP `192.168.255.150/24`
* **Клиент (`pc2`):** пользователь `zgu2`, интерфейс `ens33`, IP `192.168.255.132/24`

---

## Задание 1. Настройка сети, SSH и файервола для двух виртуальных машин

### 1.1. Настройка сети и проверка IP-адресов
В параметрах VMware обеим виртуальным машинам выставлен единый режим подключения (**NAT**), что объединяет их в общую подсеть `192.168.255.0` и даёт доступ в интернет.

<img width="603" height="529" alt="vmnetcfg_eIjaLGDHXM" src="https://github.com/user-attachments/assets/3c1165bf-15f4-40d7-830b-30d75e186821" />


Проверка сетевых интерфейсов и назначенных IP-адресов на обеих машинах выполнена командой `ip a`:

```bash
ip a
```

На интерфейсе `ens33` сервер `pc1` получил адрес `192.168.255.150/24`, а клиент `pc2` — `192.168.255.132/24`.

Сетевой интерфейс и IP-адрес сервера `pc1`**

<img width="926" height="269" alt="vmware_02nlyK5nxa" src="https://github.com/user-attachments/assets/2ffc47dc-a2fd-4539-a3c1-17c6e844ed22" />

 Сетевой интерфейс и IP-адрес клиента `pc2`**

<img width="951" height="424" alt="image" src="https://github.com/user-attachments/assets/bb20c694-a8ce-48ea-a2bc-c2e9f751f302" />



---

### 1.2. Проверка сетевой связности (`ping`)
Доступность машин друг для друга проверена утилитой `ping` (флаг `-c 4` ограничивает серию четырьмя ICMP-пакетами):

```bash
# С клиента pc2 до сервера pc1:
ping -c 4 192.168.255.150

# С сервера pc1 до клиента pc2:
ping -c 4 192.168.255.132
```

Потери пакетов в обоих направлениях составили `0% packet loss`, время отклика — менее 1 мс.

<img width="922" height="186" alt="vmware_Tr2FIWJPUR" src="https://github.com/user-attachments/assets/53a8c50b-0648-492b-806c-fad44110f1c8" />

<img width="643" height="186" alt="vmware_ggQcbuyCKF" src="https://github.com/user-attachments/assets/f311c93a-c784-4195-a389-6a8b4e1e2cab" />


---

### 1.3. Настройка и проверка удалённого доступа по SSH
На обеих виртуальных машинах установлен и запущен SSH-сервер `openssh-server` (порт `22/TCP`):

```bash
sudo apt update && sudo apt install -y openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh --no-pager
```



С клиентской машины `pc2` выполнено подключение к серверу `pc1` под пользователем `zgu1`:

```bash
ssh zgu1@192.168.255.150
```

После подтверждения ключа хоста (`yes`) и ввода пароля приглашение командной строки сменилось на `zgu1@pc1:~$`. Для возврата на `pc2` выполнена команда `exit`.


<img width="951" height="406" alt="image" src="https://github.com/user-attachments/assets/ca6c0a08-afa9-40bc-8554-21b662a2533f" />


---

### 1.4. Настройка межсетевого экрана UFW (дополнительное задание)
Для защиты машин настроен файервол **UFW**: входящий трафик заблокирован по умолчанию `deny incoming`, исходящий разрешён `allow outgoing`. До включения экрана открыты порт SSH `22/TCP` и доверенная подсеть `192.168.255.0/24`:

```bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow from 192.168.255.0/24
sudo ufw --force enable
sudo ufw status verbose
```

Проверка `ufw status verbose` подтверждает активный статус защиты (`Status: active`) и корректную работу `ssh`.

На госте

<img width="961" height="996" alt="vmware_8g69otpmwn" src="https://github.com/user-attachments/assets/831053a6-3ff1-4955-a7ba-8614d5c0b6d0" />

<img width="966" height="162" alt="vmware_Azn2YbZKm2" src="https://github.com/user-attachments/assets/a78e4b64-9c79-43f9-ae3b-1f516afa19b6" />

На сервере

<img width="962" height="693" alt="vmware_XhG5tjUGAD" src="https://github.com/user-attachments/assets/d9f0b320-b6d7-4f70-ad2c-b4d03ebab1a2" />


