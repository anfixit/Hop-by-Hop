# Урок 101. Весь трафик домашней сети через sing-box на OpenWrt

В уроке 97 sing-box в режиме tun забирал трафик одного устройства. На роутере та же идея работает для всей домашней сети: устройства ничего не настраивают, а роутер сам отправляет их соединения и запросы DNS через прокси. В этом уроке соберём такую схему из того, что уже разобрали: sing-box из пакетов OpenWrt как служба procd (урок 99), его настройки в UCI, зона firewall4 для tun и dnsmasq (урок 100), перехват DNS и FakeIP (урок 97). Источники - документация sing-box и OpenWrt и опыт на OpenWrt 25.12 с sing-box 1.13.21 из её пакетов.

## Как это устроено

Устройство в домашней сети отправляет пакеты на свой шлюз - роутер. Дальше:

1. **Маршрутизация.** sing-box с `auto_route` добавляет на роутере правила `ip rule` (урок 48) и свою таблицу 2022 с маршрутом по умолчанию в tun (урок 97) - отдельные правила и для пакетов, пришедших с других интерфейсов (пересылаемых из LAN), и для собственных пакетов роутера, у которых ещё не выбран адрес отправителя (программа, привязанная к адресу или интерфейсу WAN, идёт мимо - так сам sing-box с `auto_detect_interface` отправляет свои соединения наружу, урок 97). Поэтому всё, что шло бы в интернет по маршруту по умолчанию, уходит в tun. Узкие маршруты основной таблицы - локальная сеть и подсеть самого WAN - работают мимо tun; исключение - запросы DNS (порт 53): в эти сети они тоже идут в tun. А пакеты к адресам самого роутера (например, вопрос устройства к dnsmasq) раньше всех правил sing-box доставляет таблица `local`.
2. **firewall4.** Пересылка из LAN в интерфейс tun - это пересылка между зонами, и firewall4 должен её разрешить: интерфейсу tun нужна своя **зона** и **пересылка** `lan -> зона tun`, иначе пакет попадёт в `handle_reject` (урок 100). А со стеком `system` (и `mixed`) sing-box отдаёт TCP-соединения ядру роутера: возвращает их пакеты обратно в tun, адресовав своему порту на роутере, и ядро принимает их как новые входящие соединения из `sbtun0` - поэтому зоне tun нужен ещё `input ACCEPT`. Со стеком `gvisor` это не нужно.
3. **DNS.** Устройства спрашивают DNS у роутера (dnsmasq), dnsmasq пересылает вопросы вышестоящему серверу провайдера, но этот запрос уходит с роутера по маршруту по умолчанию - в tun, где правило `hijack-dns` перехватывает его в DNS sing-box. Тот отвечает адресом FakeIP или спрашивает удалённый DNS через прокси (`detour`). Провайдер этих вопросов не видит - пока sing-box работает: без него dnsmasq отправит их провайдеру напрямую.
4. **Соединения.** Устройство подключается к адресу FakeIP; sing-box возвращает имя и передаёт соединение прокси, который сам разрешает имя (урок 97).
5. **Без обхода.** Сам sing-box не мешает трафику пойти напрямую, если он остановлен или упал: при остановке он убирает свои правила, при падении исчезает `sbtun0`, и маршрут снова ведёт в WAN. `strict_route` закрывает сети, которые tun не обслуживает (например, IPv6), но выключателем не служит: он действует, только пока стоят его правила (после остановки их нет, после падения они остаются до перезапуска). На роутере у него есть цена: запрет IPv6 действует и между роутером и LAN - DNS и LuCI по IPv6 для устройств перестают работать. Настоящий "выключатель" делают в firewall4: убирают пересылку `lan -> wan`, и из LAN наружу остаётся один путь - через зону tun. Но собственный трафик роутера при остановке sing-box всё равно пойдёт напрямую, а это и **все вопросы DNS сети**: их пересылает dnsmasq. Поэтому добавляют ещё правило firewall4, которое не выпускает DNS роутера через WAN; в нашей настройке sing-box оно не мешает: сам он ходит к удалённому DNS через прокси, а сервер прокси задан адресом. Если бы адрес сервера прокси sing-box узнавал по имени через обычный DNS напрямую, правило закрыло бы и этот запрос - тогда нужен IP сервера или DNS через DoH/DoT.

