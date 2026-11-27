# Урок 94. REALITY: рукопожатие и почему его трудно обнаружить

В уроке 93 мы разобрали идею REALITY: сервер пересылает посторонних к настоящему целевому сайту, а своего клиента узнаёт по зашифрованной метке в ClientHello. Теперь пройдём рукопожатие по шагам: что сервер берёт у сайта, чем свой клиент убеждается, что говорит со своим сервером, и почему снаружи эти соединения так похожи на обращения к сайту. А в конце - что всё-таки остаётся видно. Источники - исходный код REALITY (github.com/XTLS/REALITY, версия из Xray 26.11.9) и клиента в Xray-core, README проекта и документация Xray, RFC 8446.

## Рукопожатие по шагам

1. **Клиент собирает ClientHello** через uTLS по образцу браузера (fingerprint, урок 93). В key_share уже лежит его эфемерный ключ. Из эфемерного закрытого ключа и открытого ключа сервера клиент получает общий секрет, выводит из него ключ (HKDF) и шифрует метку: версию Xray, время и shortId. Шифр AES-GCM привязывает метку ко всему ClientHello, а результат, 32 байта, ложится в поле session_id.

2. **Сервер принимает TCP-соединение и сразу открывает своё соединение к целевому сайту.** Каждый байт ClientHello уходит сайту, а сервер одновременно читает его сам. Проверки идут по порядку: TLS 1.3 и SNI из serverNames, наличие ключа X25519MLKEM768 в key_share, затем общий секрет из своего закрытого ключа, расшифровка метки, версия клиента (если заданы `minClientVer` или `maxClientVer`), время (если задан `maxTimeDiff`) и shortId.

3. **Не свой - пересылка.** Если любая проверка не прошла, сервер больше не вмешивается: байты идут между клиентом и сайтом в обе стороны, как при пробросе порта. Посторонний говорит с настоящим сайтом, видит его настоящий сертификат и получает его страницы.

4. **Свой - сервер ждёт ответа сайта.** Сайт отвечает на тот же ClientHello: ServerHello и следом зашифрованные записи. Сервер проверяет, что это TLS 1.3 с обменом X25519 или X25519MLKEM768, запоминает размеры записей и отправляет клиенту **ServerHello сайта почти байт в байт**: заменён только ключ в key_share. Больше сервер сайту ничего не отправляет, а после своего рукопожатия закрывает соединение с ним.

5. **Сервер ведёт рукопожатие TLS 1.3 сам.** Ключи сессии выводятся из ключа клиента в key_share и нового эфемерного ключа сервера, а не из постоянного ключа сервера; поэтому даже утечка закрытого ключа сервера не раскроет записанный ранее трафик. Сервер отправляет EncryptedExtensions, сертификат, CertificateVerify и Finished, **дополняя каждую запись до размера соответствующей записи сайта** в этом соединении. Сертификат - **временный**: почти пустой (без имени и сроков) с ключом Ed25519, созданным при запуске сервера, а вместо подписи в нём лежит код HMAC-SHA512 от этого ключа на ключе метки. После рукопожатия сервер отправляет ещё несколько пустых записей тех размеров, что сайт присылает сразу после рукопожатия (обычно это NewSessionTicket); их он узнаёт пробными подключениями к сайту при запуске.

6. **Клиент проверяет сертификат.** Если HMAC совпал, это свой сервер: посчитать такой код можно только зная общий секрет, а его не получить без закрытого ключа сервера (или эфемерного ключа клиента). Дальше внутри идёт VLESS.

У клиента три возможных исхода:

- **временный сертификат с верным HMAC** - свой сервер, прокси работает;
- **настоящий сертификат, которому клиент доверяет**, - метку не приняли, по пути соединение перенаправили к сайту или посредник предъявил сертификат от доверенного центра (данных прокси он всё равно не получит). Клиент пишет `received real certificate (potential MITM or redirection)` и сообщает об ошибке, но соединение не рвёт: в фоне он, как браузер, запрашивает у сайта по HTTP/2 страницу по пути `spiderX`, а найденные на ней ссылки запоминает и посещает в следующих таких соединениях (у нашего учебного сайта это не выйдет: HTTP/2 он только объявляет, урок 93);
- **недоверенный сертификат** - похоже на атаку посредника: клиент обрывает рукопожатие с ошибкой проверки сертификата.

![Рукопожатие REALITY](img/handshake.png)

## Почему его трудно обнаружить

Наблюдатель на линии видит:

