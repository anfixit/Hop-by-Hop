# Урок 103. Методология отладки "сайт не открывается"

"Сайт не открывается" - самая частая жалоба в сетях, и за ней может стоять что угодно: от выдернутого кабеля до просроченного сертификата. Перебирать догадки наугад долго. В уроке 102 мы проследили путь запроса по шагам, а теперь используем тот же путь как **план проверки**: идти снизу вверх и на каждом шаге проверять одно предположение, пока не найдётся первый шаг, который не работает. В этом уроке - сам метод, команды для каждого шага и шесть типичных поломок, которые мы устроим и найдём.

## Метод: снизу вверх, по одному шагу

Принцип простой: **каждый шаг опирается на предыдущий**. Если нет маршрута, бессмысленно смотреть на DNS; если DNS не отвечает, бессмысленно проверять сертификат. Поэтому надёжнее всего проверять по порядку, а не по тому, что кажется вероятнее (опытный человек может и сразу посмотреть `curl -v`, который показывает несколько шагов одной командой, - но при сомнениях возвращается к порядку):

1. **Свой адрес и маршрут.** Есть ли у компьютера адрес, маска и маршрут наружу: `ip addr`, `ip route` (маршрут по умолчанию), `ip route get` к адресу DNS-сервера или любому внешнему адресу (урок 26). Нет маршрута - дальше идти некуда.
2. **Шлюз.** Отвечает ли шлюз по умолчанию: `ping <шлюз>`; шлюз тоже может не отвечать на ICMP, поэтому смотрят и `ip neigh` (ARP, урок 24): надёжно только `REACHABLE`, полученный сразу после свежей попытки связи (`STALE` и `DELAY` значат лишь "раньше был"); `FAILED` или `INCOMPLETE` указывают на кабель, Wi-Fi, сам роутер или неверный адрес шлюза.
3. **DNS.** Разрешается ли имя: `getent ahosts <имя>` (так же, как его разрешит программа через getaddrinfo, урок 64) и `dig @<сервер> <имя>` (что отвечает сервер, урок 63). Нет ответа или неверный адрес - смотреть `resolv.conf` и сам сервер (урок 64).
4. **Доступность адреса.** `ping <адрес>`, `traceroute`/`tracepath` (урок 28). Важно: ICMP часто фильтруют, поэтому молчание ping само по себе ничего не доказывает - идём дальше.
5. **Порт.** Принимает ли сервер соединение: `curl -v`, `nc -vz <адрес> 443` или `ss -tn` у себя (уроки 37, 46). Здесь важно, **как** не получилось:
   - **отказ** ("Connection refused") - кто-то ответил: ядро сервера пакетом RST, потому что порт никто не слушает, или файервол с правилом `reject`, если тот отвечает RST или ICMP "порт недоступен" (уроки 38 и 51);
   - **тайм-аут** - пакеты где-то молча пропадают: правило `drop` по дороге или у сервера, нет обратного маршрута, сломанный NAT;
   - **"No route to host"** - пришло ICMP "узел недоступен" или "запрещено администратором" (так отвечает и файервол с таким `reject`, например firewalld), либо своё ядро не получило ответа на ARP от узла своей сети; **"Network is unreachable"** - нет маршрута у себя или пришло ICMP "сеть недоступна".
6. **TLS.** `curl -v` или `openssl s_client -connect <адрес>:443 -servername <имя>` (урок 83): имя в сертификате, цепочка, срок (урок 82), версии протокола (урок 77).
7. **HTTP.** Код ответа и заголовки: `curl -sSI https://<имя>/`; `4xx`/`5xx` - уже вопрос к сайту, а не к сети (без ключа `-f` curl и на них завершается успешно, поэтому код смотрят явно).
8. **Особые случаи.** Если маленькое работает, а большое зависает (страница грузится наполовину, письмо с вложением не уходит) - подозревай **MTU** и потерянные ICMP "нужна фрагментация" (тип 3, код 4; уроки 27 и 42). Если сертификат у сайта большой, зависнет уже рукопожатие TLS - и тогда легко ошибиться, решив, что дело в TLS. Если работает в одной сети, но не в другой, - DNS, прокси, файервол или другой MTU той сети (PPPoE, мобильная сеть, VPN).

