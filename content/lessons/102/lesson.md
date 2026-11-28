# Урок 102. Полный путь пакета от браузера до сервера и обратно

Больше ста уроков мы разбирали сеть по частям: кадры и MAC-адреса, IP и маршрутизацию, TCP, DNS, TLS, HTTP, NAT, файерволы, прокси. В этом уроке соберём всё вместе и проследим одно действие от начала до конца: человек вводит в браузере `https://www.site.example/` и получает страницу. Что происходит в сети, по шагам и с номерами уроков, где каждая часть разобрана подробно, - и одна общая запись, где все эти шаги видны по-настоящему.

## Шаги

1. **Куда отправлять.** Любой адрес не из нашей сети - и сайт, и DNS-сервер провайдера - по таблице маршрутов (урок 26) достижим через шлюз по умолчанию - роутер. Чтобы отправить ему кадр Ethernet, нужен его MAC-адрес: если его нет в кэше соседей, его узнают по ARP (урок 24) - широковещательный вопрос "у кого 192.168.1.1?" и ответ роутера. Поэтому ARP случается раньше всего - он нужен уже для первого запроса DNS.
2. **Имя в адрес.** Браузер не знает, где `www.site.example`. Система спрашивает DNS (уроки 61-64): заглушка-резолвер отправляет запрос на адрес из настроек (`/etc/resolv.conf` или то, что выдал DHCP, урок 29), обычно два вопроса - про адрес IPv4 (A) и IPv6 (AAAA), параллельно или по очереди. Ответ приходит обычно по UDP (урок 35); на время TTL записи его кэшируют резолвер и локальная служба вроде systemd-resolved, а браузер - обычно на своё короткое время (урок 64).
3. **Соединение.** Браузер открывает TCP-соединение на порт 443 (уроки 34, 36, 37): SYN, SYN-ACK, ACK. В SYN и SYN-ACK каждая сторона объявляет свои параметры: максимальный размер сегмента, который готова принимать (MSS, урок 42), поддержку выборочных подтверждений и другие.
4. **По дороге.** Каждый маршрутизатор уменьшает TTL пакета на 1 (урок 25). Домашний роутер меняет адрес отправителя на свой внешний - NAT (уроки 56-57) - и запоминает соединение в таблице conntrack (урок 55), чтобы ответ вернуть обратно. Сервер видит не компьютер, а роутер (или общий адрес провайдера при CGNAT, урок 58); в Linux порт по возможности сохраняется, а CGNAT и многие роутеры его меняют.
5. **Защита.** Поверх TCP - рукопожатие TLS 1.3 (урок 79): ClientHello с именем сайта в SNI и списком протоколов в ALPN (урок 80), ServerHello, а дальше уже зашифрованные сертификат и Finished. Браузер проверяет сертификат по цепочке до доверенного корня (уроки 73, 82). Выбранный сервером протокол ALPN в TLS 1.3 уходит уже в зашифрованной части.
6. **Запрос.** Внутри TLS - HTTP. Если в ALPN договорились о `h2`, это HTTP/2 (урок 76): после преамбулы и кадров SETTINGS идут запрос `GET /` и ответ `200` - кадры HEADERS и DATA в потоке.
7. **Обратно и конец.** Ответ идёт обратно - в интернете не обязательно тем же путём, но обязательно через роутер с NAT, где хранится запись conntrack; NAT возвращает адрес компьютера, а соединение закрывается обменом FIN (урок 38).

В записи у компьютера в открытом виде видны ARP, DNS, TCP (включая FIN) и начало TLS; шаг 6 и зашифрованная часть рукопожатия видны, только если есть ключи сессии - мы их возьмём из `SSLKEYLOGFILE` (урок 83).

![Путь запроса](img/path.png)

## Как это увидеть в Linux

Соберём маленький интернет из пяти пространств имён: **компьютер** `192.168.1.10` в домашней сети, **домашний роутер** (LAN `192.168.1.1`, WAN `192.0.2.2`, NAT на nftables), **маршрутизатор провайдера** `192.0.2.1` с двумя сетями за ним - **DNS-сервер** `198.51.100.53` (маленькая программа на python, как в уроке 97) и **сайт** `203.0.113.80` (nginx с HTTPS и HTTP/2, сертификат на `www.site.example` от учебного центра). У компьютера в `resolv.conf` - этот DNS-сервер. "Браузером" будет curl с `SSLKEYLOGFILE`, а записывать будем в двух местах: у компьютера и у сайта. Нужны Linux (подойдёт WSL2), права sudo, curl, openssl, python3, tcpdump, tshark, nginx и nftables (пакет nginx после установки сам запускает свою службу; если она не нужна - `sudo systemctl disable --now nginx`); всё создаётся в пространствах имён и удаляется в конце.