- **ClientHello браузера** с SNI настоящего сайта; метка в session_id неотличима от случайных байтов (урок 93);
- **ServerHello сайта** почти байт в байт: тот же набор шифров, та же группа, отличается только ключ;
- **записи тех же размеров**, что у сайта: записи рукопожатия сервер подгоняет под ответ сайта в этом же соединении, а записи после него - под пробу при запуске;
- **сертификата не видно**: в TLS 1.3 он передаётся уже зашифрованным (урок 79). Это одна из главных причин, почему REALITY требует TLS 1.3: в TLS 1.2 временный сертификат без имени был бы виден открытым текстом (вторая причина - метке нужен ключ клиента из key_share, которого в TLS 1.2 нет);
- **на проверки без ключей отвечает настоящий сайт**: сканер или зонд, подключившись к серверу, получит настоящий сертификат и страницы; ни своего домена, ни своего сертификата, которые можно было бы занести в список, у сервера нет;
- **трафик внутри** - VLESS с flow Vision, который дополняет пакеты вложенного рукопожатия TLS и тем ослабляет признаки "TLS внутри TLS" (урок 90).

## Как это увидеть в Linux

Та же схема, что в уроке 93: клиент `hbh-rc` (`10.20.0.10`), сервер REALITY `hbh-rs` (`10.20.0.1`) и сеть сайтов `hbh-rw` с обычным сайтом `198.51.100.10` и учебным целевым сайтом `www.target.test` (`198.51.100.20:443`, python3, TLS 1.3, сертификат от `Lab CA`). Путь от сервера до целевого сайта сделаем "длинным": `tc netem` добавляет по 20 мс в каждую сторону, то есть 40 мс туда и обратно, а путь клиент - сервер остаётся коротким. Клиенту через `SSL_CERT_FILE` говорим доверять `Lab CA`, как настоящий клиент доверяет сертификату настоящего сайта, и включаем отладку REALITY (`"show": true`), чтобы увидеть, принял ли он временный сертификат. На клиенте три выхода с fingerprint `chrome`: правильный, с чужим shortId и с правильными ключами, но с чужим UUID - как если бы у постороннего оказались открытый ключ и shortId. Каждое соединение записываем tcpdump и разбираем tshark. Нужны Linux (подойдёт WSL2), права sudo, Xray (официальный релиз; у нас в `/opt/hbh-xray`), curl, openssl, python3, tcpdump, tshark и tc; всё создаётся в пространствах имён и удаляется в конце (вместе с файлом `/etc/netns/hbh-rc/hosts`, которым в шаге 5 изображаем DNS наблюдателя).

