# Лабораторная работа № 1. Установка Debian на виртуальную машину и настройка SSH

ФИО студента: Фрололв Владислав Валентинович

## Цель

Освоить технологию виртуализации на базе **VMware Workstation Pro**, развернуть гостевую операционную систему Debian, сконфигурировать сетевые интерфейсы в режимах NAT и Bridged, выполнить обновдение системных пакетов и обеспечить безопасный удалённый доступ к ВМ посредством протокола SSH с использованием как пароля, так и криптографических ключей.

## Используемые технологии

| Компонент | Версия |
|---|---|
| Виртуальная машина | VMware Workstation Pro |
| Гостевая ОС | Debian 13 Trixie |
| Хост-система | Windows 11 pro 26H2 |

---

## 1. Установка виртуальной машины

### 1.1. Установка VMware Workstation

Установочный файл гипервизора VMware Workstation Pro загружен с ресурса https://www.techpowerup.com/download/vmware-workstation-pro/. Выполнена установка программного обеспечения на хост-систему.

<img width="1002" height="641" alt="chrome_6rvLXaGd4X" src="https://github.com/user-attachments/assets/6d83c0ad-885a-4e81-ad1d-e6924513e614" />

После этого была выполнена установка ВМ на компьютер.

<img width="495" height="392" alt="VMware-Workstation-Full-26H1u1-25688693_aqu6B0uUK6" src="https://github.com/user-attachments/assets/bd0d8258-3f13-48e4-acd4-b722ba9f3eba" />



### 1.2. Создание виртуальной машины

