# Урок 100. OpenWrt: dnsmasq, odhcpd, firewall4, hotplug

В уроке 99 мы разобрали, как устроена OpenWrt: procd, ubus, UCI, netifd и LuCI. Теперь - службы, которые делают из неё домашний роутер: **dnsmasq** раздаёт адреса и отвечает на DNS, **odhcpd** обслуживает IPv6, **firewall4** строит файервол на nftables, а **hotplug** запускает скрипты при событиях вроде подъёма интерфейса. Все они настраиваются через UCI. Источники - документация OpenWrt (openwrt.org/docs) и опыт на OpenWrt 25.12.

## dnsmasq: DHCP и DNS для локальной сети

**dnsmasq** в OpenWrt совмещает две роли: **сервер DHCP для IPv4** (урок 29) и **DNS-сервер для локальной сети** - кэширующий пересыльщик запросов к вышестоящим резолверам (урок 62). Настройки - в `/etc/config/dhcp`:

- секция `dnsmasq` - общие настройки dnsmasq: локальный домен (`domain 'lan'`), файл аренд `/tmp/dhcp.leases`, откуда брать вышестоящие серверы (`/tmp/resolv.conf.d/resolv.conf.auto` - их туда записывает netifd, получив от провайдера по DHCP, PPPoE или DHCPv6 либо из настроек интерфейса), и защитные флаги;
- секция `dhcp 'lan'` - пул адресов для интерфейса `lan`: `start` (номер первого адреса в сети), `limit` (сколько адресов), `leasetime` (срок аренды);
- секции `host` - постоянные аренды: MAC-адрес, имя и закреплённый адрес.

Сам dnsmasq файлы UCI не читает: скрипт запуска переводит их в родной формат dnsmasq в `/var/etc/dnsmasq.conf.*` (урок 99). Имя, которое компьютер сообщил при получении адреса (`hostname`), dnsmasq сразу запоминает, и соседи находят компьютер по имени `имя.lan`; на имена `.lan` dnsmasq отвечает сам и наружу их не пересылает (`local=/lan/`).

## odhcpd: IPv6 в локальной сети

В IPv6 адреса раздаются иначе, чем в IPv4 (урок 31): роутер рассылает **объявления маршрутизатора** (Router Advertisement, RA) с префиксом сети, и устройства сами составляют себе адрес (SLAAC), а **DHCPv6** может выдавать адреса и параметры дополнительно. В OpenWrt этим занимается **odhcpd**; он сам читает свои настройки в тех же секциях `/etc/config/dhcp` (`ra`, `dhcpv6`, `ra_slaac`). Префиксы интерфейсам назначает не он, а netifd: делегированный провайдером префикс и собственный **ULA-префикс** роутера (случайный /48 из `fd00::/8`, частные адреса IPv6, урок 30) из `network.globals.ula_prefix` он режет на куски длиной `ip6assign` (опция интерфейса в `/etc/config/network`, у `lan` - 60) и назначает их интерфейсам. ULA назначается, пока задан `ula_prefix` (по умолчанию да), поэтому у устройств в LAN есть адреса из обоих префиксов - ULA и глобального, не считая адреса канала `fe80::`; по умолчанию odhcpd просит клиентов брать адреса ещё и по DHCPv6, так что адресов может быть и больше. odhcpd объявляет в RA по /64 от каждого куска - SLAAC работает только с /64.

## firewall4: файервол на nftables

**firewall4** (команда `fw4`) - файервол OpenWrt на nftables (урок 54); он заменил прежний firewall3 на iptables в версии 22.03. В `/etc/config/firewall` описывается не набор правил, а модель:

- **зоны** (`zone`) - группы интерфейсов с политиками для входящих на сам роутер (`input`), исходящих (`output`) и пересылаемых (`forward`) пакетов; по умолчанию зона `lan` всё разрешает, а зона `wan` отклоняет входящие (`REJECT`), отбрасывает пересылку (`DROP`) и включает маскарадинг (`masq`, урок 57);
- **пересылки** (`forwarding`) - между какими зонами можно пересылать: по умолчанию `lan -> wan`, а обратно нельзя;
- **правила** (`rule`) - исключения: разрешить или запретить конкретный трафик;
- **перенаправления** (`redirect`) - проброс портов (DNAT) снаружи внутрь.