Когда шаг найден, подтверждают его записью трафика: `tcpdump` или `tshark` на своей стороне и, если можно, на стороне сервера (урок 47) - видно, ушёл ли пакет и что пришло в ответ.

![Проверка снизу вверх](img/debug.png)

## Как это увидеть в Linux

Возьмём сеть из урока 102 - компьютер, домашний роутер с NAT, маршрутизатор провайдера, DNS-сервер и сайт с HTTPS - и напишем функцию `diag`, которая проходит шаги метода по порядку и останавливается на первой ошибке, подсказывая, где искать. Сначала проверим исправную сеть, а потом по очереди устроим шесть поломок и вернём всё обратно: уберём маршрут по умолчанию, остановим DNS-сервер, закроем порт 443 файерволом сайта, остановим веб-сервер, подсунем сертификат на другое имя и уменьшим MTU на канале провайдера, одновременно отбрасывая на сайте сообщения ICMP "получатель недоступен". Нужны Linux (подойдёт WSL2), права sudo, curl, openssl, python3, nginx и nftables (пакет nginx после установки сам запускает свою службу; если она не нужна - `sudo systemctl disable --now nginx`); всё создаётся в пространствах имён и удаляется в конце.

Создай файл `debug.sh` и запусти `bash debug.sh`:
```
set -u
for c in curl openssl python3 nginx nft; do
  command -v "$c" >/dev/null || [ -x "/usr/sbin/$c" ] || { echo "нужны curl, openssl, python3, nginx и nftables: sudo apt install curl openssl python3 nginx nftables"; exit 1; }
done
NGINX=$(command -v nginx || echo /usr/sbin/nginx)
p=hbh-yp; r=hbh-yr; i=hbh-yi; ds=hbh-yd; w=hbh-yw
all="$p $r $i $ds $w"
d=$(mktemp -d); chmod 755 "$d"; 
cleanup() { for n in $all; do sudo ip netns pids $n 2>/dev/null | xargs -r sudo kill; done; sleep 0.5
  for n in $all; do sudo ip netns del $n 2>/dev/null; sudo rm -rf /etc/netns/$n; done; sudo rmdir /etc/netns 2>/dev/null; rm -rf "$d"; }
trap cleanup EXIT
for n in $all; do sudo ip netns del $n 2>/dev/null; sudo ip netns add $n; sudo ip -n $n link set lo up; done
link() { sudo ip link add $2 netns $1 type veth peer name $4 netns $3; sudo ip -n $1 link set $2 up; sudo ip -n $3 link set $4 up; }
# компьютер 192.168.1.10 - домашний роутер (LAN 192.168.1.1, WAN 192.0.2.2) - маршрутизатор провайдера 192.0.2.1
# у провайдера две сети: 198.51.100.0/24 с DNS-сервером 198.51.100.53 и 203.0.113.0/24 с сайтом 203.0.113.80
link $p e0 $r lan; link $r wan $i a0; link $i b0 $ds e0; link $i c0 $w e0
sudo ip -n $p addr add 192.168.1.10/24 dev e0; sudo ip -n $p route add default via 192.168.1.1
sudo ip -n $r addr add 192.168.1.1/24 dev lan; sudo ip -n $r addr add 192.0.2.2/30 dev wan; sudo ip -n $r route add default via 192.0.2.1
sudo ip -n $i addr add 192.0.2.1/30 dev a0; sudo ip -n $i addr add 198.51.100.1/24 dev b0; sudo ip -n $i addr add 203.0.113.1/24 dev c0
sudo ip -n $ds addr add 198.51.100.53/24 dev e0; sudo ip -n $ds route add default via 198.51.100.1
sudo ip -n $w addr add 203.0.113.80/24 dev e0; sudo ip -n $w route add default via 203.0.113.1
for n in $r $i; do sudo ip netns exec $n sysctl -qw net.ipv4.ip_forward=1; done
# домашний роутер прячет LAN за своим адресом WAN (NAT, урок 57)
sudo ip netns exec $r nft add table ip nat
sudo ip netns exec $r nft add chain ip nat post '{ type nat hook postrouting priority srcnat; }'
sudo ip netns exec $r nft add rule ip nat post oifname wan masquerade
sudo mkdir -p /etc/netns/$p; echo "nameserver 198.51.100.53" | sudo tee /etc/netns/$p/resolv.conf >/dev/null
# DNS-сервер: маленькая программа на python, как в уроках 97 и 102
cat > "$d/dns.py" <<'PYEND'
import socket, struct
zone = {"www.site.example": "203.0.113.80"}
u = socket.socket(socket.AF_INET, socket.SOCK_DGRAM); u.bind(("198.51.100.53", 53))
while True:
    q, a = u.recvfrom(512)
    try:
        i, labels = 12, []
        while q[i]: labels.append(q[i + 1:i + 1 + q[i]].decode()); i += q[i] + 1
        name, qtype = ".".join(labels).lower(), struct.unpack(">H", q[i + 1:i + 3])[0]
        rr = b"\xc0\x0c" + struct.pack(">HHIH", 1, 1, 300, 4) + socket.inet_aton(zone[name]) if qtype == 1 and name in zone else b""
        u.sendto(q[:2] + struct.pack(">HHHHH", 0x8180 | (0 if name in zone else 3), 1, 1 if rr else 0, 0, 0) + q[12:i + 5] + rr, a)
    except Exception: pass
PYEND
(sudo ip netns exec $ds python3 "$d/dns.py" >/dev/null 2>&1 &)
# сайт: nginx с HTTPS (сертификат от учебного центра) и HTTP/2
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -days 1 -subj "/CN=Lab CA" \
  -addext "basicConstraints=critical,CA:TRUE" -keyout "$d/ca.key" -out "$d/ca.crt" 2>/dev/null
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -subj "/CN=www.site.example" -keyout "$d/s.key" -out "$d/s.csr" 2>/dev/null
printf 'subjectAltName=DNS:www.site.example\n' > "$d/s.cnf"
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -subj "/CN=other.example" -keyout "$d/o.key" -out "$d/o.csr" 2>/dev/null
printf 'subjectAltName=DNS:other.example\n' > "$d/o.cnf"
openssl x509 -req -in "$d/o.csr" -CA "$d/ca.crt" -CAkey "$d/ca.key" -CAcreateserial -days 1 -extfile "$d/o.cnf" -out "$d/o.crt" 2>/dev/null
openssl x509 -req -in "$d/s.csr" -CA "$d/ca.crt" -CAkey "$d/ca.key" -CAcreateserial -days 1 -extfile "$d/s.cnf" -out "$d/s.crt" 2>/dev/null
mkdir -p "$d/www" "$d/ng"; printf '<h1>www.site.example</h1>\n' > "$d/www/index.html"; head -c 200000 /dev/zero | tr '\0' x > "$d/www/big"
cat > "$d/ng/nginx.conf" <<EOF
user $(id -un) $(id -gn); pid $d/ng/nginx.pid; error_log $d/ng/error.log; events {}
http { access_log $d/ng/access.log; client_body_temp_path $d/ng; proxy_temp_path $d/ng;
  server { listen 203.0.113.80:443 ssl http2; server_name www.site.example; root $d/www;
    ssl_certificate $d/s.crt; ssl_certificate_key $d/s.key; } }
EOF
sudo ip netns exec $w $NGINX -p "$d/ng" -c "$d/ng/nginx.conf"
sleep 1

ngx() { sudo ip netns exec $w $NGINX -p "$d/ng" -c "$d/ng/nginx.conf" "$@" 2>/dev/null; }
pcx() { sudo ip netns exec $p "$@"; }
# проверка снизу вверх: на каждом шаге ok или первая ошибка
diag() {
  local ip
  if pcx ip route get 203.0.113.80 >/dev/null 2>&1; then echo -n "route ok"; else echo "route: NO ROUTE to the site -> check address, mask, gateway (ip addr, ip route)"; return; fi
  pcx ip neigh flush 192.168.1.1 2>/dev/null   # старая запись ARP ничего не доказывает: спрашиваем заново
  if pcx ping -c1 -W1 192.168.1.1 >/dev/null 2>&1 || pcx ip neigh show 192.168.1.1 | grep -q REACHABLE; then echo -n " | gateway ok"
  else echo " | gateway: NO ANSWER, no fresh MAC in ip neigh -> check the cable, Wi-Fi, the router, the gateway address"; return; fi
  ip=$(pcx timeout 3 getent ahostsv4 www.site.example | awk 'NR==1 {print $1}')
  if [ -n "$ip" ]; then echo -n " | DNS ok"; else echo " | DNS: name not resolved -> check resolv.conf and the DNS server (dig @server name)"; return; fi
  pcx ping -c1 -W1 "$ip" >/dev/null 2>&1 && echo -n " | ping ok" || echo -n " | ping: no (often filtered, go on)"
  r=$(pcx timeout 3 bash -c "exec 3<>/dev/tcp/$ip/443" 2>&1); e=$?
  if [ $e -eq 0 ]; then echo -n " | TCP 443 ok"
  elif [ $e -eq 124 ]; then echo " | TCP 443: TIMEOUT -> packets vanish silently: a drop rule, a route, NAT"; return
  else case $r in
    *refused*) echo " | TCP 443: REFUSED (RST or ICMP) -> nothing listens on 443, or a firewall with reject" ;;
    *) echo " | TCP 443: $(echo "$r" | sed 's/.*: //' | head -1)" ;;
  esac; return; fi
  r=$(pcx curl -sS --cacert "$d/ca.crt" -o /dev/null -w '%{http_code}' -m 5 https://www.site.example/ 2>&1); e=$?
  if [ $e -eq 0 ]; then echo -n " | TLS ok, HTTP $r"; else echo " | TLS/HTTP: curl $e: $(echo "$r" | head -1 | sed 's/^curl: ([0-9]*) //' | cut -c1-75)"; return; fi
  n=$(pcx curl -s --cacert "$d/ca.crt" -o /dev/null -m 5 -w '%{size_download}' https://www.site.example/big)
  if [ "$n" = 200000 ]; then echo " | big page ok"; else echo " | big page: STALLED at $n of 200000 bytes -> small works, big hangs: suspect MTU"; fi
}
sleep 1
echo '--- 0. everything works'
echo "  $(diag)"
echo '--- 1. no default route on the computer'
pcx ip route del default; echo "  $(diag)"; pcx ip route add default via 192.168.1.1
echo '--- 2. the DNS server is down'
sudo ip netns pids $ds | xargs -r sudo kill; sleep 0.5; echo "  $(diag)"
(sudo ip netns exec $ds python3 "$d/dns.py" >/dev/null 2>&1 &); sleep 1
echo '--- 3. a firewall at the site drops port 443'
sudo ip netns exec $w nft add table inet f; sudo ip netns exec $w nft add chain inet f in '{ type filter hook input priority 0; }'
sudo ip netns exec $w nft add rule inet f in tcp dport 443 drop; echo "  $(diag)"; sudo ip netns exec $w nft delete table inet f
echo '--- 4. the web server is stopped'
ngx -s stop; sleep 1; echo "  $(diag)"; ngx; sleep 1
echo '--- 5. the site shows a certificate for another name'
sed -i 's#s\.crt;#o.crt;#; s#s\.key;#o.key;#' "$d/ng/nginx.conf"; ngx -s reload; sleep 1; echo "  $(diag)"
sed -i 's#o\.crt;#s.crt;#; s#o\.key;#s.key;#' "$d/ng/nginx.conf"; ngx -s reload; sleep 1
echo '--- 6. a smaller MTU on the provider link, and the site drops ICMP "fragmentation needed" (type 3, code 4)'
sudo ip -n $i link set a0 mtu 1280; sudo ip -n $r link set wan mtu 1280
sudo ip netns exec $w nft add table inet f; sudo ip netns exec $w nft add chain inet f in '{ type filter hook input priority 0; }'
sudo ip netns exec $w nft add rule inet f in icmp type destination-unreachable icmp code frag-needed drop
pcx ip route flush cache 2>/dev/null; sudo ip netns exec $w ip route flush cache 2>/dev/null
echo "  $(diag)"
sudo ip netns exec $w nft delete table inet f; echo "  the same with ICMP allowed: $(diag)"
echo '--- cleanup'
ngx -s stop 2>/dev/null
cleanup; trap - EXIT
ip netns list | grep -cE "^hbh-y[pridw]( |$)" || true
```

