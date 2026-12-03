# Отчет по лабораторной работе №N4
**Тема:** Тема работы Spanning Tree Protocol
**Выполнил:** Бологдин Кирики , Ишаков рулон ,  городыч сашка-539

## Топология

![Конечная топология сети](figures/image-1.png)

## Ответы на вопросы
1. вопрос
Часть интерфейсов между коммутаторами не работает, потому что они административно отключены командой shutdown -это стандартное исходное состояние портов в лабораторной топологии. На каждом конце такого соединения нужно ввести no shutdown.
2. вопрос
Если вывод показывает Po1(SU), Gi0/1(P) и Gi0/2(P), агрегированный канал находится в рабочем состоянии, а оба дочерних интерфейса включены в его состав. Локально канал готов передавать трафик, но корректная передача между коммутаторами пока не гарантируется: статический режим on не проверяет согласованность агрегации с соседним устройством. Если ответная сторона ещё не настроена, возможны потери кадров, петля коммутации и широковещательный шторм. Поэтому необходимо настроить соответствующий статический EtherChannel на втором коммутаторе.
.**show etherchannel summary**
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SD)           -      Gig0/1(D) Gig0/2(D)
**2.1 show etherchannel port-channel**
Port-channel1 is down, line protocol is down (disabled)
  Hardware is EtherChannel, address is 0040.0b39.c0b5 (bia 0040.0b39.c0b5)
  MTU 1500 bytes, BW 2000000 Kbit, DLY 1000 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Half-duplex, 2000Mb/s
  input flow-control is off, output flow-control is off
  Members in this channel: 
  ARP type: ARPA, ARP Timeout 04:00:00
  Last input 00:00:08, output 00:00:05, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue :0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     956 packets input, 193351 bytes, 0 no buffer
     Received 956 broadcasts, 0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored, 0 abort
     0 watchdog, 0 multicast, 0 pause input
     0 input packets with dribble condition detected
     2357 packets output, 263570 bytes, 0 underruns
     **2.2 show interfaces Po1**
     Port-channel1 is down, line protocol is down (disabled)
  Hardware is EtherChannel, address is 0040.0b39.c0b5 (bia 0040.0b39.c0b5)
  MTU 1500 bytes, BW 2000000 Kbit, DLY 1000 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Half-duplex, 2000Mb/s
  input flow-control is off, output flow-control is off
  Members in this channel: 
  ARP type: ARPA, ARP Timeout 04:00:00
  Last input 00:00:08, output 00:00:05, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue :0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     956 packets input, 193351 bytes, 0 no buffer
     Received 956 broadcasts, 0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored, 0 abort
     0 watchdog, 0 multicast, 0 pause input
     0 input packets with dribble condition detected
   3. вопрос
   SW1#**show etherchannel summary**
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           -      Gig0/1(P) Gig0/2(P) 
2      Po2(SD)           LACP   Fa0/1(I) Fa0/2(I) 
**SW1#show etherchannel port-channel**
                Channel-group listing:
                ----------------------

Group: 1
----------
                Port-channels in the group:
                ---------------------------

Port-channel: Po1
------------

Age of the Port-channel   = 00d:00h:26m:47s
Logical slot/port   = 2/1       Number of ports = 2
GC                  = 0x00000000      HotStandBy port = null
Port state          = Port-channel 
Protocol            =   PAGP
Port Security       = Disabled

Ports in the Port-channel:

Index   Load   Port     EC state        No of bits
------+------+------+------------------+-----------
**SW1#show interfaces Po2**
Port-channel2 is down, line protocol is down (disabled)
  Hardware is EtherChannel, address is 0007.ecec.a3b0 (bia 0007.ecec.a3b0)
  MTU 1500 bytes, BW 200000 Kbit, DLY 1000 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Half-duplex, 200Mb/s
  input flow-control is off, output flow-control is off
  Members in this channel: Fa0/1 ,Fa0/2 ,
  ARP type: ARPA, ARP Timeout 04:00:00
  Last input 00:00:08, output 00:00:05, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue :0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     956 packets input, 193351 bytes, 0 no buffer
     Received 956 broadcasts, 0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored, 0 abort
     0 watchdog, 0 multicast, 0 pause input
     0 input packets with dribble condition detected
     Агрегированный канал Po2 не сформирован, поскольку согласование LACP с соседним коммутатором ещё не завершено. Интерфейсы Fa0/1 и Fa0/2 административно включены, но не объединены в действующий агрегированный канал. Po2 пока не готов передавать трафик.
вопрос 4.1
https://github.com/ruslanisakov1/2026lab5/blob/main/actor.png
вопрос 4.2
Почему Partner пустой? Потому что противоположная сторона ещё не настроена в LACP и не отправляет LACPDU. SW1 знает только собственные параметры Actor; информации о Partner у неё нет, поэтому соответствующие поля содержат нули. После настройки LACP на втором устройстве Partner Information заполнится полученными от него данными.
вопрос 5.1
Не помешает. Номер channel-group имеет только локальное значение на каждом устройстве. LACP согласует канал по System ID, Key и Port ID, которые пары обменивают в LACPDU, а не по номеру группы. Поэтому SW1 с группой 2 и SW2 с группой 1 успешно образуют канал.
вопрос 5.2
SW2# show etherchannel port-channel
                Channel-group listing:
                ----------------------