Документация sing-box для Linux рекомендует ещё режим `auto_redirect`: TCP-соединения перенаправляются правилами nftables (UDP по-прежнему идёт через tun), это быстрее и меньше конфликтует с сетями Docker. На OpenWrt sing-box в этом режиме сам добавляет свои правила в firewall4 (файл в `/etc/nftables.d/`) - зона не нужна, но программа сама меняет межсетевой экран, и это стоит понимать. Мы показываем базовый вариант: в нём хорошо видны правила маршрутизации и зона firewall4.

## sing-box как служба OpenWrt

Пакет `sing-box` из репозитория OpenWrt ставит программу, скрипт запуска procd и настройки в UCI:

- `/etc/config/sing-box`: `enabled` (по умолчанию `0` - служба не стартует, пока её не включат), `user` (по умолчанию отдельный пользователь `sing-box`; для режима tun нужен `root` - так написано и в скрипте запуска), `conffile` (путь к JSON-настройкам sing-box), `workdir`, а также `ifaces` - интерфейсы, при подъёме которых службу перезапустить;
- `/etc/init.d/sing-box`: служба procd с `respawn` и триггером перезагрузки на изменение `/etc/config/sing-box` (срабатывает от `reload_config` или LuCI); изменения самого JSON подхватывает `service sing-box reload`;
- сами настройки sing-box - обычный JSON в `/etc/sing-box/config.json`.

Версия sing-box в пакетах OpenWrt обычно отстаёт от свежего выпуска: в нашем снимке ветки 25.12 это 1.13.21, а в уроках 96-97 мы работали с 1.14.5. Формат настроек в этом опыте у обеих версий одинаковый.

![Трафик LAN через sing-box на роутере](img/router.png)

## Как это увидеть в Linux

Опыт снова в Docker, как в уроках 99-100, но теперь у роутера две сети. **LAN** - сеть `hbh-lan101` с компьютером `pc1` (busybox). **"Интернет"** - сеть `hbh-wan101` (`172.30.0.0/24`), где работают сайт `site.example` (`172.30.0.20`, отвечает, с какого адреса к нему пришли) и прокси (`172.30.0.10`, sing-box 1.14.5 с входом SOCKS и DNS-сервером, который отвечает через DNS Docker). WAN роутера мы настраиваем через UCI со статическим адресом `172.30.0.2/30`: маска узкая нарочно, чтобы сайт и прокси были не в подсети WAN, а "где-то в интернете" за шлюзом - иначе, как говорилось в уроке 97, маршрут в подсеть WAN шёл бы мимо tun. "DNS провайдера" - `203.0.113.53`; такого сервера нет. Имя сайта - в зоне `.example`, а не `.test`: dnsmasq в OpenWrt (с настройкой `boguspriv`, она включена по умолчанию) сам отвечает "нет такого имени" на служебные зоны из файла `/usr/share/dnsmasq/rfc6761.conf` - на имена в `.test` и поддомены `.localhost` (RFC 6761), а также в `.local`, `.onion` и других; для `.example` RFC 6761 такого не требует.

Роутер получает права настраивать сеть и устройство `/dev/net/tun` (для режима tun), без `--privileged`. sing-box ставится из пакетов OpenWrt командой `apk add`, поэтому опыту нужен интернет. Нужны Docker, права sudo и модуль ядра tun; скачиваются образы `openwrt/rootfs`, `busybox` и `ghcr.io/sagernet/sing-box:v1.14.5`; в конце всё удаляется.

