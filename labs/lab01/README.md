# Лабораторная работа №1. Проектирование адресного пространства

## Цель работы
Собрать топологию фабрики **CLOS (Spine-Leaf)** и спроектировать масштабируемое распределение адресного пространства для Underlay-сети.

## Топология сети

![Схема сети CLOS](spine-leaf-lab1.drawio.png)

## Архитектура и план масштабирования
При проектировании адресного пространства заложена иерархическая модель с возможностью горизонтального масштабирования до уровня Super-Spine и 31 Pod'а внутри суперсети `10.10.0.0/16` для DC1. Следующий ЦОД (DC2) получает суперсеть `10.11.0.0/16`, третий (DC3) — `10.12.0.0/16`, и так далее по второму октету:
* **Pod 0 (`10.10.0.0/22`)** — оставлен в резерве под ядро ЦОДа (уровень Super-Spine и Border Leaf).
* **Pod 1 (`10.10.4.0/22`)** — текущий рабочий сегмент, в рамках которого развёрнута базовая фабрика в составе **2 коммутаторов Spine** и **3 коммутаторов Leaf** (т. к. текущие масштабы сети небольшие).

## Задачи и план работ
- [x] Собрать топологию сети CLOS (Spine-Leaf) согласно схеме (2 Spine, 3 Leaf).
- [x] Спроектировать глобальный IP-план суперсети `10.10.0.0/16` с резервированием под масштабирование DC1.
- [x] Распределить адресное пространство для Underlay-сети внутри **Pod 1 (`10.10.4.0/22`)**.
- [ ] Зафиксировать финальную таблицу адресации и документацию в репозитории.

---

## Глобальный план адресного пространства DC1 (`10.10.0.0/16`)

```text
10.10.0.0/16 ── Инфраструктурная суперсеть DC1 (65 536 адресов)
│
├── 10.10.0.0/17 ── ФАБРИКА VXLAN EVPN (Core + масштабирование до 31 Pod)
│   │
│   ├── 10.10.0.0/22 ── Pod 0: Ядро ЦОДа (Core / Super-Spine / Border) [РЕЗЕРВ]
│   │   ├── 10.10.0.0/26   (/32) ── Super-Spine Loopback0 (32 активных + 32 в резерв)
│   │   ├── 10.10.0.64/26  (/32) ── Border / Service Leaf Loopback0 (64 адреса)
│   │   ├── 10.10.0.128/26 (/32) ── Border Leaf Loopback1 (VTEP) + Anycast BGW VIP
│   │   ├── 10.10.0.192/26       ── Резерв Loopback ядра
│   │   ├── 10.10.1.0/24   (/31) ── P2P-линки: Super-Spine ↔ Border Leaf (128 линков)
│   │   └── 10.10.2.0/23   (/31) ── External Peering (стыки с Firewall, WAN, LB)
│   │
│   ├── 10.10.4.0/22 ── Pod 1: Рабочий под (суммаризируется на Super-Spine) [АКТИВНЫЙ]
│   │   ├── 10.10.4.0/26   (/32) ── Spine Loopback0 (64 адреса)
│   │   ├── 10.10.4.64/26  (/32) ── Leaf Loopback0 (до 64 коммутаторов)
│   │   ├── 10.10.4.128/25 (/32) ── Leaf Loopback1 VTEP (64 индив. + 64 Anycast vPC/MLAG)
│   │   ├── 10.10.5.0/24   (/31) ── P2P-линки: Leaf ↔ Spine (128 линков)
│   │   ├── 10.10.6.0/24   (/31) ── P2P-линки: Spine ↔ Super-Spine (128 линков) [РЕЗЕРВ]
│   │   └── 10.10.7.0/24         ── Резерв пода (под расширение P2P до 256+ линков)
│   │
│   ├── 10.10.8.0/22 ── Pod 2 (идентично Pod 1, шаг +4 в 3-м октете) [РЕЗЕРВ]
│   └── 10.10.12.0/22 .. 10.10.124.0/22 ── Резерв под Pod 3 .. Pod 31 (29 подов)
│
└── 10.10.128.0/17 ── OOB, DCI И СЕРВИСЫ ЦОДа
    │
    ├── 10.10.128.0/19 ── OOB Management (изолированная сеть управления, 32 сети /24)
    │   ├── 10.10.128.0/24 (/24) ── OOB Ядро (Super-Spine, Border, Spine, консоли и т.д.)
    │   ├── 10.10.129.0/24 (/24) ── OOB Стойка 1 (mgmt0, BMC / iLO / iDRAC, PDU)
    │   ├── 10.10.130.0/24 (/24) ── OOB Стойка 2
    │   └── 10.10.131.0/24 .. 10.10.159.0/24 ── Резерв OOB под новые стойки
    │
    ├── 10.10.160.0/20 ── DCI и межплощадочные стыки
    │   ├── 10.10.160.0/22 (/31) ── DCI P2P-линки (оптика / DWDM до DC2, DC3)
    │   ├── 10.10.164.0/22 (/32) ── EVPN Multi-Site (DCI Underlay Loopbacks и транзиты)
    │   └── 10.10.168.0/21       ── Резерв под новые каналы между ЦОДами
    │
    ├── 10.10.176.0/20 ── Внутренние инфра-сервисы ЦОДа (Infra VRF)
    │   ├── 10.10.176.0/24 (/24) ── ZTP / PXE / DHCP (автонастройка свитчей и серверов)
    │   ├── 10.10.177.0/24 (/24) ── Мониторинг и телеметрия (Prometheus, sFlow, Syslog)
    │   ├── 10.10.178.0/24 (/24) ── Контроллеры и базовые сервисы (NDFC/CVP, NTP, Repo)
    │   └── 10.10.179.0/24 .. 10.10.191.0/24 ── Резерв под инфра-сервисы
    │
    └── 10.10.192.0/18 ── Глобальный резерв DC1 (16 384 адреса под любые нужды)
```