fw4 сам читает эту модель из UCI и строит из неё таблицу nftables `inet fw4` со своими цепочками для каждой зоны (`input_lan`, `input_wan`, `forward_wan` и т.д.); после правки UCI её пересобирает `fw4 reload` (или `service firewall reload`). В зоне `wan` по умолчанию есть служебные исключения: ping, IGMP и MLD, продление аренды DHCP и DHCPv6, нужные сообщения ICMPv6 (часть из них пропускается и в LAN), а также пересылка IPsec (ESP и UDP 500) в LAN.

## hotplug: реакция на события

**hotplug** - механизм событий: когда поднимается или падает интерфейс, появляется сетевое устройство или вставлено устройство USB, программа `/sbin/hotplug-call` по очереди подключает (выполняет в sh) скрипты из каталога `/etc/hotplug.d/<подсистема>/` (`iface`, `net`, `usb` и другие). Для событий ядра (`net`, `usb` и т.п.) её вызывает procd по правилам `/etc/hotplug.json`, для событий интерфейсов (`iface`) - netifd, а события `dhcp`, `neigh`, `ntp` присылают через ubus dnsmasq и ntpd. Кнопки обычно обрабатывают отдельные скрипты `/etc/rc.button/`. Что случилось, скрипт узнаёт из переменных окружения: для `iface` netifd передаёт `ACTION` (`ifup`, `ifdown`, `ifupdate` и другие), `INTERFACE` (логический интерфейс, например `lan`) и `DEVICE` (устройство - только при `ifup` и `ifupdate`). Сама OpenWrt пользуется этим механизмом: например, скрипт `20-firewall` перезагружает правила файервола, когда интерфейс получает адрес.

![Службы роутера OpenWrt](img/owrt-services.png)

## Как это увидеть в Linux

Как и в уроке 99, вместо роутера - контейнер с OpenWrt 25.12, но теперь он подключён к своей сети Docker `hbh-lan100`, где есть и "компьютер" `pc1` - контейнер busybox. Сеть Docker здесь играет роль кабеля LAN: OpenWrt включает свой `eth0` в мост `br-lan`, и `pc1` получает адрес по DHCP от dnsmasq. Мы посмотрим, что dnsmasq получает из UCI, выдадим `pc1` постоянный адрес, заглянем в odhcpd, добавим и уберём правило firewall4 и поймаем события hotplug. Контейнер OpenWrt, как и в уроке 99, получает только право настраивать сеть, без `--privileged`, а песочница ujail в нём отключена. Пересылку IPv6 на настоящем роутере OpenWrt включает сама при загрузке, а в контейнере параметры ядра доступны только для чтения, поэтому мы задаём её при запуске (`--sysctl`). Нужны Docker и права sudo; скачиваются образы `openwrt/rootfs` (около 6 МБ) и `busybox` (около 2 МБ). Всё, что опыт меняет внутри OpenWrt, исчезает вместе с контейнером в конце.