Создай файл `owrt-singbox.sh` и запусти `bash owrt-singbox.sh`:
```
set -u
command -v docker >/dev/null || { echo "нужен Docker: sudo apt install docker.io"; exit 1; }
[ -c /dev/net/tun ] || { echo "нет /dev/net/tun: sudo modprobe tun"; exit 1; }
case $(uname -m) in
  x86_64) tag=x86-64-openwrt-25.12 ;;  aarch64|arm64) tag=armsr-armv8-openwrt-25.12 ;;
  *) echo "нет образа OpenWrt для $(uname -m)"; exit 1 ;;
esac
r=hbh-router; pc=hbh-pc1; px=hbh-proxy; site=hbh-site; lan=hbh-lan101; wan=hbh-wan101
d=$(mktemp -d); chmod 755 "$d"
cleanup() { sudo docker rm -f $r $pc $px $site >/dev/null 2>&1; sudo docker network rm $lan $wan >/dev/null 2>&1; rm -rf "$d"; }
trap cleanup EXIT
sudo docker rm -f $r $pc $px $site >/dev/null 2>&1; sudo docker network rm $lan $wan >/dev/null 2>&1
# "интернет": сеть Docker 172.30.0.0/24 с сайтом site.example (172.30.0.20) и прокси (172.30.0.10)
mkdir -p "$d/www/cgi-bin"
printf '#!/bin/sh\necho "Content-Type: text/plain"\necho\na=${REMOTE_ADDR#[}; a=${a%%]}; echo "you came from ${a#::ffff:}"\n' > "$d/www/cgi-bin/ip"; chmod 755 "$d/www/cgi-bin/ip"
cat > "$d/proxy.json" <<'EOF'
{ "inbounds": [ { "type": "socks", "tag": "in", "listen": "0.0.0.0", "listen_port": 1080 },
                { "type": "direct", "tag": "dns-in", "listen": "0.0.0.0", "listen_port": 53 } ],
  "outbounds": [ { "type": "direct", "tag": "direct" } ],
  "route": { "rules": [ { "inbound": [ "dns-in" ], "action": "hijack-dns" } ] } }
EOF
sudo docker network create --subnet 172.30.0.0/24 $wan >/dev/null && sudo docker network create $lan >/dev/null || { echo "не удалось создать сети Docker (возможно, 172.30.0.0/24 уже занята)"; exit 1; }
sudo docker run -d --name $site --network $wan --ip 172.30.0.20 --network-alias site.example -v "$d/www:/www:ro" busybox:1.37 httpd -f -h /www >/dev/null
sudo docker run -d --name $px --network $wan --ip 172.30.0.10 -v "$d/proxy.json:/etc/sing-box/config.json:ro" ghcr.io/sagernet/sing-box:v1.14.5 run -c /etc/sing-box/config.json >/dev/null
# роутер OpenWrt: LAN - сеть $lan, WAN - сеть $wan; права только на сеть и устройство tun (урок 99)
sudo docker run -d --cap-add NET_ADMIN --cap-add NET_RAW --device /dev/net/tun --sysctl net.ipv6.conf.all.forwarding=1 \
  --network $lan --name $r openwrt/rootfs:$tag sh -c 'mv /sbin/ujail /sbin/ujail.off; exec /sbin/init' >/dev/null || exit 1
sudo docker network connect --ip 172.30.0.2 $wan $r
sudo docker run -d --name $pc --network $lan --cap-add NET_ADMIN busybox:1.37 sleep 3600 >/dev/null
for k in $(seq 30); do sudo docker exec $r ubus call network.interface.lan status >/dev/null 2>&1 && break; sleep 1; done; sleep 3
ow() { sudo docker exec -i $r sh -s; }   # команды внутри роутера
pcx() { sudo docker exec $pc sh -c "$1" 2>&1; }   # команды на компьютере pc1
echo '--- 1. the router: WAN by UCI, sing-box from the OpenWrt packages'
ow <<'EOF'
uci set network.wan=interface; uci set network.wan.device=eth1; uci set network.wan.proto=static
uci set network.wan.ipaddr=172.30.0.2/30; uci set network.wan.gateway=172.30.0.1; uci add_list network.wan.dns=203.0.113.53
uci commit network; reload_config; sleep 5
echo "  wan: $(ip -4 -o addr show eth1 | awk '{print $4}'), default via $(ip route | awk '/default/ {print $3}'), provider DNS $(uci get network.wan.dns)"
apk update >/dev/null 2>&1; apk add sing-box >/dev/null 2>&1 || { echo "  не удалось поставить sing-box (нужен интернет)"; exit 1; }
echo "  $(sing-box version | head -1); package files: $(apk info -L sing-box 2>/dev/null | grep -E '^(etc|usr)' | tr '\n' ' ')"
EOF
L=$(pcx 'udhcpc -i eth0 -n -q -x hostname:pc1 -s /bin/true' | grep -o 'lease of [0-9.]*' | cut -d' ' -f3)
pcx "ip addr flush dev eth0; ip addr add $L/24 dev eth0; ip route add default via 192.168.1.1; echo nameserver 192.168.1.1 > /etc/resolv.conf" >/dev/null
echo "  pc1 got $L from the router's DHCP; its gateway and DNS: 192.168.1.1"
echo '--- 2. pc1 without sing-box on the router'
echo "  nslookup site.example: $(pcx 'nslookup site.example' | grep -E 'Address: [0-9]|timed out|can.t find|no servers' | tail -1)"
echo "  wget http://172.30.0.20/cgi-bin/ip: $(pcx 'wget -q -T 5 -O - http://172.30.0.20/cgi-bin/ip')"
echo '--- 3. sing-box on the router: tun, FakeIP, DNS through the proxy, everything else to the proxy'
cat > "$d/router.json" <<'EOF'
{ "log": { "level": "info", "timestamp": false },
  "dns": { "servers": [ { "type": "tcp", "tag": "remote", "server": "172.30.0.10", "detour": "proxy" },
                        { "type": "fakeip", "tag": "fake", "inet4_range": "198.18.0.0/15" } ],
           "rules": [ { "query_type": [ "A", "AAAA" ], "server": "fake" } ], "final": "remote", "strategy": "ipv4_only" },
  "inbounds": [ { "type": "tun", "tag": "tun-in", "interface_name": "sbtun0", "address": [ "172.19.0.1/30" ],
                  "auto_route": true, "strict_route": true, "stack": "system" } ],
  "outbounds": [ { "type": "socks", "tag": "proxy", "server": "172.30.0.10", "server_port": 1080 },
                 { "type": "direct", "tag": "direct" } ],
  "route": { "rules": [ { "action": "sniff" }, { "protocol": "dns", "action": "hijack-dns" } ],
             "final": "proxy", "auto_detect_interface": true, "default_domain_resolver": "remote" } }
EOF
sudo docker cp "$d/router.json" $r:/etc/sing-box/config.json
ow <<'EOF'
out=$(sing-box check -c /etc/sing-box/config.json 2>&1) && echo "  sing-box check: ok" || echo "  sing-box check: $(echo "$out" | head -1)"
# зона firewall4 для tun: пересылка из LAN в tun, входящие из tun (стек system отдаёт соединения через ядро роутера)
uci add firewall zone >/dev/null; uci set firewall.@zone[-1].name=proxy; uci add_list firewall.@zone[-1].device=sbtun0
uci set firewall.@zone[-1].input=ACCEPT; uci set firewall.@zone[-1].output=ACCEPT; uci set firewall.@zone[-1].forward=REJECT
uci add firewall forwarding >/dev/null; uci set firewall.@forwarding[-1].src=lan; uci set firewall.@forwarding[-1].dest=proxy
# и убираем пересылку lan -> wan: из LAN наружу теперь только через tun, даже если sing-box остановится
for k in $(uci show firewall | sed -nE "s/^firewall\.@forwarding\[([0-9]+)\]\.dest='wan'$/\1/p" | sort -rn); do
  [ "$(uci -q get firewall.@forwarding[$k].src)" = lan ] && uci delete firewall.@forwarding[$k]; done
uci commit firewall; fw4 -q reload
echo "  firewall forwardings: $(uci show firewall | grep -E '@forwarding.*\.(src|dest)=' | sed -E "s/.*\.(src|dest)='([a-z]+)'/\2/" | tr '\n' ' ' | sed -E 's/([a-z]+) ([a-z]+) /\1 -> \2; /g')"
uci set sing-box.main.enabled=1; uci set sing-box.main.user=root; uci commit sing-box   # root - для режима tun
service sing-box start; sleep 4
echo "  procd: sing-box running $(ubus call service list '{"name":"sing-box"}' | jsonfilter -e '@["sing-box"].instances["sing-box.main"].running'), respawn $(ubus call service list '{"name":"sing-box"}' | jsonfilter -e '@["sing-box"].instances["sing-box.main"].respawn' | tr -d ' \n')"
echo "  ip rule: $(ip rule | grep -c 2022) rules to table 2022; route to 172.30.0.20 from LAN: $(ip route get 172.30.0.20 from 192.168.1.100 iif br-lan | grep -o 'dev [a-z0-9]*')"
EOF
echo '--- 4. pc1 with sing-box on the router (nothing changed on pc1)'
echo "  nslookup site.example: $(pcx 'nslookup site.example' | grep -E 'Address: [0-9]|timed out|can.t find|no servers' | tail -1)"
echo "  wget http://site.example/cgi-bin/ip: $(pcx 'wget -q -T 5 -O - http://site.example/cgi-bin/ip')"
echo "  wget http://172.30.0.20/cgi-bin/ip: $(pcx 'wget -q -T 5 -O - http://172.30.0.20/cgi-bin/ip')"
ow <<'EOF'
logread -e sing-box | grep -vE ':123( |$)' | grep -oE 'inbound/tun\[tun-in\]: inbound connection from 192\.168\.1\.[0-9]+|outbound/socks\[proxy\]: outbound connection to [a-z0-9.:]+|dns: exchanged A site\.example\. .*' | sed -E 's/from 192\.168\.1\.[0-9]+/from pc1/' | sort | uniq -c | sed -E 's/^ *([0-9]+) /  sing-box log (\1x): /'
EOF
echo '--- 5. sing-box stops: pc1 cannot go around the proxy, but the router itself can'
ow <<'EOF'
service sing-box stop; sleep 2
echo "  ip rule to table 2022 after stop: $(ip rule | grep -c 2022)"
# счётчик пакетов DNS (UDP), которые действительно уходят с роутера в WAN (после всех правил firewall4)
nft add table inet hbhcnt; nft add chain inet hbhcnt post '{ type filter hook postrouting priority 300; }'
nft add rule inet hbhcnt post oifname eth1 udp dport 53 counter
EOF
dnsn() { ow <<'EOF'
nft list chain inet hbhcnt post | grep -oE 'packets [0-9]+' | cut -d' ' -f2
EOF
}
echo "  wget http://172.30.0.20/cgi-bin/ip: $(pcx 'wget -q -T 5 -O - http://172.30.0.20/cgi-bin/ip' | head -1)"
echo "  nslookup site.example: $(pcx 'nslookup site.example' | grep -E 'Address: [0-9]|timed out|can.t find|no servers' | tail -1)   (old FakeIP from the dnsmasq cache)"
b=$(dnsn); pcx 'nslookup other.example' >/dev/null
echo "  nslookup other.example: DNS packets from the router to the provider via WAN: $(( $(dnsn) - b ))"
ow <<'EOF'
# защита: роутеру нельзя слать DNS через WAN мимо tun (правило без src - для собственного трафика роутера)
uci add firewall rule >/dev/null; uci set firewall.@rule[-1].name=no-dns-via-wan; uci set firewall.@rule[-1].dest=wan
uci set firewall.@rule[-1].proto='tcp udp'; uci set firewall.@rule[-1].dest_port=53; uci set firewall.@rule[-1].target=REJECT
uci commit firewall; fw4 -q reload
echo "  fw4 put the rule into the chain: $(nft list chain inet fw4 output_wan 2>/dev/null | grep -o 'no-dns-via-wan' | head -1)"
EOF
b=$(dnsn); pcx 'nslookup third.example' >/dev/null
echo "  with the rule: nslookup third.example -> new DNS packets via WAN: $(( $(dnsn) - b ))"
ow <<'EOF'
service sing-box start; sleep 4
EOF
echo "  after start: $(pcx 'wget -q -T 5 -O - http://172.30.0.20/cgi-bin/ip')"
echo "  FakeIP after restart: new.example -> $(pcx 'nslookup new.example' | grep -oE 'Address: [0-9.]+' | tail -1 | cut -d' ' -f2), site.example (dnsmasq cache) -> $(pcx 'nslookup site.example' | grep -oE 'Address: [0-9.]+' | tail -1 | cut -d' ' -f2)"
echo "  wget http://site.example/cgi-bin/ip: $(pcx 'wget -q -T 5 -O - http://site.example/cgi-bin/ip' | head -1)"
echo '--- cleanup'
cleanup; trap - EXIT
echo "  left: $(sudo docker ps -aq --filter name=$r --filter name=$pc --filter name=$px --filter name=$site | wc -l) containers"
```