Group: 1
----------
                Port-channels in the group:
                ---------------------------

Port-channel: Po1    (Primary Aggregator)
------------

Age of the Port-channel   = 00d:00h:02m:48s
Logical slot/port   = 2/1       Number of ports = 2
GC                  = 0x00000000      HotStandBy port = null
Port state          = Port-channel 
Protocol            =   LACP
Port Security       = Disabled

Ports in the Port-channel:

Index   Load   Port     EC state        No of bits
------+------+------+------------------+-----------
  0     00     Fa0/1    Passive            0
  0     00     Fa0/2    Passive            0
Time since last port bundled:    00d:00h:02m:12s    Fa0/2
Вопрос 6.1
SW1#show etherchannel summary
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 3
Number of aggregators:           3

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           -      Gig0/1(P) Gig0/2(P) 
2      Po2(SU)           LACP   Fa0/1(P) Fa0/2(P) 
3      Po3(SU)           PAgP   Fa0/3(P) Fa0/4(P) 
вопрос 6.2
SW1#show etherchannel port-channel
                Channel-group listing:
                ----------------------

Group: 1
----------
                Port-channels in the group:
                ---------------------------

Port-channel: Po1
------------

Age of the Port-channel   = 00d:00h:20m:33s
Logical slot/port   = 2/1       Number of ports = 2
GC                  = 0x00000000      HotStandBy port = null
Port state          = Port-channel 
Protocol            =   PAGP
Port Security       = Disabled

Ports in the Port-channel:

Index   Load   Port     EC state        No of bits
------+------+------+------------------+-----------
 --More-- 
%LINK-3-UPDOWN: Interface FastEthernet0/3, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/3, changed state to down

  0     00     Gig0/1   On                 0
  0     00     Gig0/2   On                 0
Time since last port bundled:    00d:00h:20m:33s    Gig0/2
Group: 2
----------
                Port-channels in the group:
                ---------------------------

Port-channel: Po2    (Primary Aggregator)
------------

Age of the Port-channel   = 00d:00h:20m:33s
Logical slot/port   = 2/2       Number of ports = 2
GC                  = 0x00000000      HotStandBy port = null
Port state          = Port-channel 
Protocol            =   LACP
Port Security       = Disabled

Ports in the Port-channel:

Index   Load   Port     EC state        No of bits
------+------+------+------------------+-----------
 --More--   0     00     Fa0/1    Active             0
  0     00     Fa0/2    Active             0
Time since last port bundled:    00d:00h:10m:38s    Fa0/2
Group: 3
----------
                Port-channels in the group:
                ---------------------------

Port-channel: Po3
------------

Age of the Port-channel   = 00d:00h:03m:17s
Logical slot/port   = 2/3       Number of ports = 2
GC                  = 0x00000000      HotStandBy port = null
Port state          = Port-channel 
Protocol            =   PAGP
Port Security       = Disabled

Ports in the Port-channel:

Index   Load   Port     EC state        No of bits
------+------+------+------------------+-----------
 --More-- SW1#  0     00     Fa0/3    Desirable-Sl       0
  0     00     Fa0/4    Desirable-Sl       0
Time since last port bundled:    00d:00h:01m:12s    Fa0/4
вопрос 7.1
interface Port-channel2
!
вопрос 7.2
interface FastEthernet0/1
 channel-group 2 mode active
!
interface FastEthernet0/2
 channel-group 2 mode active
!
вопрос 8
Настройки режима порта задаются на логическом интерфейсе Port-channel2, а не на Fa0/1 и Fa0/2. Поэтому конфигурация физических интерфейсов не изменилась. Коммутатор применяет trunk-настройки Port-channel2 ко всем портам, входящим в группу.
вопрос 9.1
На SW1 по умолчанию используется хеш по MAC-адресу источника SIC MAC
вопрос 9.2
все кадры от r1 пойдут по одному линку, а остальные линки будут не нагружены
вопрос 10
Я выбрал dst mac тк по умолчанию стоит sic mac поэтому большая часть трафика идет от r1 и у всех кадров один MAC адрес и поэтому хеш всегда одинаков и весь трафик идет олному линку агрегированного канала, остальные линки почти не нагружены.
AC-адреса получателей при этом разные, ведь трафик идёт к разным узлам. Поэтому dst-mac даёт разные значения хеша, и кадры распределяются по всем линкам LAG. Заодно сохраняется отказоустойчивость: если один линк упадёт, трафик пойдёт по оставшимся.
SW1#show etherchannel load-balance
EtherChannel Load-Balancing Operational State (dst-mac):
Non-IP: Destination MAC address
  IPv4: Destination MAC address
  IPv6: Destination MAC address
............................................................................................................................