Вот что получилось на нашем сервере (Ubuntu 24.04, curl 8.5.0, nginx 1.24):
```
--- 0. everything works
  route ok | gateway ok | DNS ok | ping ok | TCP 443 ok | TLS ok, HTTP 200 | big page ok
--- 1. no default route on the computer
  route: NO ROUTE to the site -> check address, mask, gateway (ip addr, ip route)
--- 2. the DNS server is down
  route ok | gateway ok | DNS: name not resolved -> check resolv.conf and the DNS server (dig @server name)
--- 3. a firewall at the site drops port 443
  route ok | gateway ok | DNS ok | ping ok | TCP 443: TIMEOUT -> packets vanish silently: a drop rule, a route, NAT
--- 4. the web server is stopped
  route ok | gateway ok | DNS ok | ping ok | TCP 443: REFUSED (RST or ICMP) -> nothing listens on 443, or a firewall with reject
--- 5. the site shows a certificate for another name
  route ok | gateway ok | DNS ok | ping ok | TCP 443 ok | TLS/HTTP: curl 60: SSL: no alternative certificate subject name matches target host name 'www.
--- 6. a smaller MTU on the provider link, and the site drops ICMP "fragmentation needed" (type 3, code 4)
  route ok | gateway ok | DNS ok | ping ok | TCP 443 ok | TLS ok, HTTP 200 | big page: STALLED at 0 of 200000 bytes -> small works, big hangs: suspect MTU
  the same with ICMP allowed: route ok | gateway ok | DNS ok | ping ok | TCP 443 ok | TLS ok, HTTP 200 | big page ok
--- cleanup
0
```

