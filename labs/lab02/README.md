# Лабораторная работа №2. Построение Underlay сети (OSPF)

## Цель работы
Настройка Underlay сети на основе протокола OSPF.

## Топология сети

![Underlay сеть (OSPF)](spine-leaf-lab2.drawio.png)

## Задачи и план работ
- [x] Настроить OSPF в Underlay сети для IP связанности между всеми сетевыми устройствами (2 Spine, 3 Leaf).
- [x] Зафиксировать в документации - план работы, адресное пространство, схему сети, конфигурацию устройств.
- [x] Проверить наличие IP связанности между устройствами в OSFP домене (таблица соседей, наличие маршрутов)

### Таблица адресации устройств (на основании IP-плана из лабораторной работы №1):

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

> **Примечание:** Так как в задаче не указаны требования по настройке и адресации конечных серверов (`srv1-pod1-dc1`, `srv2-pod1-dc1`, `srv3-pod1-dc1`), для них временно используется произвольная адресация (автоматически создано netlab-tools).

## Файлы конфигурации оборудования

Итоговые конфигурации (`running-config`), собранные с устройств после развёртывания с помощью `netlab collect`, а также файл описания топологии загружены в репозиторий (за основу взята конфигурация, подготовленная для лабораторной работы №1):

* **Конфигурации коммутаторов (`config/`):**
  * [spine1-pod1-dc1.cfg](config/spine1-pod1-dc1.cfg)
  * [spine2-pod1-dc1.cfg](config/spine2-pod1-dc1.cfg)
  * [leaf1-pod1-dc1.cfg](config/leaf1-pod1-dc1.cfg)
  * [leaf2-pod1-dc1.cfg](config/leaf2-pod1-dc1.cfg)
  * [leaf3-pod1-dc1.cfg](config/leaf3-pod1-dc1.cfg)

* **Топология стенда:** [topology.yml](topology.yml)
<details>
<summary><b>Показать файл topology.yml</b></summary>

```yaml
defaults:
  device: eos
  devices:
    eos:
      clab:
        image: ceos:4.33.4M
  ospf:
    area: 0
    passive: True

provider: clab

module: [ ospf ]

nodes:
  spine1-pod1-dc1:
    loopback.ipv4: 10.10.4.1/32
    ospf.router_id: 10.10.4.1
  spine2-pod1-dc1:
    loopback.ipv4: 10.10.4.2/32
    ospf.router_id: 10.10.4.2
  leaf1-pod1-dc1:
    loopback.ipv4: 10.10.4.65/32
    ospf.router_id: 10.10.4.65
  leaf2-pod1-dc1:
    loopback.ipv4: 10.10.4.66/32
    ospf.router_id: 10.10.4.66
  leaf3-pod1-dc1:
    loopback.ipv4: 10.10.4.67/32
    ospf.router_id: 10.10.4.67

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
    ospf.passive: False
    ospf.network_type: point-to-point

  - interfaces:
      - node: spine1-pod1-dc1
        ifname: Ethernet2
        ipv4: 10.10.5.2/31
      - node: leaf2-pod1-dc1
        ifname: Ethernet1
        ipv4: 10.10.5.3/31
    ospf.passive: False
    ospf.network_type: point-to-point

  - interfaces:
      - node: spine1-pod1-dc1
        ifname: Ethernet3
        ipv4: 10.10.5.4/31
      - node: leaf3-pod1-dc1
        ifname: Ethernet1
        ipv4: 10.10.5.5/31
    ospf.passive: False
    ospf.network_type: point-to-point

  # Линки от spine2-pod1-dc1
  - interfaces:
      - node: spine2-pod1-dc1
        ifname: Ethernet1
        ipv4: 10.10.5.6/31
      - node: leaf1-pod1-dc1
        ifname: Ethernet2
        ipv4: 10.10.5.7/31
    ospf.passive: False
    ospf.network_type: point-to-point

  - interfaces:
      - node: spine2-pod1-dc1
        ifname: Ethernet2
        ipv4: 10.10.5.8/31
      - node: leaf2-pod1-dc1
        ifname: Ethernet2
        ipv4: 10.10.5.9/31
    ospf.passive: False
    ospf.network_type: point-to-point

  - interfaces:
      - node: spine2-pod1-dc1
        ifname: Ethernet3
        ipv4: 10.10.5.10/31
      - node: leaf3-pod1-dc1
        ifname: Ethernet2
        ipv4: 10.10.5.11/31
    ospf.passive: False
    ospf.network_type: point-to-point

  # Линки от Leaf к серверам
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