Вот что получилось (Docker на Mac с процессором ARM, образ `openwrt/rootfs:armsr-armv8-openwrt-25.12`; на x86 скрипт возьмёт образ `x86-64`):
```
--- 1. the router: WAN by UCI, sing-box from the OpenWrt packages
  wan: 172.30.0.2/30, default via 172.30.0.1, provider DNS 203.0.113.53
  sing-box version 1.13.21; package files: etc/config/sing-box etc/init.d/sing-box etc/sing-box/config.json usr/bin/sing-box 
  pc1 got 192.168.1.179 from the router's DHCP; its gateway and DNS: 192.168.1.1
--- 2. pc1 without sing-box on the router
  nslookup site.example: ;; connection timed out; no servers could be reached
  wget http://172.30.0.20/cgi-bin/ip: you came from 172.30.0.2
--- 3. sing-box on the router: tun, FakeIP, DNS through the proxy, everything else to the proxy
  sing-box check: ok
  firewall forwardings: lan -> proxy; 
  procd: sing-box running true, respawn {"threshold":3600,"timeout":5,"retry":5}
  ip rule: 5 rules to table 2022; route to 172.30.0.20 from LAN: dev sbtun0
--- 4. pc1 with sing-box on the router (nothing changed on pc1)
  nslookup site.example: Address: 198.18.0.2
  wget http://site.example/cgi-bin/ip: you came from 172.30.0.10
  wget http://172.30.0.20/cgi-bin/ip: you came from 172.30.0.10
  sing-box log (1x): dns: exchanged A site.example. 600 IN A 198.18.0.2
  sing-box log (2x): inbound/tun[tun-in]: inbound connection from pc1
  sing-box log (1x): outbound/socks[proxy]: outbound connection to 172.30.0.20:80
  sing-box log (1x): outbound/socks[proxy]: outbound connection to site.example:80
--- 5. sing-box stops: pc1 cannot go around the proxy, but the router itself can
  ip rule to table 2022 after stop: 0
  wget http://172.30.0.20/cgi-bin/ip: wget: can't connect to remote host (172.30.0.20): Connection refused
  nslookup site.example: Address: 198.18.0.2   (old FakeIP from the dnsmasq cache)
  nslookup other.example: DNS packets from the router to the provider via WAN: 4
  fw4 put the rule into the chain: no-dns-via-wan
  with the rule: nslookup third.example -> new DNS packets via WAN: 0
  after start: you came from 172.30.0.10
  FakeIP after restart: new.example -> 198.18.0.2, site.example (dnsmasq cache) -> 198.18.0.2
  wget http://site.example/cgi-bin/ip: wget: error getting response: Connection reset by peer
--- cleanup
  left:        0 containers
```