---

## Распределение адресного пространства для Pod 1 (`10.10.4.0/22`)

### 1. Пулы подсетей Pod 1

| Назначение | Подсеть | Маска хоста | Статус |
| :--- | :--- | :--- | :--- |
| **Spine Loopback0** | `10.10.4.0/26` | `/32` | Используется (max. 64 адреса) |
| **Leaf Loopback0** | `10.10.4.64/26` | `/32` | Используется (max. до 64 коммутаторов) |
| **Leaf Loopback1 (VTEP)** | `10.10.4.128/25` | `/32` | В резерве (max. 64 индив. + 64 Anycast vPC/MLAG) |
| **P2P-линки: Leaf ↔ Spine** | `10.10.5.0/24` | `/31` | Используется (max. 128 линков) |
| **P2P-линки: Spine ↔ Super-Spine** | `10.10.6.0/24` | `/31` | В резерве (до появления Super-Spine) |
| **Резерв пода** | `10.10.7.0/24` | — | В резерве (под расширение P2P до 256+ линков) |

### 2. Таблица адресации устройств (Pod 1)

| Устройство | Роль | Интерфейс | IP-адрес / Маска | Подключено к |
| :--- | :--- | :--- | :--- | :--- |
| **spine1-pod1-dc1** | Spine | Loopback0 | `10.10.4.1/32` | — |
| **spine1-pod1-dc1** | Spine | Ethernet1 | `10.10.5.0/31` | `leaf1-pod1-dc1` (Ethernet1) |
| **spine1-pod1-dc1** | Spine | Ethernet2 | `10.10.5.2/31` | `leaf2-pod1-dc1` (Ethernet1) |
| **spine1-pod1-dc1** | Spine | Ethernet3 | `10.10.5.4/31` | `leaf3-pod1-dc1` (Ethernet1) |
| **spine2-pod1-dc1** | Spine | Loopback0 | `10.10.4.2/32` | — |
| **spine2-pod1-dc1** | Spine | Ethernet1 | `10.10.5.6/31` | `leaf1-pod1-dc1` (Ethernet2) |
| **spine2-pod1-dc1** | Spine | Ethernet2 | `10.10.5.8/31` | `leaf2-pod1-dc1` (Ethernet2) |
| **spine2-pod1-dc1** | Spine | Ethernet3 | `10.10.5.10/31` | `leaf3-pod1-dc1` (Ethernet2) |
| **leaf1-pod1-dc1** | Leaf | Loopback0 | `10.10.4.65/32` | — |
| **leaf1-pod1-dc1** | Leaf | Ethernet1 | `10.10.5.1/31` | `spine1-pod1-dc1` (Ethernet1) |
| **leaf1-pod1-dc1** | Leaf | Ethernet2 | `10.10.5.7/31` | `spine2-pod1-dc1` (Ethernet1) |
| **leaf2-pod1-dc1** | Leaf | Loopback0 | `10.10.4.66/32` | — |
| **leaf2-pod1-dc1** | Leaf | Ethernet1 | `10.10.5.3/31` | `spine1-pod1-dc1` (Ethernet2) |
| **leaf2-pod1-dc1** | Leaf | Ethernet2 | `10.10.5.9/31` | `spine2-pod1-dc1` (Ethernet2) |
| **leaf3-pod1-dc1** | Leaf | Loopback0 | `10.10.4.67/32` | — |
| **leaf3-pod1-dc1** | Leaf | Ethernet1 | `10.10.5.5/31` | `spine1-pod1-dc1` (Ethernet3) |
| **leaf3-pod1-dc1** | Leaf | Ethernet2 | `10.10.5.11/31` | `spine2-pod1-dc1` (Ethernet3) |