Создай файл `owrt-services.sh` и запусти `bash owrt-services.sh`:
```
set -u
command -v docker >/dev/null || { echo "нужен Docker: sudo apt install docker.io"; exit 1; }
case $(uname -m) in
  x86_64) tag=x86-64-openwrt-25.12 ;;  aarch64|arm64) tag=armsr-armv8-openwrt-25.12 ;;
  *) echo "нет образа OpenWrt для $(uname -m)"; exit 1 ;;
esac
c=hbh-owrt100; pc=hbh-pc100; net=hbh-lan100
cleanup() { sudo docker rm -f $c $pc >/dev/null 2>&1; sudo docker network rm $net >/dev/null 2>&1; }
trap cleanup EXIT
cleanup
# своя сеть Docker hbh-lan100 - "кабель" LAN: в ней роутер OpenWrt и компьютер pc1 (busybox)
sudo docker network create $net >/dev/null || exit 1
# только права на сеть, без --privileged: иначе procd в контейнере поменял бы параметры ядра самой машины (kernel.panic и др.);
# пересылку IPv6 включаем сразу (это настройка сети самого контейнера); песочнице ujail этих прав мало, поэтому в учебном контейнере она отключается, а потом exec делает procd процессом 1
sudo docker run -d --cap-add NET_ADMIN --cap-add NET_RAW --sysctl net.ipv6.conf.all.forwarding=1 --sysctl net.ipv6.conf.default.forwarding=1 --network $net --name $c openwrt/rootfs:$tag sh -c 'mv /sbin/ujail /sbin/ujail.off; exec /sbin/init' >/dev/null || exit 1
sudo docker run -d --network $net --cap-add NET_ADMIN --name $pc busybox:1.37 sleep 600 >/dev/null || exit 1
for k in $(seq 30); do sudo docker exec $c ubus call network.interface.lan status >/dev/null 2>&1 && break; sleep 1; done; sleep 3
ow() { sudo docker exec -i $c sh -s; }   # команды внутри OpenWrt
mac=$(sudo docker exec $pc cat /sys/class/net/eth0/address)
dhcp() { sudo docker exec $pc udhcpc -i eth0 -n -q -x hostname:pc1 -s /bin/true 2>&1 | grep -o 'lease of .*obtained.*' | cut -d, -f1; }
echo '--- 1. dnsmasq: DHCP and DNS for the LAN'
ow <<'EOF'
for k in $(seq 30); do grep -qs '^dhcp-range' /var/etc/dnsmasq.conf.* && break; sleep 1; done   # ждём, пока dnsmasq получит настройки lan
uci show dhcp.lan | grep -E 'start|limit|leasetime|dhcpv4' | sed 's/^/  uci: /'
grep -h '^dhcp-range' /var/etc/dnsmasq.conf.* | sed 's/^/  generated for dnsmasq: /'
EOF
echo "  pc1 asks for an address: $(dhcp)"
ow <<'EOF'
sleep 1; awk '{print "  /tmp/dhcp.leases: " $3 " " $4 " (MAC " $2 ")"}' /tmp/dhcp.leases
echo "  nslookup pc1.lan -> $(nslookup pc1.lan 127.0.0.1 2>/dev/null | awk '/^Address: / {print $2}' | head -1)"
EOF
echo '  a static lease through UCI:'
ow <<EOF
uci add dhcp host >/dev/null; uci set dhcp.@host[-1].name='pc1'; uci set dhcp.@host[-1].mac='$mac'; uci set dhcp.@host[-1].ip='192.168.1.50'
uci commit dhcp; reload_config; sleep 2
grep -h '^dhcp-host' /var/etc/dnsmasq.conf.* | sed 's/^/    generated: /'
EOF
echo "    pc1 asks again: $(dhcp)"
echo '--- 2. odhcpd: IPv6 for the LAN (router advertisements and DHCPv6)'
ow <<'EOF'
uci show dhcp.lan | grep -E '\.(ra|dhcpv6|ra_slaac)=' | sed 's/^/  uci: /'
echo "  netifd gave br-lan a piece of the ULA prefix $(uci get network.globals.ula_prefix): $(ip -6 addr show br-lan | awk '/inet6 fd.*::1\// {print $2}')"
echo "  odhcpd sees it as: $(ubus call dhcp ipv6ra | jsonfilter -e '@.interfaces["br-lan"][0].prefix')/$(ubus call dhcp ipv6ra | jsonfilter -e '@.interfaces["br-lan"][0].length') (the router address and the length of the piece; RA announces a /64 from it)"
EOF
echo '--- 3. firewall4: zones in UCI, rules in nftables'
ow <<'EOF'
for z in 0 1; do echo "  zone $(uci get firewall.@zone[$z].name): input $(uci get firewall.@zone[$z].input), forward $(uci get firewall.@zone[$z].forward)$( [ "$(uci -q get firewall.@zone[$z].masq)" = 1 ] && echo ', masq')"; done
echo "  forwarding: $(uci get firewall.@forwarding[0].src) -> $(uci get firewall.@forwarding[0].dest)"
nft list chain inet fw4 input | grep -E 'policy|br-lan|handle_reject' | sed 's/^\t*/  nft input: /'
uci add firewall rule >/dev/null; uci set firewall.@rule[-1].name='Block-2222'; uci set firewall.@rule[-1].src='lan'
uci set firewall.@rule[-1].proto='tcp'; uci set firewall.@rule[-1].dest_port='2222'; uci set firewall.@rule[-1].target='REJECT'
uci commit firewall; fw4 -q reload
nft list chain inet fw4 input_lan | grep 2222 | sed 's/^\t*/  after uci + fw4 reload, input_lan: /'
uci delete firewall.@rule[-1]; uci commit firewall; fw4 -q reload
EOF
echo '--- 4. hotplug: a script that runs when an interface goes up or down'
ow <<'EOF'
printf '#!/bin/sh\nlogger -t hbh-hotplug "$ACTION $INTERFACE (device $DEVICE)"\n' > /etc/hotplug.d/iface/99-hbh
ifdown lan; sleep 2; ifup lan; sleep 3
logread -e hbh-hotplug | sed -E 's/.*hbh-hotplug(\[[0-9]+\])?: /  log: /'
rm /etc/hotplug.d/iface/99-hbh
EOF
echo '--- cleanup'
cleanup; trap - EXIT
echo "  left: $(sudo docker ps -aq --filter name=^$c$ --filter name=^$pc$ | wc -l) containers, $(sudo docker network ls -q --filter name=$net | wc -l) networks"
```