Создай файл `reality2.sh` и запусти `bash reality2.sh`:
```
set -u
X=$(command -v xray || ls /opt/hbh-xray/xray 2>/dev/null)
for c in curl openssl python3 tcpdump tshark tc; do
  command -v "$c" >/dev/null || { echo "нужны curl, openssl, python3, tcpdump, tshark и tc: sudo apt install curl openssl python3 tcpdump tshark iproute2"; exit 1; }
done
[ -n "$X" ] || { echo "нужен xray: официальный релиз github.com/XTLS/Xray-core (файл xray в PATH)"; exit 1; }
c=hbh-rc; s=hbh-rs; w=hbh-rw
all="$c $s $w"
d=$(mktemp -d); chmod 755 "$d"; mkdir -m 777 "$d/rw"   # rw/ - для записей tcpdump, он сбрасывает права
cleanup() { for n in $all; do sudo ip netns pids $n 2>/dev/null | xargs -r sudo kill; done; sleep 0.5
  for n in $all; do sudo ip netns del $n 2>/dev/null; done; sudo rm -rf /etc/netns/hbh-rc; rm -rf "$d"; }
trap cleanup EXIT
for n in $all; do sudo ip netns del $n 2>/dev/null; sudo ip netns add $n; sudo ip -n $n link set lo up; done
# клиент 10.20.0.10 - сервер REALITY 10.20.0.1 | 198.51.100.1 - сайты: 198.51.100.10 (куда идёт клиент)
# и 198.51.100.20 - "целевой" сайт www.target.test по TLS 1.3, у которого сервер REALITY одалживает рукопожатие
sudo ip link add a0 netns $c type veth peer name a1 netns $s
sudo ip link add b0 netns $w type veth peer name b1 netns $s
sudo ip -n $c addr add 10.20.0.10/24 dev a0;     sudo ip -n $s addr add 10.20.0.1/24 dev a1
sudo ip -n $w addr add 198.51.100.10/24 dev b0;  sudo ip -n $w addr add 198.51.100.20/24 dev b0
sudo ip -n $s addr add 198.51.100.1/24 dev b1
for x in "$c a0" "$s a1" "$w b0" "$s b1"; do set -- $x; sudo ip -n $1 link set $2 up; done
# путь сервер REALITY - целевой сайт "длиннее": по 20 мс в каждую сторону (RTT 40 мс), путь клиент - сервер короткий
sudo ip netns exec $s tc qdisc add dev b1 root netem delay 20ms && sudo ip netns exec $w tc qdisc add dev b0 root netem delay 20ms \
  || { echo "нет модуля netem (в Ubuntu - пакет linux-modules-extra-$(uname -r))"; exit 1; }
(sudo ip netns exec $w python3 -c '
import http.server
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        b = b"hello from the site\n"; self.send_response(200); self.send_header("Content-Length", str(len(b))); self.end_headers(); self.wfile.write(b)
    def log_message(self, *a): pass
http.server.HTTPServer(("198.51.100.10", 80), H).serve_forever()' >/dev/null 2>&1 &)
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -days 1 -subj "/CN=Lab CA" \
  -addext "basicConstraints=critical,CA:TRUE" -keyout "$d/ca.key" -out "$d/ca.crt" 2>/dev/null
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -subj "/CN=www.target.test" -keyout "$d/t.key" -out "$d/t.csr" 2>/dev/null
printf 'subjectAltName=DNS:www.target.test\n' > "$d/t.cnf"
openssl x509 -req -in "$d/t.csr" -CA "$d/ca.crt" -CAkey "$d/ca.key" -CAcreateserial -days 1 -extfile "$d/t.cnf" -out "$d/t.crt" 2>/dev/null
(sudo ip netns exec $w python3 -c '
import http.server, ssl, sys
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        b = b"<h1>The real www.target.test</h1>\n"; self.send_response(200); self.send_header("Content-Length", str(len(b))); self.end_headers(); self.wfile.write(b)
    def log_message(self, *a): pass
ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER); ctx.minimum_version = ssl.TLSVersion.TLSv1_3
ctx.load_cert_chain(sys.argv[1], sys.argv[2]); ctx.set_alpn_protocols(["h2", "http/1.1"])
class S(http.server.ThreadingHTTPServer):   # TLS - в потоке каждого соединения, чтобы одно зависшее не держало остальные
    def finish_request(self, sock, addr): super().finish_request(ctx.wrap_socket(sock, server_side=True), addr)
S(("198.51.100.20", 443), H).serve_forever()' "$d/t.crt" "$d/t.key" >/dev/null 2>&1 &)
k=$($X x25519); priv=$(echo "$k" | awk -F': ' '/^PrivateKey/ {print $2}'); pub=$(echo "$k" | awk -F': ' '/PublicKey/ {print $2}')
id=$($X uuid); sid=$(openssl rand -hex 4)
cat > "$d/server.json" <<EOF
{ "log": { "logLevel": "info", "error": "$d/server-error.log" },
  "inbounds": [ { "listen": "10.20.0.1", "port": 443, "protocol": "vless",
    "settings": { "users": [ { "id": "$id", "flow": "xtls-rprx-vision" } ], "decryption": "none" },
    "streamSettings": { "network": "tcp", "security": "reality",
      "realitySettings": { "target": "198.51.100.20:443", "serverNames": [ "www.target.test" ],
                           "privateKey": "$priv", "shortIds": [ "$sid" ] } } } ],
  "outbounds": [ { "protocol": "freedom", "settings": { "finalRules": [ { "action": "allow", "ip": [ "198.51.100.0/24" ] } ] } } ] }
EOF
ob() { # ob тег UUID shortId
cat <<EOF
    { "tag": "$1", "protocol": "vless",
      "settings": { "address": "10.20.0.1", "port": 443, "id": "$2", "encryption": "none", "flow": "xtls-rprx-vision" },
      "streamSettings": { "network": "tcp", "security": "reality",
        "realitySettings": { "show": true, "serverName": "www.target.test", "fingerprint": "chrome", "password": "$pub", "shortId": "$3" } } }
EOF
}
cat > "$d/client.json" <<EOF
{ "log": { "logLevel": "warning", "error": "$d/client-error.log" },
  "inbounds": [
    { "tag": "in-ok",  "listen": "127.0.0.1", "port": 1080, "protocol": "socks" },
    { "tag": "in-sid", "listen": "127.0.0.1", "port": 1081, "protocol": "socks" },
    { "tag": "in-uid", "listen": "127.0.0.1", "port": 1082, "protocol": "socks" } ],
  "outbounds": [
$(ob ok "$id" "$sid"),
$(ob bad-sid "$id" "$(openssl rand -hex 4)"),
$(ob leaked "$($X uuid)" "$sid") ],
  "routing": { "rules": [
    { "inboundTag": [ "in-ok" ], "outboundTag": "ok" },
    { "inboundTag": [ "in-sid" ], "outboundTag": "bad-sid" },
    { "inboundTag": [ "in-uid" ], "outboundTag": "leaked" } ] } }
EOF
for f in server client; do $X run -test -c "$d/$f.json" >/dev/null 2>&1 || { echo "$f.json: config error"; exit 1; }; done
touch "$d"/server-error.log "$d"/client-error.log "$d"/client-show.log   # от своего имени, иначе Xray под sudo создаст их только для root
(sudo ip netns exec $s "$X" run -c "$d/server.json" >/dev/null 2>&1 &)
# "show": true - клиент печатает отладку REALITY в стандартный вывод, в том числе Verified: принят ли временный сертификат
# SSL_CERT_FILE: клиент доверяет нашему Lab CA, как настоящий клиент доверяет сертификату настоящего сайта
(sudo ip netns exec $c env SSL_CERT_FILE="$d/ca.crt" "$X" run -c "$d/client.json" > "$d/client-show.log" 2>&1 &)
sleep 7   # сервер в начале работы сам подключается к целевому сайту и узнаёт размеры его записей
try() { # try файл-записи порт: HTTP-код curl и решение клиента о сертификате в первом соединении
  (sudo ip netns exec $c tcpdump -i a0 -U --immediate-mode -w "$d/rw/$1.pcap" tcp port 443 >/dev/null 2>&1 &); sleep 1
  n=$(wc -l < "$d/client-show.log")
  code=$(sudo ip netns exec $c curl -s -m 8 --socks5-hostname 127.0.0.1:$2 -o /dev/null -w '%{http_code}' http://198.51.100.10/)
  sleep 1; sudo pkill -f "^tcpdump -i a0 -U --immediate-mode -w $d/rw/$1.pcap"; sleep 0.5
  echo "HTTP $code, client: $(tail -n +$((n + 1)) "$d/client-show.log" | grep -m1 -oE 'uConn.Verified: (true|false)')"
}
echo '--- 1. three clients, all with a Chrome ClientHello and SNI www.target.test'
echo "  right keys, right UUID:          $(try ok 1080)"
echo "  wrong shortId:                   $(try sid 1081)"
echo "  right keys, someone else's UUID: $(try uid 1082)"
echo '--- 2. the logs'
grep -m1 -o 'REALITY: received real certificate.*' "$d/client-error.log" | sed 's/^/  client: /'
grep -m1 -o 'invalid request user id' "$d/server-error.log" | sed 's/^/  server: /'
echo '--- 3. sizes of the TLS records the server sends back (first connection of each client)'
for f in ok sid; do
  tshark -r "$d/rw/$f.pcap" -Y 'ip.src==10.20.0.1 && tls' -T fields -e tcp.stream -e tls.record.length 2>/dev/null \
    | awk -v f=$f '$1==0 {gsub(","," ",$2); r=r" "$2} END {split(r,a," "); s=""; for (i=1;i<=6 && i in a;i++) s=s a[i] " "; printf "  %-30s %s...\n", (f=="ok" ? "imitated by REALITY (ours):" : "the real site (not ours):"), s}'
done
echo '--- 4. timing seen by the client: TCP handshake vs TLS handshake (first connection)'
for f in ok sid; do
  tshark -r "$d/rw/$f.pcap" -Y 'tcp.stream==0' -T fields -e frame.time_relative -e tcp.flags.syn -e tcp.flags.ack -e tls.handshake.type 2>/dev/null \
    | awk -v f=$f '($2=="1" || $2=="True") && ($3=="0" || $3=="False") && !syn {syn=$1} ($2=="1" || $2=="True") && ($3=="1" || $3=="True") && !sa {sa=$1} $4~/(^|,)1(,|$)/ && !ch {ch=$1} $4~/(^|,)2(,|$)/ && !sh {sh=$1}
        END {printf "  %-30s SYN -> SYN-ACK %.2f ms, ClientHello -> ServerHello %.1f ms\n", (f=="ok" ? "ours:" : "not ours:"), (sa-syn)*1000, (sh-ch)*1000}'
done
echo '--- 5. what an observer can compare: the SNI and the address it went to'
sudo mkdir -p /etc/netns/$c; echo "198.51.100.20 www.target.test" | sudo tee /etc/netns/$c/hosts >/dev/null   # "DNS" наблюдателя
tshark -r "$d/rw/ok.pcap" -Y 'tls.handshake.type==1' -T fields -e tls.handshake.extensions_server_name -e ip.dst 2>/dev/null | head -1 \
  | awk '{printf "  ClientHello: SNI %s, sent to %s\n", $1, $2}'
echo "  www.target.test resolves to: $(sudo ip netns exec $c getent hosts www.target.test | awk '{print $1}')"
sudo rm -rf /etc/netns/$c
echo '--- cleanup'
cleanup; trap - EXIT
ip netns list | grep -cE "^hbh-(rc|rs|rw)( |$)"
```