> **Примечание:** Так как в задаче не указаны требования по настройке и адресации конечных серверов (`srv1-pod1-dc1`, `srv2-pod1-dc1`, `srv3-pod1-dc1`), для них временно используется произвольная адресация.

---

## Описание топологии для netlab (`topology.yml`)

<details>
<summary><b>Показать файл topology.yml</b></summary>

```yaml
defaults:
  device: eos

provider: clab

nodes:
  spine1-pod1-dc1:
    loopback.ipv4: 10.10.4.1/32
  spine2-pod1-dc1:
    loopback.ipv4: 10.10.4.2/32
  leaf1-pod1-dc1:
    loopback.ipv4: 10.10.4.65/32
  leaf2-pod1-dc1:
    loopback.ipv4: 10.10.4.66/32
  leaf3-pod1-dc1:
    loopback.ipv4: 10.10.4.67/32

  # Конечные хосты (Linux-контейнеры)
  srv1-pod1-dc1:
    device: linux
  srv2-pod1-dc1:
    device: linux
  srv3-pod1-dc1:
    device: linux

links:
  # Линки от spine1-pod1-dc1
  - interfaces:
      - node: spine1-pod1-dc1
        ifname: Ethernet1
        ipv4: 10.10.5.0/31
      - node: leaf1-pod1-dc1
        ifname: Ethernet1
        ipv4: 10.10.5.1/31

  - interfaces:
      - node: spine1-pod1-dc1
        ifname: Ethernet2
        ipv4: 10.10.5.2/31
      - node: leaf2-pod1-dc1
        ifname: Ethernet1
        ipv4: 10.10.5.3/31

  - interfaces:
      - node: spine1-pod1-dc1
        ifname: Ethernet3
        ipv4: 10.10.5.4/31
      - node: leaf3-pod1-dc1
        ifname: Ethernet1
        ipv4: 10.10.5.5/31

  # Линки от spine2-pod1-dc1
  - interfaces:
      - node: spine2-pod1-dc1
        ifname: Ethernet1
        ipv4: 10.10.5.6/31
      - node: leaf1-pod1-dc1
        ifname: Ethernet2
        ipv4: 10.10.5.7/31

  - interfaces:
      - node: spine2-pod1-dc1
        ifname: Ethernet2
        ipv4: 10.10.5.8/31
      - node: leaf2-pod1-dc1
        ifname: Ethernet2
        ipv4: 10.10.5.9/31

  - interfaces:
      - node: spine2-pod1-dc1
        ifname: Ethernet3
        ipv4: 10.10.5.10/31
      - node: leaf3-pod1-dc1
        ifname: Ethernet2
        ipv4: 10.10.5.11/31

  # Линки от Leaf к серверам (автоматическая /24 адресация из пула netlab)
  - interfaces:
      - node: leaf1-pod1-dc1
        ifname: Ethernet3
      - node: srv1-pod1-dc1
        ifname: eth1

  - interfaces:
      - node: leaf2-pod1-dc1
        ifname: Ethernet3
      - node: srv2-pod1-dc1
        ifname: eth1

  - interfaces:
      - node: leaf3-pod1-dc1
        ifname: Ethernet3
      - node: srv3-pod1-dc1
        ifname: eth1
```

</details>