Создай файл `path.sh` и запусти `bash path.sh`:
```
set -u
for c in curl openssl python3 tcpdump tshark nginx nft; do
  command -v "$c" >/dev/null || [ -x "/usr/sbin/$c" ] || { echo "нужны curl, openssl, python3, tcpdump, tshark, nginx и nftables: sudo apt install curl openssl python3 tcpdump tshark nginx nftables"; exit 1; }
done
NGINX=$(command -v nginx || echo /usr/sbin/nginx)
p=hbh-xp; r=hbh-xr; i=hbh-xi; ds=hbh-xd; w=hbh-xw
all="$p $r $i $ds $w"
d=$(mktemp -d); chmod 755 "$d"; mkdir -m 777 "$d/rw"   # rw/ - для записей tcpdump и ключей TLS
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
# DNS-сервер: отвечает про www.site.example (как в уроке 97)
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
openssl x509 -req -in "$d/s.csr" -CA "$d/ca.crt" -CAkey "$d/ca.key" -CAcreateserial -days 1 -extfile "$d/s.cnf" -out "$d/s.crt" 2>/dev/null
mkdir -p "$d/www" "$d/ng"; printf '<h1>www.site.example</h1>\n' > "$d/www/index.html"
cat > "$d/ng/nginx.conf" <<EOF
user $(id -un) $(id -gn); pid $d/ng/nginx.pid; error_log $d/ng/error.log; events {}
http { access_log $d/ng/access.log; client_body_temp_path $d/ng; proxy_temp_path $d/ng;
  server { listen 203.0.113.80:443 ssl http2; server_name www.site.example; root $d/www;
    ssl_certificate $d/s.crt; ssl_certificate_key $d/s.key; } }
EOF
sudo ip netns exec $w $NGINX -p "$d/ng" -c "$d/ng/nginx.conf"
sleep 1
# записываем трафик с двух сторон: у компьютера (LAN) и у сайта
(sudo ip netns exec $p tcpdump -i e0 -U --immediate-mode -w "$d/rw/lan.pcap" >/dev/null 2>&1 &)
(sudo ip netns exec $w tcpdump -i e0 -U --immediate-mode -w "$d/rw/srv.pcap" >/dev/null 2>&1 &)
sleep 1
sudo ip netns exec $p ip neigh flush dev e0
echo '--- 1. the "browser": curl https://www.site.example/'
sudo ip netns exec $p env SSLKEYLOGFILE="$d/rw/keys.log" curl -s --cacert "$d/ca.crt" -o /dev/null \
  -w '  HTTP/%{http_version} %{response_code}, remote %{remote_ip}:%{remote_port}, DNS %{time_namelookup}s, TCP %{time_connect}s, TLS %{time_appconnect}s, total %{time_total}s\n' https://www.site.example/
sleep 1; sudo pkill -f "^tcpdump -i e0 -U --immediate-mode -w $d/rw/"; sleep 0.5
k="-o tls.keylog_file:$d/rw/keys.log"
echo '--- 2. what the computer sent and received (LAN side), in order'
tshark -r "$d/rw/lan.pcap" $k -Y 'arp || dns || tcp.flags.syn==1 || tls.handshake.type==1 || tls.handshake.type==2 || http2.type==1 || tcp.flags.fin==1' \
  -T fields -e frame.number -e ip.src -e ip.dst -e ip.ttl -e _ws.col.Protocol -e _ws.col.Info 2>/dev/null \
  | awk -F'\t' '{info=$6; if ($5 == "HTTP2" && index(info, "HEADERS")) info=substr(info, index(info, "HEADERS")); if (length(info) > 70) info=substr(info,1,70) "..."; printf "  %2s. %-15s -> %-15s ttl %-3s %-6s %s\n", NR, ($2 == "" ? "(ARP)" : $2), $3, $4, $5, info}' | head -24
echo '--- 3. the same connection seen at the site'
tshark -r "$d/rw/srv.pcap" -Y 'tcp.flags.syn==1' -T fields -e ip.src -e tcp.srcport -e ip.dst -e tcp.dstport -e ip.ttl -e tcp.flags.ack 2>/dev/null \
  | awk '{printf "  %-7s from %s:%s to %s:%s, ttl %s\n", (($6 == "1" || $6 == "True") ? "SYN-ACK" : "SYN"), $1, $2, $3, $4, $5}' | head -2
echo "  nginx access log: $(sed -E 's/ - - \[[^]]+\]//' "$d/ng/access.log" | cut -c1-80)"
echo '--- cleanup'
sudo ip netns exec $w $NGINX -p "$d/ng" -c "$d/ng/nginx.conf" -s stop 2>/dev/null
cleanup; trap - EXIT
ip netns list | grep -cE "^hbh-x[pridw]( |$)" || true
```

