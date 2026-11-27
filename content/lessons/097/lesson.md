# Урок 97. sing-box: DNS, FakeIP, tun, sniff, detour

В уроке 96 sing-box работал как локальный SOCKS-прокси: в него попадало только то, что программа сама туда отправила. Но у прокси есть слабое место, о котором мы уже говорили в уроках 84 и 92: **DNS**. Программа часто сначала сама спрашивает адрес сайта у обычного DNS-сервера - и этот вопрос уходит мимо прокси. В этом уроке - как sing-box забирает себе весь трафик устройства (**tun**), как устроен его собственный **DNS** с пересылкой запросов через прокси (**detour**), что такое **FakeIP** и откуда берутся **утечки DNS и IPv6**. Источник - документация и исходный код sing-box 1.14.5.

## Утечка DNS

Утечка DNS - это когда трафик идёт через прокси, а запросы DNS - мимо него, обычному серверу (провайдера или сети; приватность DNS - урок 67). Тот, кто видит эти запросы, узнаёт, какие сайты открывает человек, хотя сами соединения ему не видны. Классический пример - SOCKS5 с адресом вместо имени (в curl - `socks5://`, урок 84): программа сама разрешает имя через системный DNS и передаёт прокси уже адрес. С `socks5h://` curl передаёт в запросе SOCKS5 само имя, и разрешает его сервер прокси.

## Собственный DNS sing-box

Раздел `dns` - это свой DNS-клиент со своими правилами:

- `servers` - список серверов разных типов: `udp`, `tcp`, `tls` (DNS over TLS), `https` (DNS over HTTPS), `quic`, `local` (системный), `hosts`, `fakeip` и другие; у каждого `tag`;
- **detour** - у сервера, как у выхода, есть поля подключения (dial fields), и `detour` указывает выход, через который пойдут сами запросы DNS. `"detour": "proxy"` - запрос уйдёт через прокси, и провайдер его не увидит; без `detour` сервер подключается напрямую, мимо прокси;
- `rules` - какие запросы каким сервером разрешать (например, по `domain_suffix` или `query_type`), `final` - сервер по умолчанию;
- `strategy` - какие адреса запрашивать: `prefer_ipv4`, `prefer_ipv6`, `ipv4_only`, `ipv6_only`.

Чтобы запросы программ попали в этот DNS, в правилах маршрутизации ставят **`hijack-dns`**: после `sniff` sing-box узнаёт в соединении протокол DNS (`protocol: dns`) и перехватывает запрос, куда бы он ни шёл. А `route.default_domain_resolver` говорит, каким DNS-сервером выходы (например, `direct`) разрешают имена. Если DNS-серверов несколько, sing-box 1.14 требует указать его явно (или `domain_resolver` у самого выхода) для выходов, которым нужно разрешать имена, - `direct` и тех, у кого адрес сервера задан именем: у нас серверов два (`remote` и `fake`) и есть выход `direct`, и без этого поля опыт не запускается.

## tun: весь трафик устройства

Вход `tun` создаёт **виртуальный сетевой интерфейс** (урок 50) и, с `auto_route`, направляет в него маршрутизацию системы: в Linux sing-box добавляет правила `ip rule` и свою таблицу маршрутов (урок 48), где маршрут по умолчанию ведёт в tun. Теперь в sing-box попадает всё, что шло по маршруту по умолчанию, и все запросы DNS (порт 53). Более узкие маршруты основной таблицы - например, в локальную сеть - продолжают работать мимо tun (правило с `suppress_prefixlength 0`, урок 48). Из пакетов sing-box собирает соединения (`stack`: `system` - силами ядра, `gvisor` - своим сетевым стеком, `mixed` - TCP силами ядра, UDP через gVisor) и дальше применяет правила, как к соединениям со входа SOCKS.

Две важные настройки:

- **`auto_detect_interface`** в `route` - выходы sing-box привязываются к настоящему интерфейсу, иначе его собственные соединения к прокси тоже ушли бы в tun - по кругу;
- **`strict_route`** - строгий режим: в Linux он делает недоступными сети, которые tun не обслуживает. Например, если у tun нет адреса IPv6, без строгого режима трафик IPv6 пойдёт старым путём, мимо sing-box; со строгим режимом IPv6 станет недоступен целиком, кроме адресов самого устройства, - и в интернет, и в локальной сети.

