# Урок 95. Транспорты: TCP, WebSocket, gRPC, HTTP/2, XHTTP

В уроках 90-94 VLESS шёл прямо по TCP - голым в лаборатории или под REALITY. В Xray между протоколом прокси и защитой есть ещё один слой - **транспорт**: то, как байты VLESS переносятся по сети. В настройках это `streamSettings.network`; в новой документации поле называется `method`, а старое имя `network` пока принимается. Байты VLESS можно отправить как есть, а можно завернуть в HTTP: в WebSocket, gRPC или обычные HTTP-запросы. Зачем это нужно, как выглядит каждый вариант на линии и что меняется для безопасности - в этом уроке. Источники - документация и исходный код Xray 26.11.9, RFC 6455 (WebSocket), RFC 9113 (HTTP/2) и RFC 9110 (HTTP).

## Зачем транспорт

Слои снизу вверх для транспортов поверх TCP: TCP - защита (`security`: `tls`, `reality` или `none`) - транспорт - протокол прокси (VLESS, Trojan и другие). У транспортов поверх UDP порядок другой (например, у HTTP/3 TLS находится внутри QUIC), но в курсе они не нужны. Порядок важен: TLS или REALITY лежит прямо на TCP и закрывает транспорт целиком, а транспорт уже внутри несёт VLESS. Например, у WebSocket с TLS сначала идёт рукопожатие TLS, а запрос WebSocket - уже внутри него.

Главная причина транспортов на основе HTTP - чтобы соединение могло пройти через **HTTP-посредник**: обратный прокси вроде nginx (урок 84) или сеть доставки контента (CDN). Посредник понимает HTTP: принимает запрос, смотрит на путь и заголовки и передаёт его нужному серверу. Голый поток VLESS для него - непонятные байты, а запрос на определённый путь - обычная работа: обратный прокси распределяет запросы по путям между разными программами за ним. XHTTP используют и без посредника - например, напрямую с REALITY.

## RAW (TCP)

`"network": "raw"` (старое имя - `tcp`): байты VLESS идут прямо в TCP (поверх TLS или REALITY, если они есть). Это самый простой и быстрый вариант без лишних заголовков. flow Vision (урок 90) с TLS или REALITY работает только на RAW: ему нужен TLS прямо поверх TCP; с VLESS Encryption (урок 90) - на любом транспорте. REALITY поддерживает RAW, XHTTP и gRPC. Через HTTP-посредника голый поток не пройдёт.

## WebSocket и HTTPUpgrade

**WebSocket** (RFC 6455) начинается как обычный запрос HTTP/1.1: клиент отправляет `GET` на путь с заголовками `Upgrade: websocket` и `Connection: Upgrade`, сервер отвечает `101 Switching Protocols`, и дальше по тому же TCP-соединению идут **кадры WebSocket** в обе стороны. Xray кладёт байты VLESS в эти кадры. nginx и большинство CDN умеют пропускать WebSocket.

**HTTPUpgrade** делает то же начало - `GET` с `Upgrade: websocket` и ответ `101`, - но после него шлёт байты без кадров WebSocket. Это проще и экономнее, а посредник видит то же самое рукопожатие.

У обоих один недостаток: в Xray они работают только поверх HTTP/1.1 (сам WebSocket по RFC 8441 умеет и HTTP/2), поэтому в TLS у них ALPN `http/1.1`, тогда как браузер с современным сайтом почти всегда договаривается о h2. В Xray 26.11.9 оба помечены устаревшими (работают, но не рекомендуются; документация советует XHTTP).

## gRPC и HTTP/2

**gRPC** - система удалённых вызовов поверх **HTTP/2** (RFC 9113): каждый вызов - это `POST` на путь `/<сервис>/<метод>` с `content-type: application/grpc`, а данные идут сообщениями в потоке HTTP/2 в обе стороны. Xray открывает такой "вызов" на путь `/<serviceName>/Tun` и переносит VLESS в его сообщениях. Плюсы - HTTP/2 и мультиплексирование (несколько соединений в одном), минусы - лишние накладные расходы. В Xray 26.11.9 gRPC тоже помечен устаревшим.