Вот что получилось (образ `openwrt/rootfs:armsr-armv8-openwrt-25.12` в Docker на Mac с процессором ARM; на компьютере x86 скрипт возьмёт `x86-64-openwrt-25.12`):
```
--- 1. dnsmasq: DHCP and DNS for the LAN
  uci: dhcp.lan.start='100'
  uci: dhcp.lan.limit='150'
  uci: dhcp.lan.leasetime='12h'
  uci: dhcp.lan.dhcpv4='server'
  generated for dnsmasq: dhcp-range=set:lan,192.168.1.100,192.168.1.249,255.255.255.0,12h
  pc1 asks for an address: lease of 192.168.1.162 obtained from 192.168.1.1
  /tmp/dhcp.leases: 192.168.1.162 pc1 (MAC 06:f8:09:b3:2b:27)
  nslookup pc1.lan -> 192.168.1.162
  a static lease through UCI:
    generated: dhcp-host=06:f8:09:b3:2b:27,192.168.1.50,pc1
    pc1 asks again: lease of 192.168.1.50 obtained from 192.168.1.1
--- 2. odhcpd: IPv6 for the LAN (router advertisements and DHCPv6)
  uci: dhcp.lan.dhcpv6='server'
  uci: dhcp.lan.ra='server'
  uci: dhcp.lan.ra_slaac='1'
  netifd gave br-lan a piece of the ULA prefix fd87:9d82:fcfb::/48: fd87:9d82:fcfb::1/60
  odhcpd sees it as: fd87:9d82:fcfb::1/60 (the router address and the length of the piece; RA announces a /64 from it)
--- 3. firewall4: zones in UCI, rules in nftables
  zone lan: input ACCEPT, forward ACCEPT
  zone wan: input REJECT, forward DROP, masq
  forwarding: lan -> wan
  nft input: type filter hook input priority filter; policy drop;
  nft input: iifname "br-lan" jump input_lan comment "!fw4: Handle lan IPv4/IPv6 input traffic"
  nft input: jump handle_reject
  after uci + fw4 reload, input_lan: tcp dport 2222 counter packets 0 bytes 0 jump handle_reject comment "!fw4: Block-2222"
--- 4. hotplug: a script that runs when an interface goes up or down
  log: ifdown lan (device )
  log: ifup lan (device br-lan)
--- cleanup
  left: 0 containers, 0 networks
```

Разберём.

**Шаг 1: dnsmasq.** Из UCI `start 100` и `limit 150` скрипт запуска сделал строку `dhcp-range` с адресами от `.100` до `.249` и сроком 12 часов. `pc1` получил адрес из этого пула, аренда записалась в `/tmp/dhcp.leases` вместе с именем `pc1`, и имя `pc1.lan` сразу стало разрешаться. Затем мы добавили в UCI секцию `host` с MAC-адресом `pc1`: после `reload_config` она превратилась в строку `dhcp-host`, и при следующем запросе `pc1` получил закреплённый адрес `192.168.1.50`.