## FakeIP

Даже с перехватом DNS остаётся вопрос: где разрешать имя? Если sing-box сам разрешит его через DNS, это лишний запрос и лишняя задержка, а настоящий адрес может отличаться от того, что увидит сервер прокси. **FakeIP** решает это иначе: на запрос программы DNS-сервер типа `fakeip` сразу отвечает **ненастоящим адресом** из диапазона, который задаёт `inet4_range` (значения по умолчанию нет; обычно берут `198.18.0.0/15` - диапазон для тестов производительности, RFC 2544), и запоминает, какому имени он выдан. Когда программа подключается к этому адресу, sing-box подставляет обратно имя и отдаёт прокси уже имя - разрешит его сервер прокси. С устройства запрос DNS не уходит, и имя не нужно угадывать sniffing.

У FakeIP есть цена: соответствие адресов и имён хранится в памяти sing-box (на диске - только если включить `experimental.cache_file` с `store_fakeip`), поэтому после его остановки или перезапуска программы, запомнившие такой адрес, не подключатся, пока не спросят DNS заново, - а ненастоящие ответы живут в их кэшах до 10 минут (TTL 600 с). Программы со своим DNS (например, DoH в браузере) ненастоящих адресов не получают. И FakeIP применяют только к запросам A и AAAA - другие типы записей ему не подходят.

![DNS, tun и FakeIP в sing-box](img/dnsleak.png)

## Как это увидеть в Linux

Четыре пространства имён (урок 49): клиент `hbh-fc` (`10.20.0.10` и `2001:db8::10`), маршрутизатор `hbh-fr`, на котором работает "**DNS провайдера**" `192.0.2.53`, SOCKS-прокси `hbh-fs` (`10.20.1.2`, microsocks) и сеть сайта `hbh-fw`: сайт `site.test` (`198.51.100.10` и `2001:db8:100::10`) и "**удалённый DNS**" `198.51.100.53`, которым пользуется прокси. Оба DNS-сервера - маленькая программа на python3: она отвечает про `site.test` и пишет в общий журнал, кто о чём спросил. Клиенту системным DNS назначен "DNS провайдера" (файл `/etc/netns/hbh-fc/resolv.conf`). У sing-box DNS-сервер `remote` - удалённый DNS по TCP (microsocks не передаёт UDP) через выход `proxy` (`detour`), правила `sniff` и `hijack-dns`, выход по умолчанию - прокси. Мы запускаем его в трёх видах: только SOCKS-вход, tun и tun с FakeIP. Нужны Linux (подойдёт WSL2), права sudo, sing-box (официальный релиз; у нас в `/opt/hbh-singbox`), curl, python3 и microsocks; всё создаётся в пространствах имён и удаляется в конце (включая файлы в `/etc/netns`).

