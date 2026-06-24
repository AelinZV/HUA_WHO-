# Отчёт по лабораторной работе HCIA Storage

**Студент:** it_hcia_user4 (group 1)  
**Хост:** linux-4  
**Дата выполнения:** 19.06.2025  

---

## Подключение к лабораторному стенду

### VPN (UniVPN)

| Параметр | Значение |
|---|---|
| Gateway Address | 89.175.25.195 |
| Port | 42069 |
| Tunnel Mode | Auto-sensing |
| VPN-логин | it_hcia_user4 |
| Начальный пароль | Huawei@123 |

После первого входа пароль был изменён по требованию Firewall.

### Исходные данные (Таблица 1, user4)

| Параметр | Значение |
|---|---|
| Host name | linux-4 |
| Host IP (SSH) | 10.11.1.208 |
| SSH login / password | root / Huawei@123 |
| Device Manager | https://10.11.1.139:8088 |
| СХД login / password | admin / HCIA@Storage |
| LIF1 | A.IOM4.P0 → 10.11.1.178/24 |
| LIF2 | B.IOM4.P0 → 10.11.1.179/24 |
| Initiator IQN | iqn.1994-05.com.redhat:linux-4 |

**Примечание:** тестовый стенд использует общую подсеть 10.11.1.0/24 для управления (O&M) и сервиса (iSCSI).

---

## Задание 1. Изучение типовой конфигурации СХД

### Цель
Зайти в Device Manager СХД и изучить типовую конфигурацию. Подготовить скриншоты.

### Выполненные действия

1. Подключение к Device Manager по адресу **https://10.11.1.139:8088** (логин `admin`, пароль `HCIA@Storage`).
2. Изучение разделов Device Manager:
   - **System / Overview** — модель и версия СХД (Huawei OceanStor Dorado 6000 V6).
   - **Hardware** — тип и количество установленных дисков.
   - **Ports** — тип и состояние портов (Ethernet, Link Status).
   - **License** — состояние установленных лицензий.
   - **Alarms / Events** — состояние аварийных событий.

### Результат
Типовая конфигурация СХД изучена. Сделаны скриншоты для отчёта:
- модель и версия СХД;
- диски;
- порты;
- лицензии;
- события/алармы.

---

## Задание 2. Настройка связности хоста с СХД, создание LUN и презентация хосту

### 2.1. Подключение к хосту по SSH и настройка iSCSI initiator

#### Проблема с пакетами
На хосте linux-4 отсутствовал интернет и DNS (`/etc/resolv.conf` не было, `yum` не работал). Пакет `iscsi-initiator-utils` из гайда Red Hat на openEuler не подходит — нужен пакет **`open-iscsi`**.

#### Установка пакетов offline (с Windows на хост)

**Шаг 1 — скачивание RPM на Windows (PowerShell):**
```powershell
cd $env:USERPROFILE\Downloads

Invoke-WebRequest -Uri "https://repo.openeuler.org/openEuler-22.03-LTS/OS/x86_64/Packages/open-isns-0.101-1.oe2203.x86_64.rpm" -OutFile "open-isns.rpm"
Invoke-WebRequest -Uri "https://repo.openeuler.org/openEuler-22.03-LTS/OS/x86_64/Packages/open-iscsi-2.1.5-7.oe2203.x86_64.rpm" -OutFile "open-iscsi.rpm"
Invoke-WebRequest -Uri "https://repo.openeuler.org/openEuler-22.03-LTS/OS/x86_64/Packages/multipath-tools-0.8.7-2.oe2203.x86_64.rpm" -OutFile "multipath-tools.rpm"
```

**Шаг 2 — копирование на хост (WSL/bash):**
```bash
cd /mnt/c/Users/MECHREVO/Downloads
scp open-isns.rpm open-iscsi.rpm multipath-tools.rpm root@10.11.1.208:/tmp/
```

**Шаг 3 — установка на linux-4:**
```bash
cd /tmp
rpm -ivh open-isns*.rpm open-iscsi*.rpm multipath-tools*.rpm
systemctl enable --now iscsid
which iscsiadm
```

#### Проверка сетевой связности
```bash
ping -c 3 10.11.1.178   # LIF1 — OK
ping -c 3 10.11.1.179   # LIF2 — OK
ping -c 3 10.11.1.139   # Device Manager — OK
```

#### IQN initiator
```bash
cat /etc/iscsi/initiatorname.iscsi
# InitiatorName=iqn.1994-05.com.redhat:linux-4
```

#### iSCSI discovery и login
```bash
iscsiadm -m discovery -t sendtargets -p 10.11.1.178:3260
iscsiadm -m discovery -t sendtargets -p 10.11.1.179:3260
iscsiadm -m node --login
iscsiadm -m session
```

**Результат login:**
```
Login to [...10.11.1.179...] successful.
Login to [...10.11.1.178...] successful.
tcp: [1] 10.11.1.179:3260 ... (non-flash)
tcp: [2] 10.11.1.178:3260 ... (non-flash)
```

---