Вот что получилось на нашем сервере (Ubuntu 24.04, curl 8.5.0, nginx 1.24, tshark 4.2.2):
```
--- 1. the "browser": curl https://www.site.example/
  HTTP/2 200, remote 203.0.113.80:443, DNS 0.000882s, TCP 0.001090s, TLS 0.006051s, total 0.007148s
--- 2. what the computer sent and received (LAN side), in order
   1. (ARP)           ->                 ttl     ARP    Who has 192.168.1.1? Tell 192.168.1.10
   2. (ARP)           ->                 ttl     ARP    192.168.1.1 is at 1a:d6:07:79:a8:7a
   3. 192.168.1.10    -> 198.51.100.53   ttl 64  DNS    Standard query 0xc321 A www.site.example
   4. 198.51.100.53   -> 192.168.1.10    ttl 62  DNS    Standard query response 0xc321 A www.site.example A 203.0.113.80
   5. 192.168.1.10    -> 198.51.100.53   ttl 64  DNS    Standard query 0xe523 AAAA www.site.example
   6. 198.51.100.53   -> 192.168.1.10    ttl 62  DNS    Standard query response 0xe523 AAAA www.site.example
   7. 192.168.1.10    -> 203.0.113.80    ttl 64  TCP    46382 → 443 [SYN] Seq=0 Win=64240 Len=0 MSS=1460 SACK_PERM TSval=42101...
   8. 203.0.113.80    -> 192.168.1.10    ttl 62  TCP    443 → 46382 [SYN, ACK] Seq=0 Ack=1 Win=65160 Len=0 MSS=1460 SACK_PERM ...
   9. 192.168.1.10    -> 203.0.113.80    ttl 64  TLSv1  Client Hello (SNI=www.site.example)
  10. 203.0.113.80    -> 192.168.1.10    ttl 62  TLSv1.3 Server Hello, Change Cipher Spec, Encrypted Extensions, Certificate, C...
  11. 192.168.1.10    -> 203.0.113.80    ttl 64  HTTP2  HEADERS[1]: GET /
  12. 203.0.113.80    -> 192.168.1.10    ttl 62  HTTP2  HEADERS[1]: 200 OK
  13. 192.168.1.10    -> 203.0.113.80    ttl 64  TCP    46382 → 443 [FIN, ACK] Seq=802 Ack=1626 Win=62848 Len=0 TSval=42101744...
  14. 203.0.113.80    -> 192.168.1.10    ttl 62  TCP    443 → 46382 [FIN, ACK] Seq=1626 Ack=803 Win=64640 Len=0 TSval=32919788...
--- 3. the same connection seen at the site
  SYN     from 192.0.2.2:46382 to 203.0.113.80:443, ttl 62
  SYN-ACK from 203.0.113.80:443 to 192.0.2.2:46382, ttl 64
  nginx access log: 192.0.2.2 "GET / HTTP/2.0" 200 26 "-" "curl/8.5.0"
--- cleanup
0
```

Разберём.

**Шаг 1: "браузер".** curl получил ответ `200` по HTTP/2 от `203.0.113.80:443`. Его счётчики времени - накопительные, от начала: имя разрешилось меньше чем за миллисекунду, TCP-соединение было готово чуть позже, рукопожатие TLS заняло около 5 мс (разность `TLS` и `TCP`), и почти сразу всё закончилось. В лаборатории задержки сети почти нулевые, поэтому заметнее всего вычисления TLS - ключи, подписи, проверка сертификата; в настоящей сети каждый этап добавляет ещё и время пути туда-обратно, и часто дольше всех оказывается DNS.

**Шаг 2: со стороны компьютера.** Строки идут в порядке записи; фильтр оставляет только пакеты выбранных типов (без служебных сообщений IPv6, простых подтверждений TCP и других), а длинные строки мы обрезаем:

- строки 1-2: **ARP** - "кто 192.168.1.1?" и ответ роутера с MAC-адресом. Он первый: MAC шлюза нужен уже для запроса к DNS-серверу за пределами сети (кэш соседей мы перед этим очистили командой `ip neigh flush`). TTL у ARP нет: это не IP;
- 3-6: **DNS** - два вопроса (A и AAAA) к `198.51.100.53` и два ответа; на AAAA ответ пустой (NOERROR без записей), у сайта нет IPv6. У вопросов TTL 64 - начальное значение Linux, у ответов 62: они прошли два маршрутизатора (провайдера и домашний);
- 7-8: **SYN** и **SYN-ACK** - TCP к порту 443; в SYN видны MSS 1460 и другие параметры;
- 9-10: **ClientHello** с `SNI=www.site.example` и **ServerHello** - TLS 1.3. Пометка `TLSv1` у ClientHello - это версия в заголовке записи, оставленная для совместимости; настоящую версию выбирают расширением supported_versions. Имена `Encrypted Extensions` и `Certificate` после ServerHello tshark показал только потому, что расшифровал их журналом ключей; без него там были бы записи `Application Data`. У ServerHello tshark уже знает выбранную версию и пишет TLSv1.3, а `Change Cipher Spec` в TLS 1.3 - пустышка для совместимости со старыми посредниками (RFC 8446, прил. D.4);
- 11-12: **HTTP/2** - запрос `GET /` и ответ `200 OK`; в тех же пакетах перед HEADERS идут преамбула HTTP/2 и кадры SETTINGS (мы обрезали строку до HEADERS), а сама страница идёт в том же потоке кадром DATA. Без журнала ключей на их месте были бы только записи `Application Data`;
- 13-14: **FIN** с обеих сторон - соединение закрыто.