Создай файл `dnsleak.sh` и запусти `bash dnsleak.sh`:
```
set -u
SB=$(command -v sing-box || ls /opt/hbh-singbox/sing-box 2>/dev/null)
for c in curl python3 microsocks; do
  command -v "$c" >/dev/null || { echo "нужны curl, python3 и microsocks: sudo apt install curl python3 microsocks"; exit 1; }
done
[ -n "$SB" ] || { echo "нужен sing-box: официальный релиз github.com/SagerNet/sing-box (файл sing-box в PATH)"; exit 1; }
c=hbh-fc; r=hbh-fr; p=hbh-fs; w=hbh-fw
all="$c $r $p $w"
d=$(mktemp -d); chmod 755 "$d"
cleanup() { for n in $all; do sudo ip netns pids $n 2>/dev/null | xargs -r sudo kill; done; sleep 0.5
  for n in $all; do sudo ip netns del $n 2>/dev/null; sudo rm -rf /etc/netns/$n; done; sudo rmdir /etc/netns 2>/dev/null; rm -rf "$d"; }
trap cleanup EXIT
for n in $all; do sudo ip netns del $n 2>/dev/null; sudo ip netns add $n; sudo ip -n $n link set lo up; done
# маршрутизатор hbh-fr: клиент 10.20.0.10 и 2001:db8::10, прокси 10.20.1.2, сайт 198.51.100.10 и 2001:db8:100::10;
# на самом маршрутизаторе - "DNS провайдера" 192.0.2.53, у сайта - "удалённый DNS" 198.51.100.53
i=0; for x in "$c 10.20.0 10 2001:db8:0" "$p 10.20.1 2 -" "$w 198.51.100 10 2001:db8:100"; do set -- $x
  sudo ip link add e$i netns $r type veth peer name e0 netns $1
  sudo ip -n $r addr add $2.1/24 dev e$i; sudo ip -n $r link set e$i up
  sudo ip -n $1 addr add $2.$3/24 dev e0; sudo ip -n $1 link set e0 up; sudo ip -n $1 route add default via $2.1
  if [ "$4" != - ]; then sudo ip -n $r addr add $4::1/64 dev e$i nodad; sudo ip -n $1 addr add $4::$3/64 dev e0 nodad
    sudo ip -n $1 -6 route add default via $4::1; fi
  i=$((i + 1)); done
sudo ip -n $r addr add 192.0.2.53/32 dev lo; sudo ip -n $w addr add 198.51.100.53/24 dev e0
sudo ip netns exec $r sysctl -qw net.ipv4.ip_forward=1 net.ipv6.conf.all.forwarding=1
# у каждого свой /etc/resolv.conf (ip netns exec подставляет файлы из /etc/netns/<имя>)
for x in "$c 192.0.2.53" "$p 198.51.100.53"; do set -- $x; sudo mkdir -p /etc/netns/$1; echo "nameserver $2" | sudo tee /etc/netns/$1/resolv.conf >/dev/null; done
# маленький DNS-сервер: отвечает про site.test и пишет в журнал, кто о чём спросил (UDP и TCP)
cat > "$d/dns.py" <<'PYEND'
import socket, struct, sys, threading
tag, addr, logf = sys.argv[1], sys.argv[2], sys.argv[3]
zone = {"site.test": ("198.51.100.10", "2001:db8:100::10")}
def answer(q, src):
    i, labels = 12, []
    while q[i]: labels.append(q[i + 1:i + 1 + q[i]].decode()); i += q[i] + 1
    name, qtype = ".".join(labels).lower(), struct.unpack(">H", q[i + 1:i + 3])[0]
    with open(logf, "a") as f: f.write(f"{tag}: {name} { {1: 'A', 28: 'AAAA'}.get(qtype, qtype)} from {src}\n")
    v4, v6 = zone.get(name, (None, None)); rr = b""
    if qtype == 1 and v4: rr = b"\xc0\x0c" + struct.pack(">HHIH", 1, 1, 60, 4) + socket.inet_aton(v4)
    if qtype == 28 and v6: rr = b"\xc0\x0c" + struct.pack(">HHIH", 28, 1, 60, 16) + socket.inet_pton(socket.AF_INET6, v6)
    return q[:2] + struct.pack(">HHHHH", 0x8180 | (0 if name in zone else 3), 1, 1 if rr else 0, 0, 0) + q[12:i + 5] + rr
def tcp():
    s = socket.socket(); s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1); s.bind((addr, 53)); s.listen()
    while True:
        c, a = s.accept(); n = struct.unpack(">H", c.recv(2))[0]; r = answer(c.recv(n), a[0])
        c.sendall(struct.pack(">H", len(r)) + r); c.close()
threading.Thread(target=tcp, daemon=True).start()
u = socket.socket(socket.AF_INET, socket.SOCK_DGRAM); u.bind((addr, 53))
while True:
    q, a = u.recvfrom(512); u.sendto(answer(q, a[0]), a)
PYEND
touch "$d/dns.log"; chmod 666 "$d/dns.log"
(sudo ip netns exec $r python3 "$d/dns.py" "ISP DNS" 192.0.2.53 "$d/dns.log" >/dev/null 2>&1 &)
(sudo ip netns exec $w python3 "$d/dns.py" "remote DNS" 198.51.100.53 "$d/dns.log" >/dev/null 2>&1 &)
# сайт по IPv4 и IPv6: отвечает, с какого адреса к нему пришли
(sudo ip netns exec $w python3 -c '
import http.server, socket, socketserver, threading
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        b = ("you came from %s\n" % self.client_address[0]).encode()
        self.send_response(200); self.send_header("Content-Length", str(len(b))); self.end_headers(); self.wfile.write(b)
    def log_message(self, *a): pass
class S(socketserver.ThreadingTCPServer): allow_reuse_address = True
class S6(S): address_family = socket.AF_INET6
threading.Thread(target=S(("198.51.100.10", 80), H).serve_forever, daemon=True).start()
S6(("2001:db8:100::10", 80), H).serve_forever()' >/dev/null 2>&1 &)
(sudo ip netns exec $p microsocks -i 10.20.1.2 -p 1080 >/dev/null 2>&1 &)
sleep 2
cfg() { # cfg режим strict_route: plain - только SOCKS-вход; tun - вход tun и DNS через прокси; fake - то же с FakeIP
  local dnsrules='[]' inb='{ "type": "mixed", "tag": "in", "listen": "127.0.0.1", "listen_port": 2080 }'
  [ $1 = fake ] && dnsrules='[ { "query_type": [ "A", "AAAA" ], "server": "fake" } ]'
  [ $1 != plain ] && inb="{ \"type\": \"tun\", \"tag\": \"tun-in\", \"interface_name\": \"sbtun0\", \"address\": [ \"172.19.0.1/30\" ], \"auto_route\": true, \"strict_route\": $2, \"stack\": \"system\" }"
  cat <<EOF
{ "log": { "level": "debug", "output": "$d/sing-box.log", "timestamp": false },
  "dns": { "servers": [ { "type": "tcp", "tag": "remote", "server": "198.51.100.53", "detour": "proxy" },
                        { "type": "fakeip", "tag": "fake", "inet4_range": "198.18.0.0/15" } ],
           "rules": $dnsrules, "final": "remote", "strategy": "ipv4_only" },
  "inbounds": [ $inb ],
  "outbounds": [ { "type": "socks", "tag": "proxy", "server": "10.20.1.2", "server_port": 1080 }, { "type": "direct", "tag": "direct" } ],
  "route": { "rules": [ { "action": "sniff" }, { "protocol": "dns", "action": "hijack-dns" } ],
             "final": "proxy", "auto_detect_interface": true, "default_domain_resolver": "remote" } }
EOF
}
start() { cfg "$@" > "$d/config.json"; $SB check -c "$d/config.json" || exit 1; : > "$d/sing-box.log"
  (sudo ip netns exec $c "$SB" run -c "$d/config.json" >/dev/null 2>&1 &); sleep 2; }
stop() { sudo ip netns pids $c | xargs -r sudo kill; sleep 1; }
try() { # try подпись аргументы-curl: запрос к сайту и что за это время записали DNS-серверы
  n=$(wc -l < "$d/dns.log"); echo "  $1 -> $(site "${@:2}")"; sleep 0.5
  tail -n +$((n + 1)) "$d/dns.log" | sort -u | sed 's/^/      dns log: /'; }
site() { sudo ip netns exec $c curl -s -m 5 "$@" || echo "no connection (curl exit $?)"; }
touch "$d/sing-box.log"
echo '--- 1. no proxy'
try "curl http://site.test/" http://site.test/
echo '--- 2. sing-box as a SOCKS proxy only'
start plain false
try "curl -x socks5://  (curl resolves the name itself)" -x socks5://127.0.0.1:2080 http://site.test/
try "curl -x socks5h:// (the name goes to the proxy)    " -x socks5h://127.0.0.1:2080 http://site.test/
stop
echo '--- 3. tun: all traffic of the client goes into sing-box, DNS is hijacked and sent through the proxy'
start tun false
echo "  routes: $(sudo ip netns exec $c ip rule | grep -c 'lookup 2022') ip rules to table 2022, there: $(sudo ip netns exec $c ip route show table 2022 | head -1)"
try "curl http://site.test/" http://site.test/
grep -oE 'router: (pre-)?match\[1\] protocol=dns => hijack-dns|dns: exchanged site.test [A-Z]+ .*' "$d/sing-box.log" | sort -u | head -3 | cut -c1-90 | sed 's/^/      sing-box: /'
echo "  IPv6, tun has no IPv6 address, strict_route false: curl -6 http://[2001:db8:100::10]/ -> $(site -6 'http://[2001:db8:100::10]/')"
stop
start tun true
echo "  the same with strict_route true:                     curl -6 http://[2001:db8:100::10]/ -> $(site -6 'http://[2001:db8:100::10]/')"
stop
echo '--- 4. tun with FakeIP: the program gets a fake address, sing-box gives the proxy the name'
start fake false
n=$(wc -l < "$d/dns.log"); echo "  getent ahostsv4 site.test -> $(sudo ip netns exec $c getent ahostsv4 site.test | awk 'NR==1 {print $1}')"; sleep 0.5
echo "      dns log: $(tail -n +$((n + 1)) "$d/dns.log" | wc -l) new lines"
try "curl http://site.test/" http://site.test/
grep -oE 'outbound/socks\[proxy\]: outbound connection to site.test:80' "$d/sing-box.log" | sort -u | sed 's/^/      sing-box: /'
stop
echo '--- cleanup'
cleanup; trap - EXIT
ip netns list | grep -cE "^hbh-f[crsw]( |$)"; ls -d /etc/netns/hbh-f* 2>/dev/null | wc -l
```