Вот что получилось на нашем сервере (Xray 26.11.9, tshark 4.2.2):
```
--- 1. three clients, all with a Chrome ClientHello and SNI www.target.test
  right keys, right UUID:          HTTP 200, client: uConn.Verified: true
  wrong shortId:                   HTTP 000, client: uConn.Verified: false
  right keys, someone else's UUID: HTTP 000, client: uConn.Verified: true
--- 2. the logs
  client: REALITY: received real certificate (potential MITM or redirection)
  server: invalid request user id
--- 3. sizes of the TLS records the server sends back (first connection of each client)
  imitated by REALITY (ours):    122 1 32 429 95 69 ...
  the real site (not ours):      122 1 32 429 96 69 ...
--- 4. timing seen by the client: TCP handshake vs TLS handshake (first connection)
  ours:                          SYN -> SYN-ACK 0.02 ms, ClientHello -> ServerHello 81.0 ms
  not ours:                      SYN -> SYN-ACK 0.03 ms, ClientHello -> ServerHello 81.2 ms
--- 5. what an observer can compare: the SNI and the address it went to
  ClientHello: SNI www.target.test, sent to 10.20.0.1
  www.target.test resolves to: 198.51.100.20
--- cleanup
0
```

Разберём.

**Шаг 1: три клиента.** Правильный клиент получил страницу (`HTTP 200`), и отладка показала `Verified: true` - он принял временный сертификат. Клиент с чужим shortId ничего не получил (`000` - ответа HTTP нет) и `Verified: false`: сервер его не узнал и переслал к сайту, а сайт показал свой настоящий сертификат. Самое интересное - третий: у него чужой UUID, но открытый ключ и shortId правильные, и он тоже получил `Verified: true`. Значит, сервер REALITY признал его своим и провёл рукопожатие сам - то есть тот, у кого есть открытый ключ и shortId, может убедиться, что перед ним сервер REALITY. Прокси он всё равно не получил: UUID проверяет уже VLESS.