Разберём.

**0. Всё работает.** Все шаги `ok`, ответ HTTP 200, большая страница (200000 байт) пришла целиком.

**1. Нет маршрута.** Первый же шаг: `ip route get` не нашёл пути к сайту. Так выглядит ручная настройка без шлюза или сломанный DHCP. Дальше проверять нечего.

**2. DNS не отвечает.** Маршрут и шлюз в порядке, но имя не разрешилось. Сайт при этом жив, и это стоит проверить следующим - но не просто по адресу: сертификат выдан на имя, и `https://203.0.113.80/` дал бы ошибку сертификата. Проверяют в обход DNS с сохранением имени: `curl --resolve www.site.example:443:203.0.113.80 https://www.site.example/` (урок 83).

**3. Файервол отбрасывает 443.** ping проходит, а TCP - **тайм-аут**: пакеты пропадают молча. Так ведёт себя правило `drop` у сервера или по дороге (или, например, отсутствие обратного маршрута).

**4. Веб-сервер остановлен.** Та же картина, но **отказ**: ядро сервера ответило RST, потому что порт никто не слушает. Отказ значит "кто-то ответил": либо служба не слушает, либо файервол с `reject`; тайм-аут - пакеты пропадают молча. Это сужает поиск, но не даёт ответ сразу.