Разберём.

**Шаг 1: роутер.** WAN поднят через UCI, маршрут по умолчанию - через шлюз `172.30.0.1`. `apk add sing-box` поставил версию 1.13.21 и файлы пакета: программу, скрипт запуска, настройки UCI и пример JSON. `pc1` получил адрес по DHCP от dnsmasq роутера.

**Шаг 2: без sing-box.** Имя `site.example` не разрешилось: dnsmasq переслал вопрос "провайдеру", а тот не ответил. Запрос к сайту по адресу прошёл через NAT роутера - сайт увидел WAN-адрес роутера `172.30.0.2`.

**Шаг 3: sing-box на роутере.** Файл настроек прошёл `sing-box check`. Мы добавили в firewall4 зону `proxy` для `sbtun0` с пересылкой из `lan`, убрали пересылку `lan -> wan` (осталась одна - `lan -> proxy`) и включили службу через UCI (`enabled 1`, `user root`). procd запустил её с параметрами перезапуска по умолчанию. sing-box добавил правила `ip rule` (пять из них ведут в его таблицу 2022), и маршрут от LAN к сайту теперь идёт через `sbtun0`. Сбрасывать кэш dnsmasq не нужно: в шаге 2 ответа не было, а отсутствие ответа dnsmasq не запоминает.