Вот что получилось на нашем сервере (sing-box 1.14.5):
```
--- 1. no proxy
  curl http://site.test/ -> you came from 10.20.0.10
      dns log: ISP DNS: site.test AAAA from 10.20.0.10
      dns log: ISP DNS: site.test A from 10.20.0.10
--- 2. sing-box as a SOCKS proxy only
  curl -x socks5://  (curl resolves the name itself) -> you came from 10.20.1.2
      dns log: ISP DNS: site.test AAAA from 10.20.0.10
      dns log: ISP DNS: site.test A from 10.20.0.10
  curl -x socks5h:// (the name goes to the proxy)     -> you came from 10.20.1.2
      dns log: remote DNS: site.test AAAA from 10.20.1.2
      dns log: remote DNS: site.test A from 10.20.1.2
--- 3. tun: all traffic of the client goes into sing-box, DNS is hijacked and sent through the proxy
  routes: 5 ip rules to table 2022, there: default via 172.19.0.2 dev sbtun0 
  curl http://site.test/ -> you came from 10.20.1.2
      dns log: remote DNS: site.test A from 10.20.1.2
      sing-box: dns: exchanged site.test NOERROR 60
      sing-box: router: pre-match[1] protocol=dns => hijack-dns
  IPv6, tun has no IPv6 address, strict_route false: curl -6 http://[2001:db8:100::10]/ -> you came from 2001:db8::10
  the same with strict_route true:                     curl -6 http://[2001:db8:100::10]/ -> no connection (curl exit 7)
--- 4. tun with FakeIP: the program gets a fake address, sing-box gives the proxy the name
  getent ahostsv4 site.test -> 198.18.0.2
      dns log: 0 new lines
  curl http://site.test/ -> you came from 10.20.1.2
      dns log: remote DNS: site.test AAAA from 10.20.1.2
      dns log: remote DNS: site.test A from 10.20.1.2
      sing-box: outbound/socks[proxy]: outbound connection to site.test:80
--- cleanup
0
0
```