Отдельные транспорты **HTTP/2 и HTTP/3** (`h2`, `h3`, `http`) и транспорт **QUIC** из Xray удалены: настройка с ними не запустится, их роль перешла к XHTTP.

## XHTTP

**XHTTP** (раньше назывался SplitHTTP) переносит данные обычными HTTP-запросами и работает поверх HTTP/1.1, HTTP/2 и HTTP/3. Режимы (`mode`):

- **packet-up** - вниз (от сервера к клиенту) данные идут в ответ на один долгий `GET`, а вверх - серией `POST`-запросов с номерами: `/путь/<сессия>/0`, `/путь/<сессия>/1` и так далее. Короткие отдельные запросы проходят даже через посредника, который не умеет передавать тело запроса потоком;
- **stream-up** - вверх один `POST` с телом, которое передаётся потоком, вниз - `GET`;
- **stream-one** - один `POST`, в котором данные идут потоком в обе стороны.

По умолчанию (`auto`) клиент выбирает packet-up, а с REALITY - stream-one (или stream-up, если задано отдельное соединение для скачивания, `downloadSettings`). К запросам XHTTP добавляет заполнение случайной длины (по умолчанию - параметр `x_padding` в адресе из заголовка `Referer`, а сервер отвечает заголовком `X-Padding`), чтобы размеры запросов не повторялись. Поверх TLS XHTTP по умолчанию идёт по HTTP/2: запросы одной сессии (GET и POST) идут в одном TCP-соединении, а разные проксируемые соединения Xray по умолчанию раскладывает по нескольким (до трёх).

Кроме этих, у Xray есть транспорты поверх UDP (mKCP, Hysteria) и другие, но они в курсе не нужны.

![Транспорты Xray на линии](img/transports.png)

## Как это увидеть в Linux

Клиент `hbh-tc` (`10.20.0.10`), сервер Xray `hbh-ts` (`10.20.0.1`) и сайт `198.51.100.10`, который отдаёт файл `/big` в 300000 байт. На сервере шесть входов VLESS на разных портах - RAW, WebSocket, HTTPUpgrade, gRPC и XHTTP в режимах packet-up и stream-one, - а на клиенте SOCKS-входы, каждый со своим выходом (седьмой вход - для опыта с nginx). **Защиты (TLS) здесь нет специально**: это лаборатория на частных адресах, и без шифрования мы видим, что именно транспорт делает с трафиком. Скачиваем файл через каждый транспорт, записываем трафик tcpdump на сервере и смотрим на него tshark. В конце - nginx на порту 80 сервера как обратный прокси (урок 84): путь `/ws-7f3a` он передаёт на вход WebSocket Xray, который слушает только `127.0.0.1:9002`, а остальные запросы обслуживает сам. Нужны Linux (подойдёт WSL2), права sudo, Xray (официальный релиз; у нас в `/opt/hbh-xray`), curl, python3, tcpdump, tshark и nginx. Пакет nginx после установки сам запускает свою службу на всех адресах; если она тебе не нужна, останови её: `sudo systemctl disable --now nginx`. Опыт запускает свою копию nginx в пространстве имён от твоего имени и в конце всё удаляет.

