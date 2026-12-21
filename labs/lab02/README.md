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