Разберём.

**Шаг 1: без прокси.** Обычная картина: программа спросила у DNS провайдера адреса `site.test` (A и AAAA) и пошла на сайт напрямую.

**Шаг 2: только SOCKS.** Через `socks5://` трафик пошёл через прокси - сайт увидел `10.20.1.2`, - но **имя ушло провайдеру**: curl сначала сам разрешил его через системный DNS. Это и есть утечка DNS. Через `socks5h://` имя ушло в прокси: провайдер ничего не узнал, а вопрос задал удалённому DNS уже сервер прокси (`from 10.20.1.2`).

**Шаг 3: tun.** sing-box поднял интерфейс `sbtun0`, добавил правила `ip rule` (пять из них ведут в его таблицу 2022) и саму таблицу 2022 с маршрутом по умолчанию в tun. Теперь curl без всяких настроек прокси сам спросил DNS провайдера, но этот пакет попал в tun: sing-box распознал DNS и перехватил его (`pre-match[1] protocol=dns => hijack-dns`; `pre-match` - так sing-box называет проверку правил для пакетов из tun до сборки соединения), а ответ взял у удалённого DNS через прокси - в журнале только `remote DNS ... from 10.20.1.2`, у провайдера пусто. curl, как и в шаге 1, спросил A и AAAA, но на AAAA sing-box ответил сам пустым ответом (`strategy: ipv4_only`), и наружу ушёл только A. Сайт увидел адрес прокси.