**Шаг 3: со стороны сайта.** То же соединение сайт видит иначе: SYN пришёл с `192.0.2.2` - адреса WAN домашнего роутера, а не компьютера (NAT), с тем же номером порта и с TTL 62. SYN-ACK сайт отправил с TTL 64 - это ещё его сторона. В журнале nginx тоже адрес роутера и `HTTP/2.0`.

В конце `0`: все пространства имён удалены.

## Безопасность: кто что видит на этом пути

Принцип: **каждый участник пути видит свою часть**, и защита - это решение, какие части скрыть и от кого.

Что видно и кому:

- **локальная сеть**: владелец роутера и точки доступа видит всё незашифрованное - ARP, DNS, адреса, порты, размеры, SNI; соседи по коммутируемой сети видят только широковещательное и групповое (запросы ARP, DHCP, mDNS), а остальное - при атаке вроде ARP-спуфинга или в общей сети Wi-Fi; ARP и DHCP к тому же не защищены от подмены (уроки 24, 29);
- **DNS-сервер** и все на пути к нему: какие имена спрашивают (урок 67; DoH и DoT прячут это от пути, но не от самого сервера);
- **провайдер**: адреса, порты, объёмы, время и SNI; содержимое скрыто TLS; ECH прячет SNI (уроки 80, 82), но от провайдера имя скрыто только вместе с зашифрованным DNS, а адрес сайта всё равно виден;
- **сайт**: адрес роутера (не компьютера), всё содержимое запросов и заголовки вроде `User-Agent`;
- **тот, у кого ключи сессии** (журнал `SSLKEYLOGFILE` и запись трафика), или **тот, кто сам служит концом TLS** (TLS-прокси, чей корень установлен в хранилище, урок 82), - всё. Закрытый ключ сервера записанный трафик TLS 1.3 не раскрывает: ключи сессии получены из обмена (EC)DHE. Слабее защищены возобновление сессии без (EC)DHE и данные 0-RTT: их раскроет утечка ключа билетов сервера, но не ключа сертификата (уроки 79, 81).

Как защищаться:

- HTTPS везде, без исключений "для своих";
- зашифрованный DNS (DoH, DoT, урок 67) - и только вместе с ним ECH имеет смысл;
- WPA2 или WPA3 дома и осторожность в общих сетях Wi-Fi;
- не устанавливать чужие корневые сертификаты (урок 82);
- журнал ключей - только на время отладки, потом удалить;
- помнить, что посредник (VPN, прокси) прячет адреса и имена от провайдера, но сам видит то, что видел провайдер: адреса, имена, объёмы; содержимое HTTPS ему закрыто, если он не служит концом TLS - доверие переносится на него.

## Итог

- Путь запроса: ARP (MAC шлюза, нужен уже для DNS) - DNS (имя в адрес) - TCP (SYN, SYN-ACK, ACK) - TLS 1.3 (ClientHello с SNI, остальное зашифровано) - HTTP/2 внутри - обратный путь и FIN; на всём пути TTL уменьшается, а NAT меняет адрес отправителя.
- В записи у компьютера видны ARP, DNS, TCP, ClientHello и ServerHello; HTTP/2 - только с журналом ключей.
- Сайт видит адрес роутера и TTL, уменьшенный на число маршрутизаторов.
- На каждом участке пути видно своё: владелец сети - всё незашифрованное, соседи - широковещательное; провайдер - адреса, объёмы, SNI и, без шифрования DNS, имена; сайт - содержимое.

## Что почитать

- Таненбаум, разд. 7.3.1 (с. 729-730) - последовательность действий браузера при переходе по ссылке; 7.3.4 "HTTP и HTTPS" (с. 740-753); 7.3.5 (с. 753 и далее) - конфиденциальность в интернете.
- Уроки курса по номерам в тексте; `man tshark` (ключи `-Y` и `-o`) и `man wireshark-filter`.