Установочный образ `debian-13.7.0-amd64-netinst.iso` загружен с официального сайта проекта [debian.org](https://debian.org).

<img width="1346" height="872" alt="chrome_hgyJKUSCQh" src="https://github.com/user-attachments/assets/55255494-fc5b-4c73-a016-58cb371b0bfd" />

В мастере создания новой виртуальной машины (**Create a New Virtual Machine**) указан путь к ISO-образу Debian. В качестве гостевой операционной системы выбрана **Debian 13 Trixie х 64-bit**.

<img width="428" height="430" alt="vmware_nNx5ztbAvK" src="https://github.com/user-attachments/assets/25a7fd5f-4fca-4ccd-ae69-d28f84dfe540" />

При настройке виртуальной машины и параметров установки заданы следующие значения:
* сетевое имя хоста (Hostname): `pc1`;
* имя пользователя (Username): `vlados475`;
* заданы пароли для учётной записи пользователя `vlados475` и суперпользователя `root`.

Виртуальному оборудованию выделены следующие ресурсы:
* оперативная память: **8 ГБ**;
* процессор: **8 ЦПУ**;
* жёсткий диск: **200 ГБ**.

<img width="426" height="427" alt="vmware_CfxFA8GH4L" src="https://github.com/user-attachments/assets/b1a24165-e66b-4688-b4ba-3d9edff7a855" />

<img width="428" height="430" alt="vmware_P8TuibXECD" src="https://github.com/user-attachments/assets/838c25b5-39f8-4b3d-8a0d-1ddeec76a284" />


---

## 2. Установка Debian

После запуска виртуальной машины выполнен процесс установки Debian: выбраны, часовой пояс и язык, выполнена разметка диска,выбрано окружение рабочего стола. После перезагрузки загрузился рабочий стол Debian.

<img width="1716" height="920" alt="vmware_6iCSfYCz08" src="https://github.com/user-attachments/assets/87cb2a0a-44a5-4cca-b319-69a4aa3e4e2b" />

Проверка работа системы с помощью браузера Firefox и загрузки сайта.

<img width="1716" height="920" alt="vmware_46CCTT0NtX" src="https://github.com/user-attachments/assets/f5069f67-fc93-4103-8e5f-4c083e14ee4a" />


---

## 3. Настройка сети и обновление системы

### 3.1. Обновление системы

В терминале гостевой ОС выполнены команды обновления списков пакетов и установки актуальных версий программного обеспечения:

```bash
sudo apt-get update
sudo apt-get upgrade -y
```

<img width="1716" height="920" alt="vmware_Nl3aMfe8Zb" src="https://github.com/user-attachments/assets/f3bc3e88-717a-496c-9327-8776ccfbc7b0" />


Команды успешно обратились к репозиториям Debian (`deb.debian.org`, `security.debian.org`) и обновили пакеты без ошибок.


### 3.2. Режимы NAT и Bridged

В параметрах виртуальной машины (**VM -> Settings -> Network Adapter**) были протестированы режимы работы сетевого адаптера **Bridged** и **NAT**. Для основной работы выбран режим **NAT** с активными параметрами *Connected* и *Connect at power on*.

<img width="757" height="734" alt="vmware_k676nupWRR" src="https://github.com/user-attachments/assets/2bde2e11-803f-4ed0-afc2-f0ef07cb7b7b" />

С помощью команды `ip a` определён внутренний IP-адрес виртуальной машины в подсети VMware NAT: на интерфейсе `ens33` получен адрес **`192.168.255.129`**.

```bash
ip a
```
<img width="836" height="255" alt="vmware_KdMEn9lmXz" src="https://github.com/user-attachments/assets/d79c11e3-3dfc-49f8-b46c-c8a2acf5c8bc" />


---

## 4. Настройка SSH

### 4.1. Установка SSH-сервера

Для организации удалённого управления установлен пакет `openssh-server`:

```bash
sudo apt install -y openssh-server
```

<img width="690" height="148" alt="vmware_hBSG8Q4Zgw" src="https://github.com/user-attachments/assets/a6a898f5-4461-4dd5-b935-63a3c75de10d" />

Служба SSH обновлена и не требует новой версии. 

Проверка состояния службы выполнена командой:

```bash
sudo systemctl status ssh
```

<img width="695" height="316" alt="vmware_Lj77T94NIF" src="https://github.com/user-attachments/assets/5dd8fbd5-0b45-46f2-87b7-372808ed91c1" />

Согласно выводу, сервис `ssh.service` находится в статусе `active (running)` и принимает входящие соединения на стандартном порту `22`.



### 4.2. Проброс порта для режима NAT

Так как в режиме NAT виртуальная машина изолирована от прямых входящих подключений извне, в редакторе виртуальных сетей VMware (**Edit -> Virtual Network Editor -> VMnet8 (NAT) -> NAT Settings -> Port Forwarding**) добавлено правило перенаправления портов:

<img width="356" height="224" alt="vmnetcfg_qPtc6yBHV8" src="https://github.com/user-attachments/assets/7f1cc28a-a8f7-4828-8d35-d5fa9f07cbbf" />


Теперь обращение к порту `22` на локальном адресе хоста `127.0.0.1` перенаправляется на порт `22` виртуальной машины `192.168.255.129`.

<img width="494" height="526" alt="vmnetcfg_93mcAc2ZhB" src="https://github.com/user-attachments/assets/30c06052-1ac9-45f8-aa0d-1ff9bddf1163" />

### 4.3. Подключение по паролю и по ключу.

В терминале хост-системы (Windows PowerShell) выполнено подключение к виртуальной машине:

```bash
ssh vlados475@127.0.0.1
```

После подтверждения отпечатка ключа хоста (`yes`) и ввода пароля пользователя `vlados475` осуществлён успешный вход в консоль виртуальной машины `vlados475@pc1:~$`.

<img width="760" height="288" alt="powershell_bhDYDfnnpP" src="https://github.com/user-attachments/assets/1dbab958-97ad-4c55-b698-74d9dabeb54b" />

Для входа без пароля на основном компьютере (Windows PowerShell) сгенерирована пара криптографических ключей Ed25519:

```bash
ssh-keygen -t ed25519
```
Ключ был создан успешно

<img width="971" height="383" alt="powershell_296FC5lanE" src="https://github.com/user-attachments/assets/e9be34f5-5647-4ee0-8201-a346c9258ccd" />

С помощью команды cat был выведен ключ:

```bash
cat C:\Users\Vlad\.ssh\id_ed25519.pub
```

<img width="781" height="28" alt="image" src="https://github.com/user-attachments/assets/0e980cce-133e-4265-884d-fa16f9765ce1" />

Публичный ключ (`C:\Users\Vlad\.ssh\id_ed25519.pub`) был скопирован и добавлен в файл `~/.ssh/authorized_keys` пользователя `vlados475` на виртуальной машине через редактор `nano`, после чего назначены корректные права доступа:

```bash
mkdir -p ~/.ssh
nano ~/.ssh/authorized_keys
```

<img width="595" height="58" alt="vmware_U2SbU3OujO" src="https://github.com/user-attachments/assets/6cb3b0f7-a8ce-4a00-8a46-3485c952723e" />

<img width="1718" height="920" alt="vmware_UUCFV2LUQa" src="https://github.com/user-attachments/assets/90ac15ac-6c27-4eef-bb37-8af8ef3d0f3e" />

С помощью сочетания клавиш Ctrl+O сохраняем изменения и с помощью Ctrl+X выходи из ркдактора

Далее задаем права доступа к системе ВМ: 

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

<img width="476" height="55" alt="vmware_wkj27c2FgH" src="https://github.com/user-attachments/assets/df786461-8efd-4a1f-bbed-29cab2091c21" />


При повторном выполнении команды `ssh vlados475@127.0.0.1` с основного компьютера все подключилось автоматически без нужды ввода пароля:

```bash
ssh vlados475@127.0.0.1
```

<img width="814" height="140" alt="powershell_sOfsj55WcT" src="https://github.com/user-attachments/assets/e12bcc87-365c-42e2-bcee-1356fa9cc2e9" />

---

## Вывод

В ходе лабораторной работы установлен гипервизор **VMware Workstation Pro**, создана виртуальная машина с выделением 8 ГБ ОЗУ, 8 ЦПУ и диска объёмом 200 ГБ. На ВМ установлена ОС Debian 13 Trixie с именем хоста `pc1` и пользователем `vlados475`. Протестированы сетевые режимы NAT и Bridged; для основной работы выбран режим NAT с адресом ВМ `192.168.255.129` и настроен проброс портов в Virtual Network Editor. Выполнено обновление системы (`apt-get update` и `apt-get upgrade`), установлен и запущен SSH-сервер `openssh-server`. Доступ с хост-машины организован двумя способами: по паролю и по криптографическому ключу Ed25519 и настроен беспарольный вход. Цель работы достигнута: освоены технологии виртуализации, настройки сети Linux и безопасного удалённого входа в систему.