### 2.2. Настройка Storage (Device Manager)

#### Logical Ports (LIF)
- **LIF1:** IP 10.11.1.178, порт A.IOM4.P0, протокол iSCSI
- **LIF2:** IP 10.11.1.179, порт B.IOM4.P0, протокол iSCSI

#### Storage Pool
- Использован пул **StoragePool001**

#### LUN
- Создан **LUN001**, ёмкость **1 GB** (10 GB не удалось создать — ошибка «capacity exceeds threshold», недостаточно места в pool)
- vStore: System_vStore

#### Initiator
- **Provisioning → Initiators → Create**
- IQN: `iqn.1994-05.com.redhat:linux-4`
- CHAP: **выключен** (для лабораторной работы не требуется)

#### Host
- **Provisioning → Hosts → Create**
- Name: `linux-4`
- OS: Linux
- IP: 10.11.1.208
- Initiator (вкладка iSCSI): `iqn.1994-05.com.redhat:linux-4`

#### Mapping (презентация LUN хосту)
- LUN001 привязан к хосту linux-4 через mapping (Map to Host / LUN Mapping)

---

### 2.3. Сканирование презентованных LUN на хосте

```bash
for h in /sys/class/scsi_host/host*/scan; do echo "- - -" > $h; done
lsblk
```

**Результат:** появились диски `sda` и `sdb` по 1 GB — два пути к одному LUN.

---

### 2.4. Проверка доступности LUN (Common Configuration Commands)

```bash
iscsiadm -m session
iscsiadm -m session -P 3
lsscsi
lsblk
fdisk -l /dev/dm-2
```

**Результат:**
- 2 активные iSCSI-сессии (через .178 и .179)
- LUN виден как блочное устройство 1 GB
- SCSI devices: `[2:0:0:1] disk HUAWEI XSG1 /dev/sda`, `[3:0:0:1] disk HUAWEI XSG1 /dev/sdb`

---

### 2.5. Проверка Multipathing (OS Native Multipathing)

```bash
systemctl enable --now multipathd
multipath -ll
```

**Результат:**
```
3606000010004050601d7281b00000000 dm-2 HUAWEI,XSG1
size=1.0G features='1 queue_if_no_path' hwhandler='0' wp=rw
`-+- policy='service-time 0' prio=1 status=active
  |- 2:0:0:1 sda 8:0  active ready running
  `- 3:0:0:1 sdb 8:16 active ready running
```

Один LUN доступен через multipath-устройство `/dev/dm-2` с двумя активными путями.

---

## Задание 3. Проверка работы HyperSnap

### 3.1. Создание файловой системы и тестового файла

```bash
mkfs.ext3 /dev/dm-2
mkdir -p /mnt/lun001
mount /dev/dm-2 /mnt/lun001
df -h /mnt/lun001

cd /mnt/lun001
while true; do echo 123 >> testfile.txt; done
# Ctrl+C через 10-20 секунд

ls -lh testfile.txt
wc -l testfile.txt
```

**Результат:**
- Файловая система ext3 создана и смонтирована на `/mnt/lun001`
- `testfile.txt`: **3.4 MB**, **874489** строк, содержимое `123`

---

### 3.2. Создание Snapshot

**Device Manager → LUN Snapshots → Create**

| Параметр | Значение |
|---|---|
| LUN | LUN001 |
| Name | Snap001 |
| Mode | New snapshot |

Snapshot создан успешно.

---

### 3.3. Удаление файла

```bash
rm /mnt/lun001/testfile.txt
ls /mnt/lun001/
# остался только lost+found
```

---

### 3.4. Rollback LUN из Snapshot

```bash
cd /tmp
umount /mnt/lun001
```

**Device Manager → LUN Snapshots → Snap001 → Rollback**

| Параметр | Значение |
|---|---|
| Rollback Object | Source LUN — LUN001 |
| Rollback To | Snap001 |
| Rollback Speed | Medium |

---

### 3.5. Проверка восстановления файла

```bash
mount /dev/dm-2 /mnt/lun001
ls -lh /mnt/lun001/testfile.txt
wc -l /mnt/lun001/testfile.txt
head /mnt/lun001/testfile.txt
```

**Результат:**
- Файл `testfile.txt` **полностью восстановлен**
- Размер: **3.4 MB**
- Строк: **874489**
- Содержимое: `123`

**Вывод:** HyperSnap (snapshot + rollback) работает корректно.

---

## Задание 4. Проверка работы SmartMigration

### 4.1. Фиксация идентификаторов LUN до миграции

```bash
multipath -ll
lsblk
```

**Зафиксированные значения:**

| Параметр | Значение |
|---|---|
| WWID | `3606000010004050601d7281b00000000` |
| Device | `/dev/dm-2` (253:2) |
| Size | 1.0G |
| Vendor/Model | HUAWEI XSG1 |
| Paths | sda + sdb (active) |
| Mount | /mnt/lun001 |

---

### 4.2. Симуляция процесса записи

```bash
cd /mnt/lun001
while true; do echo 123 >> testfile.txt; done
# Ctrl+C
ls -lh /mnt/lun001/testfile.txt
```