**Шаг 2: odhcpd.** RA и DHCPv6 для `lan` включены в режиме сервера. netifd выдал `br-lan` кусок /60 из ULA-префикса роутера и адрес `::1` в нём; odhcpd показывает этот адрес и длину куска, а в RA объявляет его первую /64. Провайдера у контейнера нет, поэтому глобального префикса нет и маршрута по умолчанию в RA роутер не объявляет.

**Шаг 3: firewall4.** Зоны и пересылка - как по умолчанию. В nftables у главной цепочки `input` политика `drop`, пакеты с `br-lan` уходят в цепочку зоны `input_lan`, а всё, что не разобрано зонами, в конце уходит в `handle_reject` и отклоняется. Перехода для `wan` здесь нет: у контейнера нет интерфейса `wan`. Мы добавили правило "отклонять TCP на порт 2222 из `lan`" в UCI, и после `fw4 reload` оно появилось в `input_lan` уже на языке nftables, с комментарием-именем `Block-2222`; потом мы его удалили.

**Шаг 4: hotplug.** Наш скрипт в `/etc/hotplug.d/iface/` записал в системный журнал оба события: `ifdown lan` (при `ifdown` netifd устройство не передаёт) и `ifup lan` с устройством `br-lan`.

В конце: оба контейнера и сеть удалены.

## Безопасность: службы роутера смотрят в две стороны

Принцип: **у роутера две стороны - доверенная LAN и интернет, и каждая служба должна отвечать только той стороне, для которой она нужна**. Модель зон firewall4 и флаги dnsmasq по умолчанию это и делают; ошибки обычно появляются, когда настройки меняют.

Как защищаться:

- **не открывать зону `wan` без необходимости** (по умолчанию она закрыта, кроме служебных исключений; среди них пересылка IPsec в LAN - если IPsec не нужен, её стоит проверить): каждое правило `ACCEPT` с `src wan` и каждый проброс порта (`redirect`) - служба, доступная всему интернету (урок 57);
- **DNS - только для своих**: флаг `localservice` в dnsmasq (включён по умолчанию) отвечает только на запросы из подключённых сетей; открытый всем DNS-сервер используют в атаках усиления (урок 65);
- **защита от DNS rebinding**: флаг `rebind_protection` (включён по умолчанию) отбрасывает ответы внешних DNS с частными адресами - это мешает чужому сайту через DNS добраться до роутера и устройств LAN (адреса `127.0.0.0/8` по умолчанию разрешены, а клиент, который ходит в DNS мимо dnsmasq, например через DoH, этой защиты не получает);
- **постоянные аренды и имена - не защита**: MAC-адрес и имя `hostname` сообщает сам клиент, их легко подделать - например, назваться чужим именем и получать запросы к нему; поэтому OpenWrt по умолчанию не принимает имена вроде `localhost` и `wpad`;
- **скрипты hotplug работают от root** при каждом событии: класть туда можно только проверенный код.

## Итог

- dnsmasq - DHCP для IPv4 и DNS для LAN; настройки в `/etc/config/dhcp` (`start`, `limit`, `leasetime`, секции `host`), скрипт запуска переводит их в конфигурацию dnsmasq; имена клиентов доступны как `имя.lan`.
- odhcpd - IPv6 в LAN: объявления маршрутизатора (SLAAC, по /64) и DHCPv6; куски префиксов (от провайдера и ULA) интерфейсам назначает netifd.
- firewall4 сам читает модель UCI (зоны, пересылки, правила, перенаправления) и строит таблицу nftables `inet fw4`; по умолчанию `wan` закрыт для входящих, кроме служебных исключений, `lan -> wan` разрешено с маскарадингом.
- hotplug-call подключает скрипты из `/etc/hotplug.d/<подсистема>/`; вызывает его procd (события ядра и сообщения dnsmasq, ntpd) или netifd (интерфейсы, переменные `ACTION`, `INTERFACE`, `DEVICE`).

## Что почитать

- Документация OpenWrt (openwrt.org/docs): DHCP and DNS configuration (/etc/config/dhcp); odhcpd; Firewall configuration (/etc/config/firewall) и firewall4; Hotplug.
- `man dnsmasq`: `--dhcp-range`, `--dhcp-host`, `--stop-dns-rebind`, `--local-service`.