**IPv6.** У tun в опыте только адрес IPv4. Без строгого режима запрос к сайту по IPv6 прошёл **мимо sing-box**, прямо через обычный интерфейс: сайт увидел настоящий адрес клиента `2001:db8::10` - это утечка IPv6. Со `strict_route: true` тот же запрос не прошёл вовсе (curl: код 7, нет соединения): лучше никакого соединения, чем соединение мимо прокси.

**Шаг 4: FakeIP.** Программа спросила системный DNS, sing-box перехватил запрос, и ответил ей сервер `fake`: `198.18.0.2` - ненастоящий адрес. Ни DNS провайдера, ни удалённый DNS об этом не спрашивали (`0 new lines`). curl подключился к этому адресу, sing-box вернул имя и отдал прокси `site.test:80` (строка `outbound connection to site.test:80`), а имя разрешил уже сам сервер прокси через удалённый DNS - отсюда два вопроса `from 10.20.1.2`.

В конце `0` и `0`: все пространства имён и файлы в `/etc/netns` удалены.

## Безопасность: утечки DNS и IPv6

Принцип: **прокси защищает только то, что через него идёт**. Всё, что программа или система отправляет другим путём - DNS, IPv6, отдельные интерфейсы, - уходит открыто.

Как защищаться:

- **DNS через прокси**: либо имя передаётся прокси (SOCKS5h, FakeIP), либо запросы перехватываются (`hijack-dns`) и разрешаются сервером с `detour` через прокси; проверка - смотреть, кто на самом деле получает запросы (как журнал DNS в опыте);
- **IPv6 - либо через tun, либо никак**: либо дать tun адрес IPv6, либо оставить tun без IPv6 и включить строгий режим (`strict_route`) - он закроет обходной путь; иначе адрес IPv6 устройства выдаёт его напрямую;
- **без петель**: `auto_detect_interface` (или явный интерфейс у выходов), чтобы соединения самого sing-box к прокси не уходили в tun;
- **DNS-запрос - тоже данные**: даже зашифрованный DNS (DoH, DoT, урок 67) видит его сервер; вопрос в том, кому ты эти запросы доверяешь;
- **FakeIP** - удобно и не даёт запросам уходить с устройства, но адреса ненастоящие: после остановки или перезапуска sing-box программы с запомненными адресами ломаются.

## Итог

- Утечка DNS - когда трафик идёт через прокси, а запросы DNS - мимо него; классический случай - `socks5://` в curl, когда программа сама разрешает имя.
- `dns` в sing-box: серверы разных типов, правила, `final`, `strategy`; `detour` отправляет запросы DNS через выбранный выход; `hijack-dns` после `sniff` перехватывает запросы программ.
- `tun` с `auto_route` направляет в sing-box трафик по маршруту по умолчанию и запросы DNS (в Linux - через `ip rule` и свою таблицу), узкие маршруты основной таблицы работают мимо; `auto_detect_interface` предотвращает петлю; `strict_route` закрывает сети, которые tun не обслуживает, - в опыте это остановило утечку IPv6.
- FakeIP отвечает программам ненастоящими адресами из заданного диапазона (обычно `198.18.0.0/15`) и превращает их обратно в имена, которые разрешает сервер прокси.

## Что почитать

- Документация sing-box (sing-box.sagernet.org): DNS (Server, Rule, FakeIP), Inbound - Tun (`auto_route`, `strict_route`, `stack`), Route - Rule Action (`sniff`, `hijack-dns`), Shared - Dial Fields (`detour`).
- RFC 2544, прил. C.2.2 (в тексте опечатка `192.18`, исправлена в errata 423), и RFC 6890 (диапазон `198.18.0.0/15` для тестов производительности).