**Шаг 4: тот же pc1.** На `pc1` мы ничего не меняли. Теперь `site.example` разрешилось в `198.18.0.2` - адрес FakeIP: вопрос `pc1` получил dnsmasq, его запрос к "провайдеру" ушёл в tun и был перехвачен (`dns: exchanged A site.example`). Оба запроса к сайту - по имени и по адресу - пришли на сайт с адреса прокси `172.30.0.10`: в журнале sing-box видно два соединения из LAN, по одному на каждый запрос, и два исходящих через SOCKS - к `site.example:80` (FakeIP превратился обратно в имя) и к `172.30.0.20:80`.

**Шаг 5: sing-box остановлен.** После `service sing-box stop` его правил в таблицу 2022 не осталось, и без нашей правки firewall pc1 пошёл бы напрямую через NAT. Но пересылки `lan -> wan` нет, и соединение отклонено. Дальше видно два слабых места:

- `site.example` всё ещё разрешается в `198.18.0.2`: dnsmasq хранит ответ FakeIP в кэше (TTL 600 секунд), хотя sing-box, который его выдал, уже не работает;
- вопрос про новое имя dnsmasq отправил "провайдеру" через WAN - 4 пакета: nslookup спрашивает A и AAAA и, не дождавшись ответа, повторяет оба вопроса, а dnsmasq пересылает каждый повтор: **DNS всей сети утекает мимо прокси**, а выключатель `lan -> wan` тут ни при чём - это собственный трафик роутера.