**Шаг 2: журналы.** Клиент с чужим shortId записал `received real certificate (potential MITM or redirection)`. Сервер отверг третьего на уровне VLESS: `invalid request user id` (урок 92).

**Шаг 3: размеры записей.** Первые шесть записей от сервера в первом соединении каждого клиента (длина записи без 5-байтового заголовка): ServerHello (122 байта), ChangeCipherSpec (1 байт - режим совместимости с промежуточными устройствами, RFC 8446, прил. D.4), затем зашифрованные EncryptedExtensions, Certificate, CertificateVerify и Finished. Для своего клиента все эти записи сделал сервер REALITY, для чужого - настоящий сайт. Размеры совпали, кроме CertificateVerify, который отличается на байт: в нём подпись ECDSA учебного сайта, а её длина меняется от соединения к соединению на байт-два. Сервер REALITY копирует размеры из ответа сайта в том же соединении, а сайт в двух разных соединениях ответил записями чуть разной длины - так что и у самого сайта они не постоянны. Временный сертификат при этом дополнен до размера настоящей цепочки.

**Шаг 4: время.** На TCP сервер отвечает сам и сразу: SYN-ACK пришёл через сотые доли миллисекунды. А ServerHello в обоих случаях пришёл через 81 мс: сервер сначала подключается к сайту (один круг по "длинному" пути, 40 мс), потом передаёт ему ClientHello и ждёт ServerHello (ещё 40 мс). Свой и чужой здесь неотличимы друг от друга, но от обычного сайта отличаются: у обычного веб-сервера ServerHello приходит примерно через то же время, что SYN-ACK.