Создай файл `transports.sh` и запусти `bash transports.sh`:
```
set -u
X=$(command -v xray || ls /opt/hbh-xray/xray 2>/dev/null)
for c in curl python3 tcpdump tshark nginx; do
  command -v "$c" >/dev/null || [ -x "/usr/sbin/$c" ] || { echo "нужны curl, python3, tcpdump, tshark и nginx: sudo apt install curl python3 tcpdump tshark nginx (после установки: sudo systemctl disable --now nginx)"; exit 1; }
done
[ -n "$X" ] || { echo "нужен xray: официальный релиз github.com/XTLS/Xray-core (файл xray в PATH)"; exit 1; }
c=hbh-tc; s=hbh-ts; w=hbh-tw
all="$c $s $w"
d=$(mktemp -d); chmod 755 "$d"; mkdir -m 777 "$d/rw"   # rw/ - для записей tcpdump, он сбрасывает права
cleanup() { for n in $all; do sudo ip netns pids $n 2>/dev/null | xargs -r sudo kill; done; sleep 0.5
  for n in $all; do sudo ip netns del $n 2>/dev/null; done; rm -rf "$d"; }
trap cleanup EXIT
for n in $all; do sudo ip netns del $n 2>/dev/null; sudo ip netns add $n; sudo ip -n $n link set lo up; done
# клиент 10.20.0.10 - сервер Xray 10.20.0.1 | 198.51.100.1 - сайт 198.51.100.10
sudo ip link add a0 netns $c type veth peer name a1 netns $s
sudo ip link add b0 netns $w type veth peer name b1 netns $s
sudo ip -n $c addr add 10.20.0.10/24 dev a0; sudo ip -n $s addr add 10.20.0.1/24 dev a1
sudo ip -n $w addr add 198.51.100.10/24 dev b0; sudo ip -n $s addr add 198.51.100.1/24 dev b1
for x in "$c a0" "$s a1" "$w b0" "$s b1"; do set -- $x; sudo ip -n $1 link set $2 up; done
(sudo ip netns exec $w python3 -c '
import http.server
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        b = b"x" * 300000 if self.path == "/big" else b"hello from the site\n"
        self.send_response(200); self.send_header("Content-Length", str(len(b))); self.end_headers(); self.wfile.write(b)
    def log_message(self, *a): pass
http.server.ThreadingHTTPServer(("198.51.100.10", 80), H).serve_forever()' >/dev/null 2>&1 &)
id=$($X uuid)
# транспорт (network) и его настройки; на каждом порту сервера - свой
T1='"network": "raw"'
T2='"network": "ws", "wsSettings": { "path": "/ws-7f3a" }'
T3='"network": "httpupgrade", "httpupgradeSettings": { "path": "/up-7f3a" }'
T4='"network": "grpc", "grpcSettings": { "serviceName": "svc7f3a" }'
T5='"network": "xhttp", "xhttpSettings": { "path": "/xh-7f3a", "mode": "packet-up" }'
T6='"network": "xhttp", "xhttpSettings": { "path": "/xh-7f3a", "mode": "stream-one" }'
inb() { echo "{ \"listen\": \"$1\", \"port\": $2, \"protocol\": \"vless\", \"settings\": { \"users\": [ { \"id\": \"$id\" } ], \"decryption\": \"none\" }, \"streamSettings\": { $3 } }"; }
cat > "$d/server.json" <<EOF
{ "log": { "logLevel": "warning", "error": "$d/server-error.log" },
  "inbounds": [ $(inb 10.20.0.1 8001 "$T1"), $(inb 10.20.0.1 8002 "$T2"), $(inb 10.20.0.1 8003 "$T3"),
                $(inb 10.20.0.1 8004 "$T4"), $(inb 10.20.0.1 8005 "$T5"), $(inb 10.20.0.1 8006 "$T6"),
                $(inb 127.0.0.1 9002 "$T2") ],
  "outbounds": [ { "protocol": "freedom", "settings": { "finalRules": [ { "action": "allow", "ip": [ "198.51.100.0/24" ] } ] } } ] }
EOF
outb() { echo "{ \"tag\": \"o$1\", \"protocol\": \"vless\", \"settings\": { \"address\": \"10.20.0.1\", \"port\": $2, \"id\": \"$id\", \"encryption\": \"none\" }, \"streamSettings\": { $3 } }"; }
cat > "$d/client.json" <<EOF
{ "log": { "logLevel": "warning", "error": "$d/client-error.log" },
  "inbounds": [ $(for i in 1 2 3 4 5 6 7; do printf '{ "tag": "i%s", "listen": "127.0.0.1", "port": 108%s, "protocol": "socks" }%s' $i $i "$([ $i -lt 7 ] && echo ,)"; done) ],
  "outbounds": [ $(outb 1 8001 "$T1"), $(outb 2 8002 "$T2"), $(outb 3 8003 "$T3"), $(outb 4 8004 "$T4"),
                 $(outb 5 8005 "$T5"), $(outb 6 8006 "$T6"), $(outb 7 80 "$T2") ],
  "routing": { "rules": [ $(for i in 1 2 3 4 5 6 7; do printf '{ "inboundTag": [ "i%s" ], "outboundTag": "o%s" }%s' $i $i "$([ $i -lt 7 ] && echo ,)"; done) ] } }
EOF
# nginx на порту 80 сервера - обратный прокси: путь /ws-7f3a передаёт на вход WebSocket Xray (127.0.0.1:9002), остальное отдаёт сам
# user - от твоего имени, чтобы его временные каталоги и журналы потом удалились без sudo
mkdir -p "$d/www" "$d/ng"; printf '<h1>site</h1>\n' > "$d/www/index.html"
cat > "$d/ng/nginx.conf" <<EOF
user $(id -un) $(id -gn); pid $d/ng/nginx.pid; error_log $d/ng/error.log; events {}
http { access_log $d/ng/access.log; client_body_temp_path $d/ng; proxy_temp_path $d/ng;
  server { listen 10.20.0.1:80; root $d/www;
    location /ws-7f3a { proxy_pass http://127.0.0.1:9002; proxy_http_version 1.1;
      proxy_set_header Upgrade \$http_upgrade; proxy_set_header Connection "upgrade"; } } }
EOF
for f in server client; do echo "  $f.json: $($X run -test -c "$d/$f.json" 2>&1 | grep -oE 'Configuration OK|Failed.*' | head -1 | cut -c1-150)"; done
echo "  warnings:"; $X run -test -c "$d/server.json" 2>&1 | grep -oE '[A-Za-z]+ transport \(with [^)]*\) is deprecated' | sort -u | sed 's/^/    /'
touch "$d"/server-error.log "$d"/client-error.log   # от своего имени, иначе Xray под sudo создаст их только для root
(sudo ip netns exec $s "$X" run -c "$d/server.json" >/dev/null 2>&1 &)
(sudo ip netns exec $c "$X" run -c "$d/client.json" >/dev/null 2>&1 &)
sudo ip netns exec $s $(command -v nginx || echo /usr/sbin/nginx) -p "$d/ng" -c "$d/ng/nginx.conf"
sleep 2
run() { # run номер порт-сервера название
  f="$d/rw/t$1.pcap"
  (sudo ip netns exec $s tcpdump -i a1 -U --immediate-mode -w "$f" tcp port $2 >/dev/null 2>&1 &); sleep 1
  sz=$(sudo ip netns exec $c curl -s -m 10 --socks5-hostname 127.0.0.1:108$1 -o /dev/null -w '%{size_download}' http://198.51.100.10/big)
  sleep 1; sudo pkill -f "^tcpdump -i a1 -U --immediate-mode -w $f"; sleep 0.5
  conns=$(tshark -r "$f" -Y 'tcp.flags.syn==1 && tcp.flags.ack==0' 2>/dev/null | wc -l)
  printf '%s. %-26s %s bytes, TCP connections: %s\n' $1 "$3:" "${sz:-0}" "$conns"
}
http_lines() { # первые запросы и ответы HTTP/1.1 в записи
  tshark -r "$d/rw/t$1.pcap" -Y 'http.request || http.response' -T fields -e tcp.stream -e http.request.method -e http.request.uri \
    -e http.upgrade -e http.response.code -e http.response.phrase 2>/dev/null | awk -F'\t' 'NF {l=""; for (k=2;k<=NF;k++) if ($k!="") l=l " " $k; l="    conn " $1 ":" l; if (!seen[l]++) print l}' | head -${2:-4} \
    | sed -E 's/\t+/ /g; s/ +$//; s/^     /    /'
}
echo '--- 1. one download of 300000 bytes through each transport'
run 1 8001 "raw"
p=$(tshark -r "$d/rw/t1.pcap" -Y 'ip.src==10.20.0.10 && tcp.len>0' -T fields -e tcp.payload 2>/dev/null | head -1)
u=$(echo "$p" | cut -c3-34 | sed -E 's/(.{8})(.{4})(.{4})(.{4})(.{12})/\1-\2-\3-\4-\5/')
echo "    first client bytes: version ${p:0:2}, then UUID $u (the same as in the configs: $([ "$u" = "$id" ] && echo yes || echo no))"
run 2 8002 "WebSocket"; http_lines 2
run 3 8003 "HTTPUpgrade"; http_lines 3
run 4 8004 "gRPC (HTTP/2 without TLS)"
tshark -r "$d/rw/t4.pcap" -d tcp.port==8004,http2 -Y 'http2.type==1' -T fields -E aggregator='|' -e http2.header.name -e http2.header.value 2>/dev/null \
  | head -2 | python3 -c '
import sys
for line in sys.stdin:
    n, v = line.rstrip("\n").split("\t")
    h = dict(zip(n.split("|"), v.split("|")))
    print("    headers:", " ".join(f"{k}={h[k]}" for k in (":method", ":path", ":status", "content-type") if k in h))'
run 5 8005 "XHTTP packet-up"; http_lines 5 6
run 6 8006 "XHTTP stream-one"; http_lines 6
echo '--- 2. nginx as a reverse proxy on port 80: the path /ws-7f3a goes to Xray'
run 7 80 "WebSocket via nginx"
echo "    GET / from the outside: $(sudo ip netns exec $c curl -s -m 5 http://10.20.0.1/)"
echo "    nginx access log:"; sed -E 's/^([0-9.]+) - - \[[^]]+\] /      \1 /; s/" [0-9]+ "-" /" /' "$d/ng/access.log" | cut -c1-90
echo '--- cleanup'
sudo ip netns exec $s $(command -v nginx || echo /usr/sbin/nginx) -p "$d/ng" -c "$d/ng/nginx.conf" -s stop 2>/dev/null
cleanup; trap - EXIT
ip netns list | grep -cE "^hbh-(tc|ts|tw)( |$)" || true
```