**Результат:** файл вырос до **7.3 MB** — запись во время подготовки к миграции имитирована.

---

### 4.3. Создание SmartMigration пары

#### Подготовка
- Создан **LUN002** (1 GB, без mapping на хост) — в итоге не использован как target
- Удалён snapshot **Snap001** (блокировал LUN001 для SmartMigration)

#### Создание задачи SmartMigration

**Device Manager → SmartMigration → Create**

| Шаг | Действие |
|---|---|
| Step 1: Specify Object | Выбран **LUN001** (source) |
| Step 2: Configure Pair | **Automatic**, StoragePool001, prefix MT_LUN004 |
| Step 3: Confirm | OK |

**Созданная пара:**

| Параметр | Значение |
|---|---|
| Source LUN | LUN001 (1.000 GB) |
| Target LUN | MT_LUN0040001 (1.000 GB, создан автоматически) |
| Splitting Mode | Automatic |
| Migration Rate | Medium |

**Результат создания:**
- Creating LUN MT_LUN0040001 — Successful
- Creating SmartMigration task — Successful

---

### 4.4. Split

- Running Status задачи: **Migrated**
- Splitting Mode: **Automatic** — split выполнен автоматически после завершения миграции
- Кнопка Split вручную была недоступна (требует статус Normal; при Automatic split не требуется)

---

### 4.5. Проверка идентификаторов после миграции

```bash
multipath -ll
lsblk
ls -lh /mnt/lun001/testfile.txt
iscsiadm -m session
```

**Сравнение до и после:**

| Параметр | До (4.1) | После (4.5) | Изменился? |
|---|---|---|---|
| WWID | 3606000010004050601d7281b00000000 | 3606000010004050601d7281b00000000 | **Нет** |
| Device | /dev/dm-2 | /dev/dm-2 | **Нет** |
| Paths | sda + sdb active | sda + sdb active | **Нет** |
| Mount | /mnt/lun001 | /mnt/lun001 | **Нет** |
| testfile.txt | 7.3M | 7.3M | **Данные сохранены** |

**Вывод:** SmartMigration выполнена прозрачно для хоста — идентификатор LUN не изменился, данные доступны.

---

## Встреченные трудности и решения

| Проблема | Решение |
|---|---|
| Нет интернета/DNS на linux-4, `yum` не работает | Offline-установка `open-iscsi`, `open-isns`, `multipath-tools` через SCP с Windows |
| В гайде указан `iscsi-initiator-utils` | На openEuler используется пакет `open-iscsi` |
| LUN 10 GB не создаётся | Создан LUN 1 GB — достаточно для лабораторной |
| LUN001 недоступен в SmartMigration wizard | Удалён snapshot Snap001, который блокировал LUN |
| LUN002 не появлялся как target в Manual mode | Использован режим Automatic — создан MT_LUN0040001 |
| `umount: target is busy` | Выполнен `cd /tmp` перед `umount` (shell был в /mnt/lun001) |
| Split недоступен вручную | Automatic splitting mode — split выполнен автоматически при статусе Migrated |

---

## Общий вывод

В ходе лабораторной работы на стенде HCIA Storage (user4, linux-4) выполнены все пункты задания:

1. **Изучена конфигурация** СХД Huawei OceanStor Dorado через Device Manager.
2. **Настроена связность** Linux-хоста с СХД по iSCSI с multipath (2 активных пути через LIF1 и LIF2). LUN001 (1 GB) создан и презентован хосту.
3. **Проверена работа HyperSnap:** создан snapshot, удалён тестовый файл, выполнен rollback — файл восстановлен полностью.
4. **Проверена работа SmartMigration:** данные мигрированы с LUN001 на MT_LUN0040001, при этом WWID LUN для хоста не изменился, доступ к данным сохранён.

Работа подтверждает, что функции защиты данных Huawei OceanStor (HyperSnap и SmartMigration) работают прозрачно для прикладного сервера — без изменения идентификаторов LUN и без прерывания доступа к данным на хосте.

---

## Список ключевых команд (справочно)

```bash
# Сеть
ping -c 3 10.11.1.178
ping -c 3 10.11.1.179
ping -c 3 10.11.1.139

# iSCSI
systemctl enable --now iscsid
cat /etc/iscsi/initiatorname.iscsi
iscsiadm -m discovery -t sendtargets -p 10.11.1.178:3260
iscsiadm -m discovery -t sendtargets -p 10.11.1.179:3260
iscsiadm -m node --login
iscsiadm -m session

# LUN scan
for h in /sys/class/scsi_host/host*/scan; do echo "- - -" > $h; done

# Multipath
systemctl enable --now multipathd
multipath -ll
lsblk
lsscsi

# Файловая система
mkfs.ext3 /dev/dm-2
mkdir -p /mnt/lun001
mount /dev/dm-2 /mnt/lun001
umount /mnt/lun001

# Тестовый файл
cd /mnt/lun001
while true; do echo 123 >> testfile.txt; done
```
