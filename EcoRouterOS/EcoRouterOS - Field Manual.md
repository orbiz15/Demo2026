# EcoRouterOS - Field Manual

**Модуль 1. Настройка сетевой инфраструктуры** · демоэкзамен 09.02.06 (DE26, комплект 09.02.06-1-2026 Том 1)  
**Что это:** быстрый справочник по EcoRouterOS для маршрутизаторов **HQ-RTR** и **BR-RTR**: вспомнить синтаксис, собрать конфигурацию, проверить состояние и найти ошибку.  
**Источник:** страницы модуля 1 EduNet (id 937–947), гостевой доступ: <https://edunet.au-team.ru/mod/page/view.php?id=937>.  
**Объяснение «на пальцах»:** [EcoRouterOS - Простыми словами](EcoRouterOS%20-%20Простыми%20словами.md) — зачем нужны port, service-instance, interface, VLAN, NAT, DHCP и как пакет проходит по сети.  
**Границы:** включены только задания/части заданий модуля 1, где используется EcoRouterOS. Синтаксис и имена интерфейсов сохранены как в примерах методички. Адреса, VLAN и пулы — стенд из методички; для другого варианта подставляйте свои значения.

---

## Содержание

- [0. Экспресс-шпаргалка: 30 секунд до ответа](#quick)
- [1. Задания модуля 1, связанные с EcoRouterOS](#tasks)
- [2. Топология, адресация и карта привязок](#topology)
- [3. Карта команд: иерархия режимов и объектов](#command-map)
- [4. Справочник команд](#reference)
- [5. Готовые сценарии](#scenarios)
- [6. Решение проблем: симптом → причина → диагностика → решение](#troubleshooting)
- [7. Шпаргалки: последовательности для типовых задач](#cheatsheets)
- [8. Диагностика: состояние, конфигурация, поиск ошибок](#diagnostics)
- [9. Что не входит в EcoRouterOS](#out-of-scope)
- [10. Источники и скриншоты](#sources)

---

<a id="quick"></a>
## 0. Экспресс-шпаргалка: 30 секунд до ответа

```text
1. Вход и режимы:     enable  →  configure terminal  →  exit  →  write memory
2. Порты:             show port brief                 (te0 — ISP, te1 — LAN/trunk)
3. IP живёт на interface, НЕ на port:
   interface vl100 → ip address 192.168.100.1/27
   port te1 → service-instance te1/vl100 → encapsulation dot1q 100 exact
            → rewrite pop 1 → connect ip interface vl100
4. Untagged-порт:     encapsulation untagged → connect ip interface isp
5. Проверка L3:       show ip interface brief         (Status должен быть up)
6. Сохранение:        write memory                    (после каждого этапа!)
```

| Если нужно… | Ключевые команды |
|---|---|
| Имя + домен | `hostname hq-rtr` · `ip domain-name au-team.irpo` |
| VLAN 100/200/999 на HQ-RTR | `interface vl100/vl200/vl999` + `ip address` → `port te1` → 3× `service-instance` с `encapsulation dot1q <VID> exact` + `rewrite pop 1` + `connect ip interface vl<VID>` |
| WAN на HQ-RTR / BR-RTR | `interface isp` + `ip address 172.16.1.2/28` / `172.16.2.2/28` → `port te0` → `service-instance te0/isp` → `encapsulation untagged` → `connect ip interface isp` |
| Шлюз по умолчанию | `ip route 0.0.0.0/0 172.16.1.1` (HQ-RTR) · `ip route 0.0.0.0/0 172.16.2.1` (BR-RTR) |
| GRE-туннель | `interface tunnel.0` → `ip address 10.10.10.1/30` → `ip tunnel 172.16.1.2 172.16.2.2 mode gre` (на BR — зеркально) |
| OSPFv2 + пароль | `router ospf 1` → `ospf router-id` → `passive-interface default` → `no passive-interface tunnel.0` → `network … area 0` → на `tunnel.0`: `ip ospf authentication message-digest` + `ip ospf message-digest-key 1 md5 P@ssw0rd` |
| NAT (PAT) в ISP | на LAN — `ip nat inside`, на `isp` — `ip nat outside`; `ip nat pool …`; `ip nat source dynamic inside-to-outside pool … overload interface isp` |
| DHCP для HQ-CLI | `ip pool VLAN200 192.168.200.2-192.168.200.254` → `dhcp-server 1` → `pool VLAN200 1` → `mask 24` / `gateway` / `dns` / `domain-name` → на `vl200`: `dhcp-server 1` |
| Часовой пояс | `ntp timezone utc+3` → `show ntp timezone` |
| Диагностика | `show ip interface brief` · `show ip route` · `show interface tunnel.0` · `show ip ospf neighbor` · `show ip nat translations` · `show dhcp-server clients vl200` |

> **Главное правило EcoRouterOS:** сначала создаём логический `interface` с IP, затем в `port` создаём `service-instance`, описываем инкапсуляцию и командой `connect ip interface` связываем его с логическим интерфейсом. Без `service-instance` интерфейс с IP будет в статусе **down**.

---

<a id="tasks"></a>
## 1. Задания модуля 1, связанные с EcoRouterOS

В модуле 1 одиннадцать заданий. EcoRouterOS используется в **восьми** из них: № 1, 2, 4, 6, 7, 8, 9, 11. Задания № 3, 5, 10 полностью относятся к Linux-хостам и в этот справочник не входят.

| № | Задание модуля 1 | Связь с EcoRouterOS | Что настраиваем на EcoRouterOS | Раздел |
|---:|---|---|---|---|
| 1 | Произведите базовую настройку устройств | Да: HQ-RTR, BR-RTR | `hostname` + `ip domain-name`, IPv4 на VLAN-интерфейсах и WAN/LAN, `service-instance` на `te1`/`te0`, проверка `show ip interface brief`, сохранение | [5.1](#sc-base-hq), [5.2](#sc-base-br) |
| 2 | Настройте доступ к сети Интернет на маршрутизаторе ISP | Частично: HQ-RTR, BR-RTR; сам ISP — Linux/JeOS | на роутерах: `interface isp` с адресом 172.16.1.2/28 и 172.16.2.2/28, `ip route 0.0.0.0/0`, `te0/isp` untagged; на ISP — Linux NAT/forwarding (вне EcoRouterOS) | [5.4](#sc-wan) |
| 4 | Настройте коммутацию в сегменте HQ (VLAN 100, 200, 999) | Частично: HQ-RTR + гипервизор | один адаптер `te1`: три `service-instance` с `dot1q … exact` + `rewrite pop 1`; L3-интерфейсы `vl100`, `vl200`, `vl999`; на гипервизоре — VLAN-aware bridge и VLAN-теги на ВМ | [5.3](#sc-vlan) |
| 6 | IP-туннель между HQ-RTR и BR-RTR | Да: HQ-RTR, BR-RTR | GRE `tunnel.0`, адреса 10.10.10.1/30 и 10.10.10.2/30, source/destination — публичные адреса ISP-интерфейсов | [5.5](#sc-gre) |
| 7 | Динамическая маршрутизация на HQ-RTR и BR-RTR | Да: HQ-RTR, BR-RTR | OSPFv2 процесс 1, area 0, `passive-interface default` + `no passive-interface tunnel.0`, объявление сетей, MD5-аутентификация key 1 | [5.6](#sc-ospf) |
| 8 | Динамическая трансляция адресов (NAT) на HQ-RTR и BR-RTR | Да: HQ-RTR, BR-RTR | `ip nat inside` на LAN-интерфейсах, `ip nat outside` на `isp`, пулы и правила `ip nat source dynamic … overload interface isp` | [5.7](#sc-nat) |
| 9 | DHCP для сети в сторону HQ-CLI | Да: HQ-RTR (сервер), HQ-CLI (клиент) | `ip pool VLAN200`, `dhcp-server 1`, параметры пула, привязка `dhcp-server 1` к `interface vl200`; исключение адреса роутера | [5.8](#sc-dhcp) |
| 11 | Настройте часовой пояс на всех устройствах | Частично: HQ-RTR, BR-RTR | `ntp timezone utc+3`, проверка `show ntp timezone`; на Linux-хостах — `timedatectl` (вне EcoRouterOS) | [5.9](#sc-time) |

### Требования заданий по EcoRouterOS (сжато)

- **№ 1.** Имена устройств по топологии (FQDN; на роутерах — `hostname` + `ip domain-name`), IPv4 из приватных диапазонов RFC1918. VLAN 100 — не более 32 адресов (в примере `/27`), VLAN 200 — не менее 16 (в примере `/24`), VLAN 999 — не более 8 (в примере `/29`), сеть BR-SRV — не более 16 (в примере `/28`). Сведения об адресах — в таблицу/отчёт.
- **№ 2.** Интерфейс ISP к магистральному провайдеру получает адрес по DHCP; интерфейсы ISP к HQ-RTR и BR-RTR — 172.16.1.1/28 и 172.16.2.1/28; на ISP — динамическая трансляция для доступа HQ-RTR и BR-RTR в Интернет. Со стороны EcoRouterOS: `isp` 172.16.1.2/28 и 172.16.2.2/28, маршрут по умолчанию, `te0/isp`.
- **№ 4.** HQ-SRV — VLAN 100, HQ-CLI — VLAN 200, управление — VLAN 999; на HQ-RTR маршрутизация всех VLAN через **один** сетевой адаптер/порт (router-on-a-stick через `te1`).
- **№ 6.** Туннель GRE или IP-in-IP (в методичке — GRE). Сведения о туннеле — в отчёт.
- **№ 7.** Link-state протокол (в методичке — OSPFv2), **только на интерфейсах IP-туннеля**; маршрутизаторы делятся маршрутами только друг с другом; обязательна парольная защита протокола. Сведения — в отчёт.
- **№ 8.** Динамическая трансляция адресов для обоих офисов в сторону ISP; все устройства офисов должны иметь доступ в Интернет.
- **№ 9.** Сервер DHCP — HQ-RTR; клиент — HQ-CLI; исключить адрес маршрутизатора; шлюз по умолчанию — адрес HQ-RTR; DNS-сервер для HQ-CLI — адрес HQ-SRV; DNS-суффикс — `au-team.irpo`. Сведения — в отчёт.
- **№ 11.** Часовой пояс на всех устройствах по месту проведения экзамена (в примере — Москва: на роутерах `utc+3`, на Linux `Europe/Moscow`).

---

<a id="topology"></a>
## 2. Топология, адресация и карта привязок

![Схема сети модуля 1: EcoRouterOS HQ-RTR и BR-RTR](images/00_topology_module1.png)

### 2.1. Адресация EcoRouterOS и логические интерфейсы

| Устройство | Логический интерфейс / порт | VLAN | IP-адрес | Шлюз / пир | Назначение и сервисы |
|---|---|---|---:|---|---|
| **HQ-RTR** | `isp` ← `te0` (`te0/isp`) | untagged | `172.16.1.2/28` | шлюз `172.16.1.1` | WAN в сторону ISP, `ip nat outside`, source GRE-туннеля |
| **HQ-RTR** | `vl100` ← `te1` (`te1/vl100`) | 100 | `192.168.100.1/27` | — | LAN HQ-SRV, `ip nat inside`, OSPF |
| **HQ-RTR** | `vl200` ← `te1` (`te1/vl200`) | 200 | `192.168.200.1/24` | — | LAN HQ-CLI, `ip nat inside`, OSPF, DHCP-сервер |
| **HQ-RTR** | `vl999` ← `te1` (`te1/vl999`) | 999 | `192.168.99.1/29` | — | сеть управления, `ip nat inside`, OSPF |
| **HQ-RTR** | `tunnel.0` | — | `10.10.10.1/30` | пир `10.10.10.2` | GRE, OSPF area 0, router-id `10.10.10.1` |
| **BR-RTR** | `isp` ← `te0` (`te0/isp`) | untagged | `172.16.2.2/28` | шлюз `172.16.2.1` | WAN в сторону ISP, `ip nat outside`, source GRE-туннеля |
| **BR-RTR** | `int1` ← `te1` (`te1/int1`) | untagged | `192.168.0.1/28` | — | LAN BR-SRV, `ip nat inside`, OSPF |
| **BR-RTR** | `tunnel.0` | — | `10.10.10.2/30` | пир `10.10.10.1` | GRE, OSPF area 0, router-id `10.10.10.2` |

### 2.2. Конечные хосты и ISP (контекст для проверки)

| Устройство | Адрес | Шлюз | Примечание |
|---|---|---|---|
| ISP (Linux/JeOS) | `172.16.1.1/28` (к HQ-RTR), `172.16.2.1/28` (к BR-RTR) | DHCP от магистрального провайдера на внешнем интерфейсе | NAT + `ip_forward`; не EcoRouterOS |
| HQ-SRV | `192.168.100.2/27` | `192.168.100.1` | VLAN 100; DNS-сервер `au-team.irpo` |
| HQ-CLI | `192.168.200.2/24` (по DHCP) | `192.168.200.1` | VLAN 200; DNS `192.168.100.2`; суффикс `au-team.irpo` |
| BR-SRV | `192.168.0.2/28` | `192.168.0.1` | без тега (untagged), порт `te1` → `int1` |

### 2.3. Карта `port → service-instance → interface`

| Роутер | Порт | Service-instance | Инкапсуляция | Связка | Логический интерфейс |
|---|---|---|---|---|---|
| HQ-RTR | `te1` | `te1/vl100` | `encapsulation dot1q 100 exact` + `rewrite pop 1` | `connect ip interface vl100` | `interface vl100` |
| HQ-RTR | `te1` | `te1/vl200` | `encapsulation dot1q 200 exact` + `rewrite pop 1` | `connect ip interface vl200` | `interface vl200` |
| HQ-RTR | `te1` | `te1/vl999` | `encapsulation dot1q 999 exact` + `rewrite pop 1` | `connect ip interface vl999` | `interface vl999` |
| HQ-RTR | `te0` | `te0/isp` | `encapsulation untagged` | `connect ip interface isp` | `interface isp` |
| BR-RTR | `te1` | `te1/int1` | `encapsulation untagged` | `connect ip interface int1` | `interface int1` |
| BR-RTR | `te0` | `te0/isp` | `encapsulation untagged` | `connect ip interface isp` | `interface isp` |

### 2.4. Сервисные параметры (из примеров модуля 1)

| Сервис | HQ-RTR | BR-RTR |
|---|---|---|
| Шлюз по умолчанию | `ip route 0.0.0.0/0 172.16.1.1` | `ip route 0.0.0.0/0 172.16.2.1` |
| GRE-туннель | `ip tunnel 172.16.1.2 172.16.2.2 mode gre` | `ip tunnel 172.16.2.2 172.16.1.2 mode gre` |
| OSPF router-id | `10.10.10.1` | `10.10.10.2` |
| OSPF сети (area 0) | `10.10.10.0/30`, `192.168.100.0/27`, `192.168.200.0/24`, `192.168.99.0/29` | `10.10.10.0/30`, `192.168.0.0/28` |
| OSPF пароль | key `1`, md5 `P@ssw0rd` | key `1`, md5 `P@ssw0rd` |
| NAT inside | `vl100`, `vl200`, `vl999` | `int1` |
| NAT outside | `isp` | `isp` |
| NAT pool | `VLAN100 192.168.100.1-192.168.100.30` · `VLAN200 192.168.200.1-192.168.200.254` · `VLAN999 192.168.99.1-192.168.99.6` | `BR-Net 192.168.0.1-192.168.0.14` |
| NAT rule | `ip nat source dynamic inside-to-outside pool VLAN100 overload interface isp` (и аналогично VLAN200, VLAN999) | `ip nat source dynamic inside-to-outside pool BR-Net overload interface isp` |
| DHCP-сервер | `ip pool VLAN200 192.168.200.2-192.168.200.254`; `dhcp-server 1`; `pool VLAN200 1`; `mask 24`; `gateway 192.168.200.1`; `dns 192.168.100.2`; `domain-name au-team.irpo`; на `vl200` — `dhcp-server 1` | — |
| Часовой пояс | `ntp timezone utc+3` | `ntp timezone utc+3` |

> **Не перепутайте:** NAT-пул `VLAN200` (`ip nat pool VLAN200 …`) и DHCP-пул `VLAN200` (`ip pool VLAN200 …`) — это разные объекты с разными командами.

---

<a id="command-map"></a>
## 3. Карта команд: иерархия режимов и объектов

![EcoRouterOS: port → service-instance → interface](images/01_port_service_instance_interface.png)

### 3.1. Иерархия режимов CLI

```text
ecorouter>                            пользовательский режим (user EXEC)
   │  enable
   ▼
hq-rtr#                               привилегированный режим (privileged EXEC)
   │  configure terminal   (сокр. conf t)
   ▼
hq-rtr(config)#                       глобальная конфигурация
   │
   ├── hostname hq-rtr
   ├── ip domain-name au-team.irpo
   ├── ip route 0.0.0.0/0 172.16.1.1
   ├── ip nat pool …
   ├── ip pool …
   ├── ntp timezone utc+3
   │
   ├── interface vl100 | vl200 | vl999 | isp | int1
   │      └── hq-rtr(config-if)#            ip address, ip nat inside/outside,
   │                                        dhcp-server 1
   │
   ├── interface tunnel.0
   │      └── hq-rtr(config-if-tunnel)#     ip address, ip tunnel … mode gre,
   │                                        ip ospf authentication …
   │
   ├── port te0 | te1
   │      └── hq-rtr(config-port)#          service-instance …
   │             └── hq-rtr(config-service-instance)#
   │                                        encapsulation dot1q … exact
   │                                        encapsulation untagged
   │                                        rewrite pop 1
   │                                        connect ip interface …
   │
   ├── router ospf 1
   │      └── hq-rtr(config-router)#        router-id, passive-interface,
   │                                        network … area 0
   │
   └── dhcp-server 1
          └── hq-rtr(config-dhcp-server)#   pool VLAN200 1
                 └── hq-rtr(config-dhcp-server-pool)#
                                            mask / gateway / dns / domain-name
```

### 3.2. Режимы: где выполняется команда

| Режим | Приглашение | Как войти | Типовые команды |
|---|---|---|---|
| User EXEC | `ecorouter>` | после подключения | `enable` |
| Privileged EXEC | `hq-rtr#` | `enable` | `show …`, `configure terminal`, `write memory`, `ping …` |
| Global config | `hq-rtr(config)#` | `configure terminal` | `hostname`, `ip domain-name`, `interface`, `port`, `ip route`, `router ospf`, `ip nat …`, `ip pool`, `dhcp-server`, `ntp timezone` |
| Interface config | `hq-rtr(config-if)#` | `interface <NAME>` | `description`, `ip address`, `ip nat inside/outside`, `dhcp-server 1` |
| Tunnel interface | `hq-rtr(config-if-tunnel)#` | `interface tunnel.0` | `description`, `ip address`, `ip tunnel … mode gre`, `ip ospf authentication …`, `ip ospf message-digest-key …` |
| Port config | `hq-rtr(config-port)#` | `port te0` / `port te1` | `service-instance <NAME>` |
| Service-instance | `hq-rtr(config-service-instance)#` | `service-instance <NAME>` | `encapsulation …`, `rewrite pop 1`, `connect ip interface …` |
| Router config | `hq-rtr(config-router)#` | `router ospf 1` | `ospf router-id`, `passive-interface default`, `no passive-interface`, `network … area 0` |
| DHCP server | `hq-rtr(config-dhcp-server)#` | `dhcp-server 1` | `pool VLAN200 1` |
| DHCP pool | `hq-rtr(config-dhcp-server-pool)#` | `pool VLAN200 1` | `mask`, `gateway`, `dns`, `domain-name` |

### 3.3. Три опоры EcoRouterOS

1. **`port` (L1) → `service-instance` (L2) → `interface` (L3).** IP-адрес назначается только на `interface`. Порт и service-instance IP не имеют.
2. **Инкапсуляция зависит от линка:**
   - тегированный trunk (`te1` к HQ-SW): `encapsulation dot1q <VID> exact` + `rewrite pop 1` + `connect ip interface vl<VID>`;
   - нетегированный линк (`te0` к ISP, `te1` к BR-SRV): `encapsulation untagged` + `connect ip interface <name>`.
3. **Сервис привязывается к интерфейсу:** `ip nat inside/outside` — на `interface`; `dhcp-server 1` — на `interface vl200`; сети OSPF — через `network`; GRE — через `tunnel.0`.

---

<a id="reference"></a>
## 4. Справочник команд

> Во всех примерах предполагается, что вы в нужном режиме. Если сомневаетесь — `exit` до `hq-rtr#` и `show …`, затем `configure terminal` обратно.

### 4.1. Базовые команды, режимы и сохранение

| Синтаксис | Режим | Назначение | Параметры и пример |
|---|---|---|---|
| `enable` | user `>` | Войти в привилегированный режим | `ecorouter>enable` → приглашение `hq-rtr#` |
| `configure terminal` | privileged `#` | Войти в глобальную конфигурацию | Сокр. `conf t`; `hq-rtr#conf t` |
| `exit` | любой | Выйти на уровень выше | Из `interface`/`port`/`service-instance`/`router`/`dhcp-server` — обратно |
| `write memory` | privileged / config | Сохранить конфигурацию | `Building configuration...`; сохранять после каждого этапа |
| `hostname <NAME>` | global | Задать имя устройства | `hostname hq-rtr`; `hostname br-rtr` |
| `ip domain-name <DOMAIN>` | global | Задать домен | `ip domain-name au-team.irpo` |
| `show hostname` | privileged | Проверить имя | `hq-rtr#show hostname` → `hq-rtr` |
| `show running-config \| include domain-name` | privileged | Проверить домен в конфиге | Ожидается `ip domain-name au-team.irpo` |

> **FQDN на EcoRouterOS:** в методичке используется пара команд `hostname hq-rtr` + `ip domain-name au-team.irpo` (а не `hostname hq-rtr.au-team.irpo`). Сохраняйте оба значения.

### 4.2. Порты, service-instance и логические интерфейсы

| Синтаксис | Режим | Назначение | Параметры и пример |
|---|---|---|---|
| `show port brief` | privileged | Показать физические порты | Колонки `Name`, `Physical`, `Admin`, `Lacp`, `Description`; в стенде `te0` — ISP, `te1` — LAN/trunk |
| `interface <NAME>` | global | Создать/войти в логический L3-интерфейс | `interface vl100`, `interface vl200`, `interface vl999`, `interface isp`, `interface int1`, `interface tunnel.0` |
| `description "<TEXT>"` | config-if | Описание интерфейса | `description "VLAN 100"`, `description "ISP"`, `description "BR-Net"`, `description "GRE"` |
| `ip address <IP>/<PREFIX>` | config-if | Назначить IPv4-адрес | `ip address 192.168.100.1/27`, `ip address 172.16.1.2/28` |
| `port <PORT>` | global | Войти в конфигурацию физического порта | `port te0`, `port te1` |
| `service-instance <NAME>` | config-port | Создать L2-сервис на порту | Имя произвольное; в методичке `te1/vl100`, `te1/vl200`, `te1/vl999`, `te0/isp`, `te1/int1` |
| `encapsulation dot1q <VID> exact` | config-service-instance | Принимать только кадры с тегом указанного VLAN | `encapsulation dot1q 100 exact` |
| `rewrite pop 1` | config-service-instance | Снять VLAN-тег перед передачей в L3-интерфейс | Применяется вместе с `encapsulation dot1q … exact` |
| `encapsulation untagged` | config-service-instance | Принимать нетегированные кадры | `encapsulation untagged` на `te0/isp`, `te1/int1` |
| `connect ip interface <IFACE>` | config-service-instance | Связать service-instance с логическим интерфейсом | `connect ip interface vl100`, `connect ip interface isp`, `connect ip interface int1` |
| `show ip interface brief` | privileged | IP-адреса, статус (`up`/`down`), VRF | До привязки service-instance — `down`, после — `up` |

**Шаблон интерфейса (VLAN):**

```text
interface vl100
 description "VLAN 100"
 ip address 192.168.100.1/27
 exit
port te1
 service-instance te1/vl100
  encapsulation dot1q 100 exact
  rewrite pop 1
  connect ip interface vl100
  exit
 exit
write memory
```

### 4.3. Маршрутизация: маршрут по умолчанию и OSPF

| Синтаксис | Режим | Назначение | Параметры и пример |
|---|---|---|---|
| `ip route 0.0.0.0/0 <GW>` | global | Маршрут по умолчанию | HQ-RTR: `ip route 0.0.0.0/0 172.16.1.1`; BR-RTR: `ip route 0.0.0.0/0 172.16.2.1` |
| `show ip route static` | privileged | Показать статические маршруты | Должен быть `S* 0.0.0.0/0 … via 172.16.x.1, isp` |
| `show ip route` | privileged | Вся таблица маршрутизации | `C` — connected, `S` — static, `O` — OSPF; `S*` — default |
| `router ospf <ID>` | global | Войти в процесс OSPFv2 | `router ospf 1` |
| `ospf router-id <IP>` | config-router | Задать router-id | `ospf router-id 10.10.10.1` / `10.10.10.2` |
| `passive-interface default` | config-router | Сделать все интерфейсы пассивными | Затем обязательно разрешить туннель |
| `no passive-interface <IFACE>` | config-router | Разрешить OSPF-соседство на интерфейсе | `no passive-interface tunnel.0` |
| `network <NET>/<PREFIX> area <AREA>` | config-router | Объявить сеть в OSPF | Синтаксис с префиксом: `network 10.10.10.0/30 area 0`; HQ: `192.168.100.0/27`, `192.168.200.0/24`, `192.168.99.0/29`; BR: `192.168.0.0/28` |
| `ip ospf authentication message-digest` | config-if-tunnel | Включить MD5-аутентификацию OSPF | На `interface tunnel.0` |
| `ip ospf message-digest-key <ID> md5 <PASSWORD>` | config-if-tunnel | Задать ключ и пароль MD5 | `ip ospf message-digest-key 1 md5 P@ssw0rd`; одинаково на обоих роутерах |
| `show ip ospf interface tunnel.0` | privileged | Параметры OSPF на туннеле | Ожидается `Area 0.0.0.0`, `Message-digest authentication, using key-id 1` |
| `show ip ospf neighbor` | privileged | Таблица соседей OSPF | `Full/…` в колонке `State`, `Address 10.10.10.2`, `Interface tunnel.0` |

**OSPF-блок (пример HQ-RTR):**

```text
router ospf 1
 ospf router-id 10.10.10.1
 passive-interface default
 no passive-interface tunnel.0
 network 10.10.10.0/30 area 0
 network 192.168.100.0/27 area 0
 network 192.168.200.0/24 area 0
 network 192.168.99.0/29 area 0
 exit
interface tunnel.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit
write memory
```

### 4.4. GRE-туннель

| Синтаксис | Режим | Назначение | Параметры и пример |
|---|---|---|---|
| `interface tunnel.<N>` | global | Создать туннельный интерфейс | `<N>` — произвольное число; в методичке `interface tunnel.0` |
| `description "GRE"` | config-if-tunnel | Описание туннеля | `description "GRE"` |
| `ip address <IP>/<PREFIX>` | config-if-tunnel | IP-адрес туннеля | HQ-RTR: `10.10.10.1/30`; BR-RTR: `10.10.10.2/30` |
| `ip tunnel <LOCAL> <REMOTE> mode gre` | config-if-tunnel | Локальный/удалённый адрес и режим GRE | HQ: `ip tunnel 172.16.1.2 172.16.2.2 mode gre`; BR: `ip tunnel 172.16.2.2 172.16.1.2 mode gre` |
| `show interface tunnel.0` | privileged | Подробное состояние туннеля | `Tunnel source`, `Tunnel destination`, `Tunnel mode: GRE`, `inet 10.10.10.x/30`, статус `up` |
| `ping <IP>` | privileged | Проверка ICMP | `ping 10.10.10.2`, `ping 10.10.10.1`; ожидается 3 пакета, `0% packet loss` |

### 4.5. NAT (динамическая трансляция / PAT)

| Синтаксис | Режим | Назначение | Параметры и пример |
|---|---|---|---|
| `interface <NAME>` | global | Войти в интерфейс для NAT | `interface isp`, `interface vl100`, `interface vl200`, `interface vl999`, `interface int1` |
| `ip nat outside` | config-if | Пометить внешний интерфейс | На `interface isp` |
| `ip nat inside` | config-if | Пометить внутренние интерфейсы | На `vl100`, `vl200`, `vl999` (HQ-RTR) и `int1` (BR-RTR) |
| `ip nat pool <NAME> <START>-<END>` | global | Создать пул адресов | HQ: `ip nat pool VLAN100 192.168.100.1-192.168.100.30`, `VLAN200 192.168.200.1-192.168.200.254`, `VLAN999 192.168.99.1-192.168.99.6`; BR: `ip nat pool BR-Net 192.168.0.1-192.168.0.14` |
| `ip nat source dynamic inside-to-outside pool <NAME> overload interface <WAN_IF>` | global | Правило динамического PAT | HQ: `ip nat source dynamic inside-to-outside pool VLAN100 overload interface isp` (и для VLAN200/999); BR: `ip nat source dynamic inside-to-outside pool BR-Net overload interface isp` |
| `show ip nat translations` | privileged | Таблица трансляций | Секция `Static translations` пуста (`Empty list`), в `PAT translations` — записи после прохождения трафика |

### 4.6. DHCP-сервер

| Синтаксис | Режим | Назначение | Параметры и пример |
|---|---|---|---|
| `ip pool <NAME> <START>-<END>` | global | Создать пул выдаваемых адресов | `ip pool VLAN200 192.168.200.2-192.168.200.254` — адрес роутера `.1` исключён |
| `dhcp-server <NUMBER>` | global | Войти в конфигурацию DHCP-сервера | `dhcp-server 1` |
| `pool <POOL_NAME> <NUMBER>` | config-dhcp-server | Привязать пул к DHCP-серверу | `pool VLAN200 1` |
| `mask <PREFIX>` | config-dhcp-server-pool | Маска подсети (число бит без `/`) | `mask 24` |
| `gateway <IP>` | config-dhcp-server-pool | Шлюз по умолчанию для клиентов | `gateway 192.168.200.1` |
| `dns <IP>` | config-dhcp-server-pool | DNS-сервер для клиентов | `dns 192.168.100.2` |
| `domain-name <DOMAIN>` | config-dhcp-server-pool | DNS-суффикс | `domain-name au-team.irpo` |
| `dhcp-server <NUMBER>` | config-if | Включить DHCP-сервер на интерфейсе | На `interface vl200`: `dhcp-server 1` |
| `show dhcp-server clients vl200` | privileged | Показать выданные аренды | Ожидается `Total DHCP clients count: 1`, IP `192.168.200.2`, MAC клиента, lease time |

**DHCP-блок HQ-RTR:**

```text
ip pool VLAN200 192.168.200.2-192.168.200.254
dhcp-server 1
 pool VLAN200 1
  mask 24
  gateway 192.168.200.1
  dns 192.168.100.2
  domain-name au-team.irpo
  exit
 exit
interface vl200
 dhcp-server 1
 exit
write memory
```

### 4.7. Часовой пояс

| Синтаксис | Режим | Назначение | Параметры и пример |
|---|---|---|---|
| `ntp timezone utc+3` | global | Задать часовой пояс | В методичке для Москвы: `ntp timezone utc+3` |
| `show ntp timezone` | privileged | Проверить часовой пояс | В примере вывода: `System Time zone: Europe/Moscow` (эквивалент UTC+3) |

> В примере методички команда `ntp timezone utc+3`, а на скриншоте проверки отображается `Europe/Moscow`. Ориентируйтесь на требуемый часовой пояс экзамена и проверяйте `show ntp timezone`.

---

<a id="scenarios"></a>
## 5. Готовые сценарии

> Во всех сценариях подразумевается вход `enable` → `configure terminal`. После каждого сценария — `write memory`.

<a id="sc-base-hq"></a>
### 5.1. HQ-RTR: базовая настройка + WAN (задания 1, 2, 4)

**Цель:** имя/домен, L3-интерфейсы `vl100`, `vl200`, `vl999`, `isp`, привязка `te1` (trunk VLAN) и `te0` (ISP), маршрут по умолчанию.

```text
enable
configure terminal
hostname hq-rtr
ip domain-name au-team.irpo

! --- Логические интерфейсы LAN (VLAN 100/200/999) ---
interface vl100
 description "VLAN 100"
 ip address 192.168.100.1/27
 exit
interface vl200
 description "VLAN 200"
 ip address 192.168.200.1/24
 exit
interface vl999
 description "VLAN 999"
 ip address 192.168.99.1/29
 exit

! --- Логический интерфейс WAN ---
interface isp
 description "ISP"
 ip address 172.16.1.2/28
 exit

! --- Маршрут по умолчанию в сторону ISP ---
ip route 0.0.0.0/0 172.16.1.1

! --- te1: trunk VLAN 100/200/999 ---
port te1
 service-instance te1/vl100
  encapsulation dot1q 100 exact
  rewrite pop 1
  connect ip interface vl100
  exit
 service-instance te1/vl200
  encapsulation dot1q 200 exact
  rewrite pop 1
  connect ip interface vl200
  exit
 service-instance te1/vl999
  encapsulation dot1q 999 exact
  rewrite pop 1
  connect ip interface vl999
  exit
 exit

! --- te0: WAN untagged ---
port te0
 service-instance te0/isp
  encapsulation untagged
  connect ip interface isp
  exit
 exit

write memory
```

**Проверка:**

```text
show hostname
show running-config | include domain-name
show port brief
show ip interface brief
show ip route static
ping 172.16.1.1
```

Ожидается: `vl100`, `vl200`, `vl999`, `isp` — `up`; `S* 0.0.0.0/0 via 172.16.1.1`; пинг шлюза ISP — 3 ответа, `0% packet loss`.

![HQ-RTR: интерфейсы и таблица маршрутизации](images/ref_hq_interfaces_and_default_route.png)

<a id="sc-base-br"></a>
### 5.2. BR-RTR: базовая настройка + WAN (задания 1, 2)

**Цель:** имя/домен, `int1` (BR-SRV, untagged), `isp` (WAN), `te1/int1`, `te0/isp`, маршрут по умолчанию.

```text
enable
configure terminal
hostname br-rtr
ip domain-name au-team.irpo

! --- Логический интерфейс LAN (BR-SRV, untagged) ---
interface int1
 description "BR-Net"
 ip address 192.168.0.1/28
 exit

! --- Логический интерфейс WAN ---
interface isp
 description "ISP"
 ip address 172.16.2.2/28
 exit

! --- Маршрут по умолчанию в сторону ISP ---
ip route 0.0.0.0/0 172.16.2.1

! --- te1: LAN BR-SRV без тега ---
port te1
 service-instance te1/int1
  encapsulation untagged
  connect ip interface int1
  exit
 exit

! --- te0: WAN untagged ---
port te0
 service-instance te0/isp
  encapsulation untagged
  connect ip interface isp
  exit
 exit

write memory
```

**Проверка:**

```text
show hostname
show running-config | include domain-name
show port brief
show ip interface brief
show ip route
ping 172.16.2.1
```

Ожидается: `int1` `192.168.0.1/28 up`, `isp` `172.16.2.2/28 up`; `S* 0.0.0.0/0 via 172.16.2.1`; пинг шлюза ISP — успешно.

![BR-RTR: интерфейсы и маршрут по умолчанию](images/ref_br_interfaces_and_default_route.png)

**Проверка BR-SRV (Linux, не EcoRouterOS):** адрес `192.168.0.2/28`, шлюз `192.168.0.1`; с BR-SRV должен пинговаться `192.168.0.1`.

<a id="sc-vlan"></a>
### 5.3. HQ-RTR: VLAN 100/200/999 на одном адаптере (задание 4)

**Логика:** на гипервизоре создаётся VLAN-aware bridge (в примере `vmbr3`, флажок VLAN aware), у HQ-SRV на сетевом адаптере VLAN tag `100`, у HQ-CLI — `200`. На HQ-RTR всё приходит на один порт `te1` тегированным трафиком. Роутер для каждого VLAN создаёт отдельный `service-instance` с `dot1q <VID> exact` и `rewrite pop 1`, который отдаёт кадры в свой L3-интерфейс `vl100`/`vl200`/`vl999`.

![VLAN-aware bridge на гипервизоре (пример из методички)](images/ref_pve_vlan_aware.png)

**На HQ-RTR (фрагмент; полностью — в 5.1):**

```text
interface vl100
 description "VLAN 100"
 ip address 192.168.100.1/27
 exit
interface vl200
 description "VLAN 200"
 ip address 192.168.200.1/24
 exit
interface vl999
 description "VLAN 999"
 ip address 192.168.99.1/29
 exit

port te1
 service-instance te1/vl100
  encapsulation dot1q 100 exact
  rewrite pop 1
  connect ip interface vl100
  exit
 service-instance te1/vl200
  encapsulation dot1q 200 exact
  rewrite pop 1
  connect ip interface vl200
  exit
 service-instance te1/vl999
  encapsulation dot1q 999 exact
  rewrite pop 1
  connect ip interface vl999
  exit
 exit
write memory
```

**Проверка:**

```text
show ip interface brief
```

До привязки service-instance интерфейсы `down`:

![vl100/vl200/vl999 до привязки service-instance — down](images/ref_vlan_interfaces_down.png)

После привязки — `up`:

![vl100/vl200/vl999 после привязки — up](images/ref_vlan_interfaces_up.png)

Далее с HQ-SRV (Linux) проверить шлюз: `ping -c 3 192.168.100.1`; с HQ-CLI — `ping -c 3 192.168.200.1`.

<a id="sc-wan"></a>
### 5.4. Выход в Интернет через ISP (задание 2, часть EcoRouterOS)

**На HQ-RTR и BR-RTR** нужны только `interface isp`, `te0/isp` untagged и маршрут по умолчанию — см. блоки 5.1 и 5.2. Адресация:

| Роутер | `interface isp` | Шлюз по умолчанию | Порт |
|---|---|---|---|
| HQ-RTR | `172.16.1.2/28` | `172.16.1.1` | `te0` → `te0/isp` untagged |
| BR-RTR | `172.16.2.2/28` | `172.16.2.1` | `te0` → `te0/isp` untagged |

**Проверка с EcoRouterOS:**

```text
show ip interface brief
show ip route static
ping 172.16.1.1
ping 77.88.8.8
```

На BR-RTR — `ping 172.16.2.1` и `ping 77.88.8.8`. Пинг `77.88.8.8` с роутера проходит, если на ISP (Linux) настроены `ip_forward=1` и NAT/MASQUERADE для сетей 172.16.1.0/28 и 172.16.2.0/28.

> **Вне EcoRouterOS:** на ISP (Linux/JeOS) включить `net.ipv4.ip_forward=1`, настроить DHCP на внешнем интерфейсе и `iptables -t nat -A POSTROUTING -s 172.16.1.0/28 -o ens19 -j MASQUERADE` (аналогично для 172.16.2.0/28). Это задание частично относится к Linux, а не к EcoRouterOS.

<a id="sc-gre"></a>
### 5.5. GRE-туннель между HQ-RTR и BR-RTR (задание 6)

**HQ-RTR:**

```text
enable
configure terminal
interface tunnel.0
 description "GRE"
 ip address 10.10.10.1/30
 ip tunnel 172.16.1.2 172.16.2.2 mode gre
 exit
write memory
```

**BR-RTR:**

```text
enable
configure terminal
interface tunnel.0
 description "GRE"
 ip address 10.10.10.2/30
 ip tunnel 172.16.2.2 172.16.1.2 mode gre
 exit
write memory
```

**Проверка:**

```text
! на HQ-RTR
show interface tunnel.0
show ip interface brief
ping 10.10.10.2

! на BR-RTR
show interface tunnel.0
show ip interface brief
ping 10.10.10.1
```

Ожидается `Tunnel mode: GRE`, `inet 10.10.10.1/30` / `10.10.10.2/30`, состояние `up`, пинг через туннель без потерь.

![HQ-RTR: show interface tunnel.0 — GRE up](images/ref_tunnel_gre_hq.png)

![BR-RTR: tunnel.0 up и пинг 10.10.10.1](images/ref_tunnel_interfaces_ping.png)

<a id="sc-ospf"></a>
### 5.6. OSPFv2 с MD5-аутентификацией (задание 7)

**HQ-RTR:**

```text
enable
configure terminal
router ospf 1
 ospf router-id 10.10.10.1
 passive-interface default
 no passive-interface tunnel.0
 network 10.10.10.0/30 area 0
 network 192.168.100.0/27 area 0
 network 192.168.200.0/24 area 0
 network 192.168.99.0/29 area 0
 exit
interface tunnel.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit
write memory
```

**BR-RTR:**

```text
enable
configure terminal
router ospf 1
 ospf router-id 10.10.10.2
 passive-interface default
 no passive-interface tunnel.0
 network 10.10.10.0/30 area 0
 network 192.168.0.0/28 area 0
 exit
interface tunnel.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit
write memory
```

**Проверка:**

```text
! на обоих
show ip ospf interface tunnel.0
show ip ospf neighbor
show ip route
```

Ожидается: на `tunnel.0` — `Message-digest authentication, using key-id 1`; сосед `10.10.10.2`/`10.10.10.1` в состоянии `Full/…`; в `show ip route` — OSPF-маршруты `O` к удалённым сетям (на HQ-RTR — `192.168.0.0/28 via 10.10.10.2, tunnel.0`; на BR-RTR — сети HQ через `10.10.10.1, tunnel.0`).

![HQ-RTR: show ip ospf interface tunnel.0 — MD5 key-id 1](images/ref_ospf_auth_interface.png)

![HQ-RTR: show ip ospf neighbor — Full](images/ref_ospf_neighbor.png)

![HQ-RTR: в таблице маршрутов появился O-маршрут 192.168.0.0/28](images/ref_ospf_routes_hq.png)

**Проверка связности между офисами (с Linux-хостов):** с HQ-SRV — `ping -c 3 192.168.0.2` (BR-SRV), с BR-SRV — `ping -c 3 192.168.100.2` (HQ-SRV).

<a id="sc-nat"></a>
### 5.7. NAT (PAT) для обоих офисов (задание 8)

**HQ-RTR:**

```text
enable
configure terminal
interface isp
 ip nat outside
 exit
interface vl100
 ip nat inside
 exit
interface vl200
 ip nat inside
 exit
interface vl999
 ip nat inside
 exit

ip nat pool VLAN100 192.168.100.1-192.168.100.30
ip nat pool VLAN200 192.168.200.1-192.168.200.254
ip nat pool VLAN999 192.168.99.1-192.168.99.6

ip nat source dynamic inside-to-outside pool VLAN100 overload interface isp
ip nat source dynamic inside-to-outside pool VLAN200 overload interface isp
ip nat source dynamic inside-to-outside pool VLAN999 overload interface isp
write memory
```

**BR-RTR:**

```text
enable
configure terminal
interface isp
 ip nat outside
 exit
interface int1
 ip nat inside
 exit

ip nat pool BR-Net 192.168.0.1-192.168.0.14
ip nat source dynamic inside-to-outside pool BR-Net overload interface isp
write memory
```

**Проверка:**

```text
! на HQ-RTR / BR-RTR
show ip nat translations
```

Сначала с HQ-SRV и BR-SRV выполнить `ping -c 3 77.88.8.8` (Linux-хосты). Затем на роутерах: в `show ip nat translations` секция `PAT translations` должна содержать записи (Source/Translated/Destination), например для HQ-SRV `192.168.100.2` → `172.16.1.2`.

![HQ-RTR: show ip nat translations — PAT-запись для 192.168.100.2](images/ref_nat_translations_hq.png)

![BR-RTR: show ip nat translations — PAT-запись для 192.168.0.2](images/ref_nat_translations_br.png)

<a id="sc-dhcp"></a>
### 5.8. DHCP-сервер на HQ-RTR для HQ-CLI (задание 9)

**HQ-RTR:**

```text
enable
configure terminal
ip pool VLAN200 192.168.200.2-192.168.200.254

dhcp-server 1
 pool VLAN200 1
  mask 24
  gateway 192.168.200.1
  dns 192.168.100.2
  domain-name au-team.irpo
  exit
 exit

interface vl200
 dhcp-server 1
 exit
write memory
```

**Проверка:**

```text
show dhcp-server clients vl200
```

Ожидается `Total DHCP clients count: 1`, выданный IP `192.168.200.2`, MAC-адрес HQ-CLI, время аренды.

![HQ-RTR: show dhcp-server clients vl200](images/ref_dhcp_clients.png)

**На HQ-CLI (Linux, не EcoRouterOS):** включить получение параметров по DHCP (в ЦУС/настройках сети), проверить адрес `192.168.200.2/24`, шлюз `192.168.200.1`, DNS `192.168.100.2`, суффикс `au-team.irpo`; проверить `ping -c 3 77.88.8.8`.

<a id="sc-time"></a>
### 5.9. Часовой пояс на HQ-RTR и BR-RTR (задание 11)

**HQ-RTR и BR-RTR (одинаково):**

```text
enable
configure terminal
ntp timezone utc+3
write memory
```

**Проверка:**

```text
show ntp timezone
```

![HQ-RTR: show ntp timezone](images/ref_ntp_timezone.png)

> Для Linux-хостов (ISP, HQ-SRV, HQ-CLI, BR-SRV) в методичке используется `timedatectl set-timezone Europe/Moscow` — это вне EcoRouterOS. На роутерах используется команда `ntp timezone utc+3`.

### 5.10. Порядок сборки «с нуля» на экзамене

1. **Адресация и отчёт:** заполнить таблицу IP/VLAN/туннеля, чтобы не путать `.1`/`.2` и префиксы.
2. **База на обоих роутерах:** `hostname` + `ip domain-name`; создать `interface vl100/vl200/vl999`, `isp`/`int1`, привязать `service-instance` на `te1` и `te0`; `write memory`; проверить `show ip interface brief`.
3. **Шлюз по умолчанию:** `ip route 0.0.0.0/0 …`; проверить `show ip route static` и `ping` шлюза ISP; `write memory`.
4. **GRE-туннель:** `interface tunnel.0` на обоих; проверить `show interface tunnel.0` и `ping` между `10.10.10.1`/`10.10.10.2`; `write memory`.
5. **OSPF + MD5:** process 1, router-id, passive default + no passive tunnel.0, network … area 0, auth на tunnel.0; проверить соседей и `O`-маршруты; `write memory`.
6. **NAT:** `inside` на LAN, `outside` на `isp`, пулы, правила `overload interface isp`; проверить `show ip nat translations` после пинга с LAN-хостов; `write memory`.
7. **DHCP:** `ip pool VLAN200`, `dhcp-server 1`, параметры пула, привязка к `vl200`; проверить `show dhcp-server clients vl200`; `write memory`.
8. **Часовой пояс:** `ntp timezone utc+3` на обоих; `show ntp timezone`; `write memory`.

---

<a id="troubleshooting"></a>
## 6. Решение проблем: симптом → причина → диагностика → решение

### 6.1. Порты, VLAN, интерфейсы

| Симптом | Возможная причина | Диагностическая команда | Решение |
|---|---|---|---|
| `vl100`/`vl200`/`vl999` в `show ip interface brief` — `down` | Не создан или не привязан `service-instance`, неверный VLAN/инкапсуляция, забыт `rewrite pop 1`, порт `te1` не поднят | `show port brief` и `show ip interface brief` | Создать `port te1` → `service-instance te1/vlXXX` → `encapsulation dot1q XXX exact` → `rewrite pop 1` → `connect ip interface vlXXX`; сохранить |
| `isp` — `down` | Нет привязки `te0/isp` или физический порт `te0` down | `show port brief`, `show ip interface brief` | `port te0` → `service-instance te0/isp` → `encapsulation untagged` → `connect ip interface isp`; проверить линк на гипервизоре |
| `int1` на BR-RTR — `down` | Не создан `te1/int1` с `untagged` или не выполнен `connect ip interface int1` | `show port brief`, `show ip interface brief` | `port te1` → `service-instance te1/int1` → `encapsulation untagged` → `connect ip interface int1` |
| Интерфейс `up`, но HQ-SRV не пингует HQ-RTR | На HQ-SRV неверный IP/шлюз или VLAN-тег; на гипервизоре bridge не VLAN-aware / не тот VLAN tag | С HQ-SRV: `ip a`, `ip r`; на HQ-RTR: `show ip interface brief`, `ping 192.168.100.2` | Исправить IP/шлюз на HQ-SRV (`192.168.100.2/27`, gw `192.168.100.1`), VLAN tag `100`, включить VLAN aware на bridge |
| `show ip interface brief` показывает неверную маску/сеть | Опечатка в `ip address`, неверный префикс | `show ip interface brief` | Перейти в `interface <name>`, ввести правильный `ip address <IP>/<PREFIX>`, `write memory` |

### 6.2. Маршрутизация, туннель, OSPF

| Симптом | Возможная причина | Диагностическая команда | Решение |
|---|---|---|---|
| С роутера не пингуется шлюз ISP / `77.88.8.8` | Нет маршрута по умолчанию, неверный шлюз или неверный `isp`-интерфейс | `show ip route static`, `show ip route`, `ping 172.16.1.1` (BR: `172.16.2.1`) | Добавить `ip route 0.0.0.0/0 172.16.1.1` (BR — `172.16.2.1`); проверить `isp` up; `write memory` |
| Шлюз ISP пингуется, `77.88.8.8` — нет | Проблема на ISP (Linux): не включён `ip_forward` или NAT/MASQUERADE | На ISP проверить `sysctl net.ipv4.ip_forward` и правила `iptables` (вне EcoRouterOS) | Включить `net.ipv4.ip_forward=1` и MASQUERADE для 172.16.1.0/28 и 172.16.2.0/28 на ISP |
| `tunnel.0` — `down` | Неверные source/destination, нет связности публичных адресов, ошибка в `mode gre` | `show interface tunnel.0`, `show ip interface brief`, `ping 172.16.2.2` с HQ-RTR | Исправить `ip tunnel <LOCAL> <REMOTE> mode gre` (на BR адреса зеркально), проверить `isp` на обоих |
| `tunnel.0` `up`, но `ping 10.10.10.2` не идёт | Неверный IP/маска на одной стороне или адрес не из `10.10.10.0/30` | `show interface tunnel.0`, `show ip interface brief` | На HQ — `10.10.10.1/30`, на BR — `10.10.10.2/30`; сохранить |
| Нет OSPF-соседства (`show ip ospf neighbor` пуст) | `passive-interface default` не отменён на `tunnel.0`; не объявлена сеть `10.10.10.0/30`; разный пароль/ключ; туннель down | `show ip ospf neighbor`, `show ip ospf interface tunnel.0`, `ping 10.10.10.2`, `show interface tunnel.0` | Добавить `no passive-interface tunnel.0`; `network 10.10.10.0/30 area 0`; одинаковые `message-digest-key 1 md5 P@ssw0rd` и `authentication message-digest` на обоих |
| Сосед `Full`, но удалённых сетей в `show ip route` нет | Не объявлены LAN-сети в `network … area 0` или ошибка в префиксе | `show ip ospf neighbor`, `show ip route` | Добавить все сети: HQ — `192.168.100.0/27`, `192.168.200.0/24`, `192.168.99.0/29`; BR — `192.168.0.0/28`; `write memory` |
| OSPF-маршрут `O` есть, но связности нет | Один из LAN-интерфейсов down или неверный шлюз на хосте | `show ip interface brief` на обоих роутерах; с хостов `ip r` | Поднять интерфейсы/проверить `service-instance`; исправить шлюзы хостов |

### 6.3. NAT, DHCP, время, сохранение

| Симптом | Возможная причина | Диагностическая команда | Решение |
|---|---|---|---|
| С LAN-хоста нет пинга `77.88.8.8`, хотя с роутера всё пингуется | Не помечены `ip nat inside`/`ip nat outside`, нет пула или правила PAT | `show ip nat translations` (пусто/нет записей), `show ip interface brief` | На `vl100/vl200/vl999`/`int1` — `ip nat inside`, на `isp` — `ip nat outside`; добавить пул и `ip nat source dynamic … overload interface isp`; `write memory` |
| `show ip nat translations` пусто после пинга с хоста | Хост не доходит до роутера (неверный шлюз/VLAN down) или правило NAT не применилось | `show ip interface brief`, `show ip nat translations`; с хоста `ip r` | Проверить шлюз хоста и `up` интерфейса; повторить пинг; проверить пулы/правила NAT |
| PAT-записи есть, но с хоста не открываются имена | Это не NAT: проблема DNS (задание 10, BIND на HQ-SRV) | С хоста `ping -c 3 77.88.8.8` (по IP работает) vs `ping` по имени | Проверить DNS-сервер `192.168.100.2` и настройки BIND — вне EcoRouterOS |
| HQ-CLI не получает адрес по DHCP | Пул не привязан к `dhcp-server`, на `vl200` не включён `dhcp-server 1`, неверный диапазон, VLAN 200 down, клиент не в режиме DHCP | `show dhcp-server clients vl200`, `show ip interface brief` | Проверить `ip pool VLAN200 192.168.200.2-192.168.200.254`, `pool VLAN200 1`, параметры `mask/gateway/dns/domain-name`, на `interface vl200` — `dhcp-server 1`; включить DHCP на HQ-CLI; `write memory` |
| Клиент получил адрес, но неверный шлюз/DNS/суффикс | Ошибка в параметрах DHCP-пула | `show dhcp-server clients vl200` (факт аренды), сверить введённые строки | Исправить `gateway 192.168.200.1`, `dns 192.168.100.2`, `domain-name au-team.irpo`, `mask 24`; переподключить клиента |
| Неверный часовой пояс | Не выполнена команда или не сохранено | `show ntp timezone` | `ntp timezone utc+3`; `write memory`; проверить снова |
| После перезагрузки конфигурация пропала | Забыли `write memory` | После перезагрузки проверить `show ip interface brief` / `show hostname` | Всегда завершать этап командой `write memory` (`Building configuration...`) |
| Имя устройства не полное / домен не виден | Задан только `hostname` или только `ip domain-name` | `show hostname`, `show running-config \| include domain-name` | Задать оба: `hostname hq-rtr` + `ip domain-name au-team.irpo` (аналогично BR-RTR); `write memory` |

---

<a id="cheatsheets"></a>
## 7. Шпаргалки: последовательности для типовых задач

### 7.1. HQ-RTR — база + VLAN + WAN

```text
enable
configure terminal
hostname hq-rtr
ip domain-name au-team.irpo
interface vl100
 description "VLAN 100"
 ip address 192.168.100.1/27
 exit
interface vl200
 description "VLAN 200"
 ip address 192.168.200.1/24
 exit
interface vl999
 description "VLAN 999"
 ip address 192.168.99.1/29
 exit
interface isp
 description "ISP"
 ip address 172.16.1.2/28
 exit
ip route 0.0.0.0/0 172.16.1.1
port te1
 service-instance te1/vl100
  encapsulation dot1q 100 exact
  rewrite pop 1
  connect ip interface vl100
  exit
 service-instance te1/vl200
  encapsulation dot1q 200 exact
  rewrite pop 1
  connect ip interface vl200
  exit
 service-instance te1/vl999
  encapsulation dot1q 999 exact
  rewrite pop 1
  connect ip interface vl999
  exit
 exit
port te0
 service-instance te0/isp
  encapsulation untagged
  connect ip interface isp
  exit
 exit
write memory
```

### 7.2. BR-RTR — база + WAN

```text
enable
configure terminal
hostname br-rtr
ip domain-name au-team.irpo
interface int1
 description "BR-Net"
 ip address 192.168.0.1/28
 exit
interface isp
 description "ISP"
 ip address 172.16.2.2/28
 exit
ip route 0.0.0.0/0 172.16.2.1
port te1
 service-instance te1/int1
  encapsulation untagged
  connect ip interface int1
  exit
 exit
port te0
 service-instance te0/isp
  encapsulation untagged
  connect ip interface isp
  exit
 exit
write memory
```

### 7.3. GRE-туннель — обе стороны

```text
! HQ-RTR
interface tunnel.0
 description "GRE"
 ip address 10.10.10.1/30
 ip tunnel 172.16.1.2 172.16.2.2 mode gre
 exit
write memory

! BR-RTR
interface tunnel.0
 description "GRE"
 ip address 10.10.10.2/30
 ip tunnel 172.16.2.2 172.16.1.2 mode gre
 exit
write memory
```

### 7.4. OSPFv2 + MD5 — обе стороны

```text
! HQ-RTR
router ospf 1
 ospf router-id 10.10.10.1
 passive-interface default
 no passive-interface tunnel.0
 network 10.10.10.0/30 area 0
 network 192.168.100.0/27 area 0
 network 192.168.200.0/24 area 0
 network 192.168.99.0/29 area 0
 exit
interface tunnel.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit
write memory

! BR-RTR
router ospf 1
 ospf router-id 10.10.10.2
 passive-interface default
 no passive-interface tunnel.0
 network 10.10.10.0/30 area 0
 network 192.168.0.0/28 area 0
 exit
interface tunnel.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit
write memory
```

### 7.5. NAT (PAT) — обе стороны

```text
! HQ-RTR
interface isp
 ip nat outside
 exit
interface vl100
 ip nat inside
 exit
interface vl200
 ip nat inside
 exit
interface vl999
 ip nat inside
 exit
ip nat pool VLAN100 192.168.100.1-192.168.100.30
ip nat pool VLAN200 192.168.200.1-192.168.200.254
ip nat pool VLAN999 192.168.99.1-192.168.99.6
ip nat source dynamic inside-to-outside pool VLAN100 overload interface isp
ip nat source dynamic inside-to-outside pool VLAN200 overload interface isp
ip nat source dynamic inside-to-outside pool VLAN999 overload interface isp
write memory

! BR-RTR
interface isp
 ip nat outside
 exit
interface int1
 ip nat inside
 exit
ip nat pool BR-Net 192.168.0.1-192.168.0.14
ip nat source dynamic inside-to-outside pool BR-Net overload interface isp
write memory
```

### 7.6. DHCP-сервер на HQ-RTR

```text
ip pool VLAN200 192.168.200.2-192.168.200.254
dhcp-server 1
 pool VLAN200 1
  mask 24
  gateway 192.168.200.1
  dns 192.168.100.2
  domain-name au-team.irpo
  exit
 exit
interface vl200
 dhcp-server 1
 exit
write memory
```

### 7.7. Часовой пояс — оба роутера

```text
ntp timezone utc+3
write memory
! проверка
show ntp timezone
```

---

<a id="diagnostics"></a>
## 8. Диагностика: состояние, конфигурация, поиск ошибок

### 8.1. Маршрутная карта диагностики

```text
L1:  show port brief                    → Physical/Admin = UP? (te0, te1)
L2:  [проверить service-instance]       → encapsulation/rewrite/connect на месте?
L3:  show ip interface brief            → IP/маска верные? Status = up?
Маршруты: show ip route                 → S* default? O-маршруты к удалённым сетям?
Туннель:  show interface tunnel.0       → GRE, source/dest, up?
          ping 10.10.10.2 / .1          → 3 ответа, 0% loss?
OSPF:     show ip ospf interface tunnel.0 → MD5 key-id 1?
          show ip ospf neighbor        → State Full/…, address 10.10.10.x?
NAT:      show ip nat translations      → PAT translations появились после пинга с LAN?
DHCP:     show dhcp-server clients vl200 → Total DHCP clients count: 1?
Время:    show ntp timezone             → нужный пояс?
```

### 8.2. Команды просмотра и что искать

| Команда | Что показывает | Ключевые признаки нормы |
|---|---|---|
| `show hostname` | Имя устройства | `hq-rtr` / `br-rtr` |
| `show running-config \| include domain-name` | Домен в конфиге | `ip domain-name au-team.irpo` |
| `show port brief` | Физические порты (`te0`, `te1`) | `Physical UP`, `Admin UP` |
| `show ip interface brief` | Логические интерфейсы, IP/маска, статус | `vl100/vl200/vl999/isp/int1/tunnel.0` — `up`, адреса по таблице |
| `show ip route` | Таблица маршрутизации | `S* 0.0.0.0/0 via 172.16.x.1, isp`; `C` — directly connected; `O` — удалённые сети через `tunnel.0` |
| `show ip route static` | Только статические маршруты | Строка `S* 0.0.0.0/0` через шлюз ISP |
| `show interface tunnel.0` | Параметры туннеля | `Tunnel source`/`destination`, `Tunnel mode: GRE`, `inet 10.10.10.x/30`, `up` |
| `show ip ospf interface tunnel.0` | OSPF на туннеле | `Area 0.0.0.0`, `Message-digest authentication, using key-id 1` |
| `show ip ospf neighbor` | Соседи OSPF | `Total number of full neighbors: 1`, `Full/…`, `Address 10.10.10.x`, `Interface tunnel.0` |
| `show ip nat translations` | Таблица NAT | `Static translations` пусто; в `PAT translations` — записи после трафика |
| `show dhcp-server clients vl200` | Выданные DHCP-аренды | `Total DHCP clients count: 1`, IP `192.168.200.2`, MAC клиента |
| `show ntp timezone` | Часовой пояс | `System Time zone: Europe/Moscow` (UTC+3 в примере) |
| `ping <IP>` | ICMP-доступность | `3 packets transmitted, 3 received, 0% packet loss` |

### 8.3. Скриншоты-ориентиры: как выглядит норма

**Порты и интерфейсы:**

![show port brief](images/ref_show_port_brief.png)

![show ip interface brief на BR-RTR: int1 up](images/ref_br_interface_up.png)

**Туннель и OSPF:**

![show interface tunnel.0 на BR-RTR](images/ref_tunnel_interfaces_ping.png)

![show ip ospf interface tunnel.0](images/ref_ospf_auth_interface.png)

![show ip ospf neighbor](images/ref_ospf_neighbor.png)

**Маршруты после OSPF (BR-RTR видит сети HQ):**

![show ip route на BR-RTR с O-маршрутами](images/ref_ospf_routes_br.png)

**NAT и DHCP:**

![show ip nat translations на BR-RTR](images/ref_nat_translations_br.png)

![show dhcp-server clients vl200](images/ref_dhcp_clients.png)

**Время:**

![show ntp timezone](images/ref_ntp_timezone.png)

### 8.4. Проверка со стороны Linux-хостов (не EcoRouterOS)

| Что проверяем | Команда на Linux-хосте | Ожидание |
|---|---|---|
| IP/маска/интерфейс | `ip a` | HQ-SRV `192.168.100.2/27`; HQ-CLI `192.168.200.2/24`; BR-SRV `192.168.0.2/28` |
| Маршрут по умолчанию | `ip r` | `default via 192.168.100.1` (HQ-SRV), `192.168.200.1` (HQ-CLI), `192.168.0.1` (BR-SRV) |
| Шлюз | `ping -c 3 192.168.100.1` и т.п. | 3 ответа, `0% packet loss` |
| Интернет | `ping -c 3 77.88.8.8` | 3 ответа (после NAT на роутере и ISP) |
| Связность офисов | с HQ-SRV `ping -c 3 192.168.0.2` | 3 ответа (после OSPF и туннеля) |
| Часовой пояс | `timedatectl` | `Time zone: Europe/Moscow` |

---

<a id="out-of-scope"></a>
## 9. Что не входит в EcoRouterOS

В модуле 1 есть задания, не относящиеся к EcoRouterOS; они не разбираются в этом справочнике:

| № | Задание | Почему не здесь |
|---:|---|---|
| 3 | Локальные учётные записи на HQ-SRV и BR-SRV | Linux-хосты |
| 5 | Безопасный удалённый доступ на HQ-SRV и BR-SRV | Linux-хосты (SSH и т.п.) |
| 10 | DNS-инфраструктура для HQ и BR | BIND на HQ-SRV (Linux) |

Также вне EcoRouterOS остаются: настройка гипервизора/виртуальных коммутаторов (кроме примечания про VLAN-aware bridge для задания 4), настройка ISP на Linux/JeOS (задание 2), настройка Linux-хостов и ЦУС (задания 1, 9, 11).

---

<a id="sources"></a>
## 10. Источники и скриншоты

**Страницы модуля 1 (EduNet, гостевой доступ):**

| id | Задание | Использование в справочнике |
|---:|---|---|
| 937 | 1. Базовая настройка устройств | 5.1, 5.2, 5.3; `hostname`, `ip domain-name`, `interface vl*`, `service-instance`, `show port brief`, `show ip interface brief` |
| 938 | 2. Доступ в Интернет на ISP | 5.1, 5.2, 5.4; `interface isp`, `ip route 0.0.0.0/0`, `te0/isp`, `show ip route static` |
| 940 | 4. Коммутация в сегменте HQ | 5.3; VLAN-aware bridge, VLAN 100/200/999, `dot1q exact` + `rewrite pop 1` |
| 942 | 6. IP-туннель HQ-RTR ↔ BR-RTR | 5.5; `interface tunnel.0`, `ip tunnel … mode gre`, `show interface tunnel.0` |
| 943 | 7. Динамическая маршрутизация | 5.6; OSPFv2, MD5-аутентификация, `show ip ospf …`, O-маршруты |
| 944 | 8. Динамическая трансляция адресов | 5.7; `ip nat inside/outside`, `ip nat pool`, `ip nat source dynamic … overload`, `show ip nat translations` |
| 945 | 9. DHCP для сети HQ-CLI | 5.8; `ip pool`, `dhcp-server 1`, `pool VLAN200 1`, `show dhcp-server clients vl200` |
| 947 | 11. Часовой пояс на всех устройствах | 5.9; `ntp timezone utc+3`, `show ntp timezone` |

**Иллюстрации:**

- `images/00_topology_module1.png` — схема сети и адресация модуля 1 (построена по таблицам и заданиям методички).
- `images/01_port_service_instance_interface.png` — схема связи `port → service-instance → interface` (построена по примерам модуля 1).
- `images/02_packet_path.png` — путь пакета от HQ-SRV до Интернета (используется в файле «Простыми словами»).
- `images/ref_*.png` — скриншоты примеров конфигурации и вывода команд из страниц модуля 1 EduNet (гостевой доступ).

> Справочник составлен как учебная шпаргалка по материалам модуля 1. Перед сдачей сверяйте адреса, VLAN, пулы и требуемый часовой пояс со своим заданием/вариантом.
