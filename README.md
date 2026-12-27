# Отчет по лабораторной работе №1

**Выполнили:**
* Мотков М. Ю.
* Айдинян Г. Э.
* Макаров Е. А.

**Группа:** И439

---

## Топология сети

![Топология сети](image-1.png)

---

## Ответы на вопросы

### Вопрос 1. Выводы команд проверки связности, ARP-таблиц и таблицы коммутации

1. **Проверка связности с `PC0` (`ping 192.168.0.101` и `ping 192.168.1.102`) и ARP-таблица `PC0` (`arp -a`):**

```text
C:\>ping 192.168.0.101

Pinging 192.168.0.101 with 32 bytes of data:

Reply from 192.168.0.101: bytes=32 time<1ms TTL=128
Reply from 192.168.0.101: bytes=32 time<1ms TTL=128
Reply from 192.168.0.101: bytes=32 time<1ms TTL=128
Reply from 192.168.0.101: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.0.101:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 192.168.1.102

Pinging 192.168.1.102 with 32 bytes of data:

Request timed out.
Reply from 192.168.1.102: bytes=32 time<1ms TTL=127
Reply from 192.168.1.102: bytes=32 time<1ms TTL=127
Reply from 192.168.1.102: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.1.102:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>arp -a
  Internet Address      Physical Address      Type
  192.168.0.1           0060.3ec0.6d01        dynamic
  192.168.0.101         0060.70de.9444        dynamic
```

2. **Таблица MAC-адресов на коммутаторе `SW1` (`show mac address-table`):**

```text
SW1# show mac address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0004.9a7c.996d    DYNAMIC     Fa0/10
   1    0060.3ec0.6d01    DYNAMIC     Gig0/1
   1    0060.70de.9444    DYNAMIC     Fa0/11
```

3. **ARP-таблица на маршрутизаторе `R1` (`show ip arp`):**

```text
R1#show ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  10.10.12.2              -   0060.3EC0.6D03  ARPA   GigabitEthernet0/2
Internet  192.168.0.1             -   0060.3EC0.6D01  ARPA   GigabitEthernet0/0
Internet  192.168.0.100           3   0004.9A7C.996D  ARPA   GigabitEthernet0/0
Internet  192.168.1.1             -   0060.3EC0.6D02  ARPA   GigabitEthernet0/1
Internet  192.168.1.102           3   0003.E45A.5DC0  ARPA   GigabitEthernet0/1
```

---

### Вопрос 2. Заголовки кадра Ethernet при отправке ICMP Echo Request от `PC0` к `PC2`

Когда `PC0` (`192.168.0.100/24`) отправляет пакет узлу `PC2` (`192.168.1.102`), он определяет по маске подсети, что адрес назначения находится в другой сети, поэтому отправляет кадр на свой шлюз по умолчанию — интерфейс `GigabitEthernet0/0` маршрутизатора `R1` (`192.168.0.1`).

* **Destination MAC (MAC-адрес назначения):** `0060.3EC0.6D01` (интерфейс `Gi0/0` маршрутизатора `R1`)
* **Source MAC (MAC-адрес отправителя):** `0004.9A7C.996D` (сетевой интерфейс `PC0`)

---

### Вопрос 3. Заголовки кадра Ethernet после маршрутизации на `R1` (от `R1` к `PC2`)

Маршрутизатор `R1` принимает кадр на `Gi0/0`, снимает заголовок канального уровня (L2), проверяет IP-адрес назначения (`192.168.1.102`) в таблице маршрутизации и формирует новый кадр Ethernet для отправки через выходной интерфейс `GigabitEthernet0/1` в сеть `192.168.1.0/25`.

* **Destination MAC (MAC-адрес назначения):** `0003.E45A.5DC0` (сетевой интерфейс `PC2`)
* **Source MAC (MAC-адрес отправителя):** `0060.3EC0.6D02` (интерфейс `Gi0/1` маршрутизатора `R1`)

---

### Вопрос 4. Действия `PC0` при отправке пакета на `8.8.8.8` с пустой ARP-таблицей