Вот что получилось на нашем сервере (Xray 26.11.9, tshark 4.2.2, nginx 1.24):
```
  server.json: Configuration OK
  client.json: Configuration OK
  warnings:
    gRPC transport (with unnecessary costs, etc.) is deprecated
    HTTPUpgrade transport (with ALPN http/1.1, etc.) is deprecated
    WebSocket transport (with ALPN http/1.1, etc.) is deprecated
--- 1. one download of 300000 bytes through each transport
1. raw:                       300000 bytes, TCP connections: 1
    first client bytes: version 00, then UUID 5ab1f4b6-f25c-4fde-bbba-e53f97ec3f64 (the same as in the configs: yes)
2. WebSocket:                 300000 bytes, TCP connections: 1
    conn 0: GET /ws-7f3a websocket
    conn 0: websocket 101 Switching Protocols
3. HTTPUpgrade:               300000 bytes, TCP connections: 1
    conn 0: GET /up-7f3a websocket
    conn 0: websocket 101 Switching Protocols
4. gRPC (HTTP/2 without TLS): 300000 bytes, TCP connections: 1
    headers: :method=POST :path=/svc7f3a/Tun content-type=application/grpc
    headers: :status=200 content-type=application/grpc
5. XHTTP packet-up:           300000 bytes, TCP connections: 2
    conn 0: GET /xh-7f3a/c06e8554-449c-42c4-ba2d-54d795fa0d47
    conn 1: POST /xh-7f3a/c06e8554-449c-42c4-ba2d-54d795fa0d47/0
    conn 1: 200 OK
6. XHTTP stream-one:          300000 bytes, TCP connections: 1
    conn 0: POST /xh-7f3a/
--- 2. nginx as a reverse proxy on port 80: the path /ws-7f3a goes to Xray
7. WebSocket via nginx:       300000 bytes, TCP connections: 1
    GET / from the outside: <h1>site</h1>
    nginx access log:
      10.20.0.10 "GET /ws-7f3a HTTP/1.1" 101 300272 "-" "Mozilla/5.0 (Windows NT 10.0; Win
      10.20.0.10 "GET / HTTP/1.1" 200 14 "-" "curl/8.5.0"
--- cleanup
0
```