**5. Сертификат на другое имя.** Соединение есть, но curl отказался продолжать: в сертификате нет имени `www.site.example` (ошибка 60). Это не "сеть не работает", а защита TLS от подмены (урок 82). Причин может быть несколько: сервер отдал сертификат другого сайта (неверный виртуальный хост, как в нашем опыте), DNS вернул чужой адрес, по пути стоит посредник; ошибки срока часто вызывают неверные часы клиента. Разовый `curl -k` или `openssl s_client`, чтобы посмотреть, что предъявляет сервер, допустим; оставлять `-k` в программах и слать через такое соединение данные нельзя.

**6. MTU.** Самая коварная поломка: все шаги, включая TLS и маленькую страницу, проходят, а большая страница **зависает** - не пришло ни байта из 200000. Клиент в SYN объявил MSS 1460 по своему интерфейсу (урок 42), а узкий канал посередине пути не видит ни одна из сторон. Канал провайдера пропускает пакеты не больше 1280 байт, сервер шлёт полные 1500-байтные пакеты с запретом фрагментации (так Linux делает для TCP по умолчанию), маршрутизатор отвечает ему ICMP "нужна фрагментация" - но сайт эти сообщения отбрасывает и не узнаёт, что надо уменьшить пакеты (урок 27). Поиск MTU без ICMP (RFC 4821) в Linux по умолчанию выключен. Рукопожатие TLS прошло только потому, что наш сертификат маленький и все пакеты рукопожатия меньше 1280 байт; с обычной цепочкой сертификатов зависло бы уже оно. Как только ICMP разрешили, большая страница пришла.