После очистки ARP-таблицы (`arp -d`) `PC0` сравнивает IP-адрес назначения (`8.8.8.8`) со своим IP-адресом и маской (`255.255.255.0`) и понимает, что узел находится за пределами локальной сети, поэтому пакет нужно передать через шлюз по умолчанию (`192.168.0.1`).

Поскольку в ARP-кэше `PC0` нет записи о MAC-адресе шлюза `192.168.0.1`, узел приостанавливает отправку ICMP-пакета и генерирует **широковещательный ARP-запрос (ARP Request)** на адрес `FFFF.FFFF.FFFF` с вопросом: *«Who has 192.168.0.1? Tell 192.168.0.100»*. Коммутатор `SW1` рассылает этот запрос на все активные порты (кроме порта приёма), после чего `R1` отвечает одноадресным сообщением **ARP Reply** со своим MAC-адресом (`0060.3EC0.6D01`).

---

### Вопрос 5. Действия `R1` при получении ICMP-пакета для `8.8.8.8` (до настройки маршрутизации)

Маршрутизатор `R1` получает кадр от `PC0` на интерфейсе `GigabitEthernet0/0`, извлекает IPv4-пакет и ищет сеть назначения `8.8.8.8` в своей таблице маршрутизации (`show ip route`).

Так как статический маршрут по умолчанию (`0.0.0.0/0`) ещё не настроен, а в таблице маршрутизации `R1` присутствуют только непосредственно подключённые сети (`192.168.0.0/24`, `192.168.1.0/25`, `10.10.12.0/30`), подходящий маршрут отсутствует. В результате `R1` **отбрасывает (уничтожает) пакет** и отправляет обратно отправителю (`PC0`) сообщение **ICMP Destination Unreachable (Host Unreachable)**.

---

### Вопрос 6. Таблица маршрутизации `R2` после настройки основного и резервного маршрутов

```text
R2#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is 100.0.102.129 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       10.10.12.0/30 is directly connected, GigabitEthernet0/2
L       10.10.12.1/32 is directly connected, GigabitEthernet0/2
     100.0.0.0/8 is variably subnetted, 4 subnets, 2 masks
C       100.0.102.128/30 is directly connected, GigabitEthernet0/0
L       100.0.102.130/32 is directly connected, GigabitEthernet0/0
C       100.0.202.128/30 is directly connected, GigabitEthernet0/1
L       100.0.202.130/32 is directly connected, GigabitEthernet0/1
S    192.168.0.0/23 [1/0] via 10.10.12.2
S*   0.0.0.0/0 [1/0] via 100.0.102.129
```

**Пояснение:** В таблице маршрутизации отображается только основной маршрут по умолчанию через `ISP1` (`0.0.0.0/0 [1/0] via 100.0.102.129`), поскольку его административная дистанция (`AD = 1`) меньше, чем у плавающего статического маршрута через `ISP2` (`AD = 10`).

---

### Вопрос 7. Таблица маршрутизации `R2` после отключения основного канала (`GigabitEthernet0/0`)

```text
R2#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is 100.0.202.129 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       10.10.12.0/30 is directly connected, GigabitEthernet0/2
L       10.10.12.1/32 is directly connected, GigabitEthernet0/2
     100.0.0.0/8 is variably subnetted, 4 subnets, 2 masks
C       100.0.202.128/30 is directly connected, GigabitEthernet0/1
L       100.0.202.130/32 is directly connected, GigabitEthernet0/1
S    192.168.0.0/23 [1/0] via 10.10.12.2
S*   0.0.0.0/0 [10/0] via 100.0.202.129
```

**Пояснение:** После перевода интерфейса `GigabitEthernet0/0` в состояние `shutdown` основной маршрут через `100.0.102.129` стал недоступен и удалился из таблицы маршрутизации, а его место автоматически занял резервный (плавающий) маршрут через `ISP2`: `S* 0.0.0.0/0 [10/0] via 100.0.202.129`.