Разберём.

**Проверка.** Оба файла прошли `xray run -test`, но Xray предупредил, что gRPC, HTTPUpgrade и WebSocket устарели и могут быть удалены.

**RAW.** Одно TCP-соединение, и первые байты клиента - это сам VLESS: версия `00` и сразу за ней UUID, тот же, что в настройках. Без TLS его видит любой на пути - поэтому голый VLESS Xray разрешает только к частным адресам (урок 90).

**WebSocket и HTTPUpgrade.** Тоже одно соединение, но начинается оно с `GET` на наш путь с `Upgrade: websocket` и ответа `101 Switching Protocols`; дальше идут данные. По главным заголовкам рукопожатия эти транспорты почти не отличить: `Upgrade: websocket` и `Sec-WebSocket-Key` шлёт и HTTPUpgrade, различаются мелочи вроде регистра букв в именах заголовков. Сильнее отличаются данные после рукопожатия: у WebSocket это кадры с заголовками (кадры клиента ещё и замаскированы XOR, RFC 6455, разд. 5.3), а у HTTPUpgrade сразу идут байты VLESS.

**gRPC.** tshark разобрал HTTP/2 без TLS (мы подсказали ему порт опцией `-d`): клиент открыл поток `POST /svc7f3a/Tun` с `content-type: application/grpc`, сервер ответил `200`. Всё скачивание прошло в этом потоке.