В конце `0`: все пространства имён удалены.

## Безопасность: отладка не должна ломать защиту

Принцип: **отладка ищет причину, а не обходит защиту**. Временные "чтобы заработало" часто остаются навсегда.

Как не навредить:

- **не оставлять проверку сертификата отключённой** (`curl -k`, "доверять всем" в приложении) и не передавать данные через такое соединение - ошибка TLS почти всегда означает реальную проблему: имя, срок, цепочку или подмену; разовый просмотр сертификата - через `openssl s_client`;
- **не открывать файервол целиком** ради проверки: разрешать точечно и убирать временные правила после отладки;
- **не блокировать весь ICMP**: сообщения "адресат недоступен" (тип 3), в том числе "нужна фрагментация" (код 4), нужны сети для работы (урок 28), шаг 6 это показал; в IPv6 то же самое - сообщение Packet Too Big, и его блокировка ещё опаснее: в IPv6 по дороге не фрагментируют вообще никакие пакеты, включая UDP (урок 30), а сплошная блокировка ICMPv6 ломает ещё и Neighbor Discovery (урок 31); на узком звене помогает и ограничение MSS (урок 42);
- **записи трафика и журналы - чувствительные данные**: в них адреса, имена, иногда пароли; хранить и пересылать их осторожно, журнал ключей TLS (урок 83) - удалять после отладки;
- **менять одно за раз** и записывать, что меняли: иначе непонятно, что помогло, и трудно вернуть всё как было.

## Итог

- Отлаживают снизу вверх: адрес и маршрут - шлюз - DNS - доступность адреса - порт - TLS - HTTP; первая неработающая ступень и есть место поломки.
- `ping` молчит - ещё не повод: ICMP часто фильтруют.
- Отказ - кто-то ответил (служба не слушает или файервол с reject); тайм-аут - пакеты пропадают молча (drop, маршрут, NAT).
- Ошибка сертификата - повод разбираться (имя, DNS, посредник), а не отключать проверку.
- Маленькое работает, большое зависает - MTU и заблокированный ICMP "фрагментация нужна".
- Найденную причину подтверждают записью трафика.

## Что почитать

- Уроки курса по номерам в тексте; `man ip-route`, `man dig`, `man ss`, `man tracepath`, документация `curl --verbose` и `--write-out`.
- RFC 1191 (Path MTU Discovery для IPv4), RFC 8201 (то же для IPv6), RFC 4821 (поиск MTU без ICMP).