Правило firewall4 `no-dns-via-wan` (без `src`, с `dest wan` - так в firewall4 задают правило для исходящих с самого роутера; оно попало в цепочку `output_wan`) закрывает это: новых пакетов DNS через WAN - 0.

После запуска sing-box всё снова идёт через прокси, а правило `no-dns-via-wan` ему не мешает. Последние строки показывают опасность FakeIP после перезапуска: sing-box без сохранения начал раздавать адреса заново, и `new.example` получил `198.18.0.2` - тот же адрес, который dnsmasq ещё помнит для `site.example`. pc1 подключается к "сайту", а sing-box ведёт соединение к `new.example`, которого нет, - и соединение сброшено.

В конце: все контейнеры и сети удалены.

## Безопасность: роутер как общая точка доверия

Принцип: **когда весь трафик сети идёт через sing-box на роутере, роутер и прокси становятся общей точкой доверия и общей точкой отказа для всех устройств**. Устройства ничего не настраивают - и ничего не могут проверить.

Что из этого следует:

- **кому доверяет сеть**: всё, что не зашифровано самими приложениями, видят и роутер, и сервер прокси; выбирать выход - решение за всех пользователей сети (урок 96);
- **лучше без связи, чем мимо прокси**: это обеспечивает firewall - без пересылки `lan -> wan` при остановке или падении sing-box трафик LAN не уходит напрямую; собственный трафик роутера при этом всё равно может пойти напрямую, и прежде всего DNS всей сети через dnsmasq - его закрывает отдельное правило для исходящего DNS через WAN; `strict_route` закрывает IPv6 и другие сети, которые tun не обслуживает, пока стоят правила sing-box (урок 97), но на роутере отрезает и IPv6 между роутером и LAN;
- **FakeIP и перезапуск**: без `cache_file` с `store_fakeip` (урок 97) sing-box после перезапуска раздаёт ненастоящие адреса заново с начала диапазона, а dnsmasq и устройства ещё держат старые ответы в кэше - соединение уходит не к тому имени или не состоится, как в шаге 5; помогает сохранение FakeIP или сброс кэша dnsmasq после перезапуска (`service dnsmasq restart`; кэш устройств это не очистит);
- **минимум открытых входов**: зона tun с `input ACCEPT` - только для `sbtun0`; LuCI и SSH - только из LAN и с паролем root (урок 99); Clash API - на `127.0.0.1` или адресе LAN и обязательно с `secret` (урок 96);
- **секреты в настройках**: ключи и пароли прокси лежат в `/etc/sing-box/config.json`; пакет ставит его с правами 0644, а в резервную копию роутера и при обновлении прошивки он попадает автоматически - права стоит сузить (с учётом пользователя, от которого работает служба) и помнить, что секреты едут в каждый бэкап;
- **обновления**: sing-box в пакетах OpenWrt обновляется в пределах ветки (`apk upgrade sing-box`) и отстаёт от выпусков самого sing-box - за исправлениями безопасности стоит следить; протоколы и транспорты на роутере и сервере должны быть совместимы.