**XHTTP packet-up.** Уже два TCP-соединения (`conn 0` и `conn 1` - номера соединений в записи): в одном долгий `GET /xh-7f3a/<сессия>`, ответ на который и принёс файл, в другом `POST /xh-7f3a/<сессия>/0` - первый пакет вверх с запросом клиента. Строка `200 OK` - ответ на POST; ответ на долгий GET идёт потоком, и tshark, как и в stream-one ниже, не выделил его как законченный ответ HTTP. Сессия - случайный идентификатор, по которому сервер собирает две половины вместе. Для большой загрузки вверх номеров было бы много: `/1`, `/2`... Два соединения здесь потому, что без TLS используется HTTP/1.1; по HTTP/2 оба запроса шли бы в одном.

**XHTTP stream-one.** Одно соединение и один `POST` на путь, без сессии в адресе: и запрос, и файл прошли в нём потоком. Отдельной строки с ответом сервера в выводе нет: ответ тоже идёт потоком, и tshark не выделил его как законченный ответ HTTP; для нас важен сам единственный `POST`.

**nginx.** Через путь `/ws-7f3a` клиент скачал файл: nginx как обратный прокси передал соединение на вход Xray за ним, а запрос `GET /` обслужил сам. Посредник видит и записывает в журнал всё на своём уровне: путь, код ответа (`101` - переход на WebSocket), сколько байтов отправлено клиенту (около 300 КБ) и заголовок `User-Agent`. Последнему верить нельзя: его заявляет сам клиент - curl называет себя curl, а клиент Xray по умолчанию подставляет строку браузера Chrome.