**Шаг 5: имя и адрес.** ClientHello говорит, что клиент идёт на `www.target.test`, а отправлен он на `10.20.0.1`. "DNS наблюдателя" (здесь - файл hosts в пространстве имён клиента) говорит, что `www.target.test` - это `198.51.100.20`. Наблюдатель может сравнить одно с другим.

В конце `0`: все пространства имён удалены.

## Безопасность: слабые места и типичные ошибки

Принцип: **REALITY прячет рукопожатие, но не обстоятельства соединения** - куда оно идёт, сколько длится, сколько данных несёт и как быстро отвечает сервер. Эти признаки не доказывают прокси по отдельности, но складываются вместе.

Что остаётся видно наблюдателю:

- **имя и адрес не совпадают**: адрес, на который ушёл ClientHello, не входит в адреса, которые DNS даёт для имени из SNI (шаг 5); часто он к тому же из чужой сети - владельца адреса и его автономную систему легко узнать (уроки 23 и 33);
- **встречное соединение**: на каждое входящее соединение (даже от сканера) сервер сразу открывает своё соединение к сайту; наблюдатель рядом с сервером видит эти пары;
- **задержка ответа**: TLS отвечает заметно позже, чем TCP, потому что ответа ждут от сайта (шаг 4). То же бывает у обычных обратных прокси, поэтому это подсказка, а не доказательство;
- **активная проверка с утёкшими данными**: тот, у кого есть открытый ключ и shortId, отличит сервер REALITY от сайта (шаг 1). Трафик чужих клиентов он этим не прочитает;
- **поведение трафика**: долгие соединения с большим объёмом данных к "сайту", к которому обычно ходят иначе; без Vision - ещё и размеры вложенного TLS (уроки 88 и 90);
- **поведение клиента**: uTLS повторяет конкретную версию браузера; если версия устарела или подражание где-то неточно, ClientHello может отличаться от настоящего браузера (урок 88).

Что держит защиту и что её ломает:

- **закрытый ключ сервера** - основа всего: с ним можно выдать себя за сервер и читать метки (но не записанный ранее трафик); при утечке закрытого ключа пару ключей заменяют на сервере и у всех клиентов;
- **открытый ключ и shortId** - с ними сервер можно распознать (шаг 1), поэтому они не для публикации; раздельные shortId и UUID позволяют отозвать доступ одного человека, не трогая остальных;
- **от посредника прокси защищает HMAC, а не доверие к центрам сертификации**: подставить свой временный сертификат посредник не может без закрытого ключа сервера; проверка цепочки у клиента только отличает настоящий сайт (обход spiderX) от явной подделки (обрыв);
- **подробные журналы на сервере** - адреса и UUID пользователей (урок 92).

## Итог

- Сервер REALITY при каждом соединении подключается к целевому сайту и передаёт ему ClientHello; чужие получают ответ сайта через прозрачную пересылку.
- Своему клиенту сервер отвечает сам: отправляет ServerHello сайта со своим ключом, ведёт TLS 1.3 сам, дополняет записи до размеров записей сайта и выдаёт временный сертификат с HMAC от общего секрета.
- Клиент различает три исхода: временный сертификат с верным HMAC (прокси работает), настоящий доверенный (метку не приняли - ошибка и обход сайта в фоне, spiderX) и недоверенный (обрыв); от посредника защищает HMAC, а не центры сертификации.
- Трудно обнаружить, потому что ClientHello браузерный, ServerHello и размеры записей - как у сайта, сертификат в TLS 1.3 зашифрован, а на проверки отвечает настоящий сайт.
- Остаётся видно: адрес не совпадает с DNS для имени из SNI, встречное соединение сервера к сайту, лишняя задержка TLS по сравнению с TCP, поведение трафика; с открытым ключом и shortId сервер можно распознать активно.

## Что почитать

- README проекта REALITY (github.com/XTLS/REALITY) и документация Xray (xtls.github.io): `realitySettings`, в том числе `spiderX` и `mldsa65Seed` (дополнительная постквантовая подпись временного сертификата).
- RFC 8446: разд. 2 (обзор рукопожатия TLS 1.3), 4.4.2 (Certificate - зашифрованная часть рукопожатия), 4.1.3 (ServerHello).