## Итог

- Роутер с sing-box в режиме tun (`auto_route`) направляет в tun и пересылаемый из LAN трафик, и собственный трафик роутера (если программа не привязана к адресу или интерфейсу WAN): устройства ничего не настраивают.
- firewall4 должен знать о tun: своя зона, пересылка `lan -> зона tun`, а со стеком `system` - ещё и `input ACCEPT` для неё; без пересылки `lan -> wan` LAN не уйдёт напрямую, даже если sing-box остановится, а DNS сети через dnsmasq закрывает отдельное правило для исходящего DNS через WAN. В режиме `auto_redirect` sing-box правит firewall4 сам.
- DNS устройств идёт к dnsmasq, его запрос к провайдеру попадает в tun и перехватывается `hijack-dns`; FakeIP превращает имена в ненастоящие адреса, а прокси получает имя.
- sing-box из пакетов OpenWrt - служба procd с настройками в `/etc/config/sing-box` (`enabled`, `user root` для tun, `conffile`).
- dnsmasq в OpenWrt сам отвечает на служебные зоны вроде `.test` (RFC 6761); подсеть WAN и другие узкие маршруты идут мимо tun, кроме запросов DNS; FakeIP после перезапуска без сохранения может отправить соединение не к тому имени.

## Что почитать

- Документация sing-box (sing-box.sagernet.org): Inbound - Tun (`auto_route`, `strict_route`, `auto_redirect`, `stack`), DNS и FakeIP, Route - `hijack-dns`.
- Документация OpenWrt (openwrt.org/docs): firewall4 и зоны; пакет sing-box (`/etc/config/sing-box`, `/etc/init.d/sing-box`).
- RFC 6761 (служебные доменные имена).