В конце `0`: все пространства имён удалены.

## Безопасность: транспорт меняет обёртку, а не защиту

Принцип: **транспорт отвечает за то, как данные проходят через сеть и посредников, но не за их защиту**. Шифрование и подлинность даёт слой `security` (TLS или REALITY) или шифрование самого протокола (VLESS Encryption, урок 90), а доступ - UUID.

Что из этого следует:

- **без шифрования всё видно**: путь, заголовки и сам VLESS с UUID идут открытым текстом при любом транспорте (в шаге RAW UUID виден прямо в первых байтах); транспорт на основе HTTP ничего не прячет;
- **посредник видит всё, что под его TLS**: если TLS заканчивается на nginx или CDN, они видят путь, заголовки и поток VLESS (UUID, адреса назначения), если сам протокол внутри не шифрует (без VLESS Encryption); посредник - это доверенная сторона, а у CDN - ещё и чужая компания;
- **путь - не пароль**: его видят посредник и его журналы, а без TLS - любой на пути; кто знает путь, доберётся до входа Xray, поэтому доступ всё равно держится на UUID;
- **адрес клиента за посредником**: Xray видит адрес nginx, а не клиента. Заголовку `X-Forwarded-For` можно верить только от своего посредника (урок 84). В Xray 26.11.9 без настройки `sockopt.trustedXForwardedFor` он игнорируется; эта настройка - список заголовков-меток, и если в запросе есть любой из них, Xray берёт из `X-Forwarded-For` **первый** (левый) адрес. Поэтому свой посредник должен не дописывать адрес к присланному клиентом списку, а заменять заголовок целиком, и сам добавлять метку, которую клиент не может подделать через него;
- **служебные входы - на 127.0.0.1**: как вход `9002` в опыте, к которому ходит только nginx (урок 92);
- **устаревшие транспорты** (WebSocket, HTTPUpgrade, gRPC) работают, но их особенности известны и описаны в документации, а удалённые (`h2`, `quic`) не запустятся после обновления.

## Итог

- Транспорт (`network`, в новой документации `method`) определяет, как байты VLESS идут по сети поверх TLS или REALITY: RAW - прямо в TCP; WebSocket, HTTPUpgrade, gRPC и XHTTP заворачивают их в HTTP - главным образом чтобы пройти через nginx или CDN, которые распределяют запросы по путям.
- WebSocket и HTTPUpgrade начинаются с `GET` с `Upgrade: websocket` и ответа `101`, в Xray работают только на HTTP/1.1; gRPC - поток `POST /<сервис>/Tun` в HTTP/2; все три в Xray 26.11.9 устарели, а транспорты `h2`, `h3` и `quic` удалены.
- XHTTP - обычные HTTP-запросы на HTTP/1.1, 2 или 3: packet-up (долгий GET вниз и нумерованные POST вверх), stream-up и stream-one.
- Vision с TLS или REALITY работает только на RAW (с VLESS Encryption - на любом транспорте); REALITY - с RAW, XHTTP и gRPC.
- Защиту даёт TLS, REALITY или VLESS Encryption, а не транспорт; посредник, на котором заканчивается TLS, видит всё внутри; путь - не пароль; `X-Forwarded-For` - только от своего посредника.

## Что почитать

- Документация Xray (xtls.github.io): раздел о транспортах (RAW, WebSocket, HTTPUpgrade, gRPC) и описание XHTTP в обсуждении XTLS/Xray-core #4113 ("XHTTP: Beyond REALITY"); `sockopt.trustedXForwardedFor`.
- RFC 6455 (WebSocket), разд. 1.3 и 4 - рукопожатие; RFC 9113 (HTTP/2); RFC 9110, разд. 7.8 (Upgrade).
