# Урок 93. REALITY: идея, ключи X25519, shortId, fingerprint

В уроке 90 мы видели, что VLESS без своего шифрования (VLESS Encryption) работает внутри TLS. Обычный TLS требует своего домена и сертификата, а значит, сервер выдаёт себя этим доменом. **REALITY** (2023, автор RPRX, проект Xray) - слой безопасности, который занимает место TLS, но обходится без своего сертификата: сервер "одалживает" рукопожатие у настоящего чужого сайта. Посторонний, подключившись к серверу, получает настоящий сертификат и страницы этого сайта, а свой клиент незаметно для наблюдателя проходит проверку и получает доступ к прокси. В этом уроке разберём идею и настройки REALITY, а в следующем - само рукопожатие и слабые места. Источники - документация Xray, README и исходный код проекта REALITY (github.com/XTLS/REALITY) и Xray 26.11.9.

## Идея

У сервера REALITY есть адрес **целевого сайта** (`target`; старое имя того же поля - `dest`) - настоящего HTTPS-сервера - и список имён (`serverNames`), под которыми к нему могут обращаться. Когда приходит соединение, сервер сразу передаёт ClientHello целевому сайту и смотрит на него сам:

- если это **не свой клиент** (браузер, сканер, зонд), сервер просто остаётся **прозрачным посредником**: пересылает байты в обе стороны между ним и целевым сайтом. Посторонний проходит рукопожатие TLS с настоящим сайтом, видит его настоящий сертификат и получает его страницы. Подделывать ничего не нужно - отвечает сам сайт;
- если в ClientHello есть правильная **метка своего клиента**, сервер дожидается ответа целевого сайта (ServerHello), берёт его параметры и размеры записей за образец и дальше ведёт рукопожатие TLS 1.3 сам, с собственным ключом. Вместо сертификата сайта клиент получает временный сертификат, в поле подписи которого лежит код HMAC от общего секрета: так клиент убеждается, что говорит со своим сервером (подробно - в уроке 94). Дальше внутри идут данные VLESS.

Снаружи оба случая выглядят как подключение к одному и тому же сайту: в SNI - его имя (урок 80), ClientHello похож на браузерный. Отличие спрятано внутри ClientHello и зашифровано.

## Ключи X25519

Как сервер узнаёт своего клиента, не раскрывая этого наблюдателю? С помощью обмена Диффи-Хеллмана на X25519 (урок 72):

- у сервера есть **постоянная пара ключей X25519**. Закрытый ключ (`privateKey`) хранится только на сервере, открытый раздаётся своим клиентам вместе с UUID. В настройках клиента это поле `password` (старое имя - `publicKey`), а `xray x25519` подписывает его как `Password (PublicKey)`;
- в каждом ClientHello TLS 1.3 у клиента и так есть **эфемерный ключ** в расширении key_share (урок 79): открытую половину видят все, закрытая остаётся у клиента. Из своего эфемерного закрытого ключа и открытого ключа сервера клиент получает общий секрет. Сервер получает тот же секрет из открытого эфемерного ключа клиента и своего закрытого ключа;
- из секрета клиент выводит ключ (HKDF) и шифрует AES-GCM 16 байт: версию Xray, время в секундах и shortId. Вместе с проверочным тегом получается 32 байта, и они ложатся в поле **session_id** ClientHello. Весь остальной ClientHello участвует в проверке тега, поэтому метку нельзя переложить в другой ClientHello. В TLS 1.3 поле session_id служит только для совместимости и обычно заполнено случайными байтами, поэтому зашифрованная метка от них неотличима.

Прочитать метку может только владелец закрытого ключа сервера. А **сделать** правильную метку может любой, у кого есть открытый ключ и действующий shortId: закрытый ключ сервера для этого не нужен. Трафик чужих клиентов он этим не прочитает и сервер не подделает, но сможет убедиться, что перед ним сервер REALITY. Поэтому документация просит не публиковать и открытый ключ. Подробно рукопожатие - в уроке 94.

## shortId и serverNames

- **shortId** - короткая строка из шестнадцатеричных цифр, чётной длины до 16 символов (до 8 байт; короткое значение дополняется нулями). Клиент добавляет его в метку. На сервере задаётся список допустимых `shortIds`; с их помощью можно выдавать разным людям разные значения и отзывать их по отдельности. Пустая строка в списке разрешает клиента без shortId.
- **serverNames** - список имён, которые сервер примет в SNI своего клиента. Вместе с версией TLS 1.3 это первые проверки: ClientHello с другим SNI сервер сразу считает чужим и пересылает к сайту. Поэтому в списке - имена самого целевого сайта: посторонний с таким SNI получит ответ сайта под тем же именем.

Есть и проверка времени: метка содержит время клиента, и если на сервере задан `maxTimeDiff` (в миллисекундах; по умолчанию 0 - время не проверяется), он отвергает метки, время которых расходится с его часами больше допустимого. Тогда часы сторон должны совпадать в этих пределах.

## fingerprint

Если ClientHello своего клиента отличается от браузерного (урок 88), его можно отличить и без расшифровки. Поэтому клиент REALITY с помощью библиотеки **uTLS** воспроизводит ClientHello конкретного браузера: параметр `fingerprint`.

В Xray 26.11.9 выбор ограничен: сервер считает чужим любой ClientHello без постквантового ключа X25519MLKEM768 в key_share (уроки 79 и 90), даже с правильной меткой. Документация гарантирует работу только для `chrome`, `firefox` и `safari`. Другие варианты uTLS (например, `ios` или `edge`) повторяют старые версии браузеров без такого ключа - в опыте клиент с `ios` и правильными ключами не прошёл.

## Требования к целевому сайту

Сервер REALITY повторяет за целевым сайтом рукопожатие TLS 1.3 и берёт за образец его ServerHello. Поэтому сайт должен поддерживать **TLS 1.3** с обменом X25519 или X25519MLKEM768. README проекта REALITY называет минимальными требованиями TLS 1.3 и **HTTP/2** (h2). Самому рукопожатию своего клиента h2 не нужен, он нужен поведению вокруг него: браузерный ClientHello предлагает h2 первым, а клиент, получивший настоящий сертификат, ходит по сайту по HTTP/2 (урок 94).

В настоящей сети целевой сайт - **чужой** сервер в интернете: сервер REALITY пересылает к нему всех посторонних и опирается на его имя. Мы в опыте используем собственный учебный сайт в пространстве имён.

![Как сервер REALITY отличает своих от чужих](img/reality.png)

## Как это увидеть в Linux

Соберём три пространства имён: клиент `hbh-qc` (`10.20.0.10`), сервер REALITY `hbh-qs` (`10.20.0.1`) и сеть сайтов `hbh-qw`: обычный сайт `198.51.100.10`, куда пойдёт клиент через прокси, и **учебный целевой сайт** `www.target.test` на `198.51.100.20:443` (небольшой сервер на python3 с TLS 1.3 и сертификатом от своего центра `Lab CA`; в ALPN он объявляет h2 и http/1.1, как настоящий сайт, но сам HTTP/2 не понимает, поэтому обход сайта клиентом в шаге 4 у нас не удаётся). Клиенту Xray мы через переменную `SSL_CERT_FILE` говорим доверять этому центру - так же, как настоящий клиент доверяет сертификату настоящего сайта. Сгенерируем ключи `xray x25519` и случайный shortId, на сервере поднимем вход VLESS с flow Vision и REALITY, на клиенте - четыре SOCKS-входа с выходами REALITY: правильный, с чужим shortId, с чужим открытым ключом и с правильными ключами, но с fingerprint `ios`. Затем откроем адрес сервера как обычный посетитель и посмотрим на ClientHello на линии. Нужны Linux (подойдёт WSL2), права sudo, Xray (официальный релиз; у нас в `/opt/hbh-xray`), curl, openssl, python3, tcpdump и tshark; всё создаётся в пространствах имён и удаляется в конце.

Создай файл `reality.sh` и запусти `bash reality.sh`:
```
set -u
X=$(command -v xray || ls /opt/hbh-xray/xray 2>/dev/null)
for c in curl openssl python3 tcpdump tshark; do
  command -v "$c" >/dev/null || { echo "нужны curl, openssl, python3, tcpdump и tshark: sudo apt install curl openssl python3 tcpdump tshark"; exit 1; }
done
[ -n "$X" ] || { echo "нужен xray: официальный релиз github.com/XTLS/Xray-core (файл xray в PATH)"; exit 1; }
c=hbh-qc; s=hbh-qs; w=hbh-qw
all="$c $s $w"
d=$(mktemp -d); chmod 755 "$d"; mkdir -m 777 "$d/rw"   # rw/ - для записей tcpdump, он сбрасывает права
cleanup() { for n in $all; do sudo ip netns pids $n 2>/dev/null | xargs -r sudo kill; done; sleep 0.5
  for n in $all; do sudo ip netns del $n 2>/dev/null; done; rm -rf "$d"; }
trap cleanup EXIT
for n in $all; do sudo ip netns del $n 2>/dev/null; sudo ip netns add $n; sudo ip -n $n link set lo up; done
# клиент 10.20.0.10 - сервер REALITY 10.20.0.1 | 198.51.100.1 - сайты: 198.51.100.10 (куда идёт клиент)
# и 198.51.100.20 - "целевой" сайт www.target.test по TLS 1.3 (python3, ALPN h2 и http/1.1), у которого сервер REALITY одалживает рукопожатие
sudo ip link add a0 netns $c type veth peer name a1 netns $s
sudo ip link add b0 netns $w type veth peer name b1 netns $s
sudo ip -n $c addr add 10.20.0.10/24 dev a0;     sudo ip -n $s addr add 10.20.0.1/24 dev a1
sudo ip -n $w addr add 198.51.100.10/24 dev b0;  sudo ip -n $w addr add 198.51.100.20/24 dev b0
sudo ip -n $s addr add 198.51.100.1/24 dev b1
for x in "$c a0" "$s a1" "$w b0" "$s b1"; do set -- $x; sudo ip -n $1 link set $2 up; done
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
echo '--- 1. REALITY keys: X25519, the server keeps the private one'
k=$($X x25519); priv=$(echo "$k" | awk -F': ' '/^PrivateKey/ {print $2}'); pub=$(echo "$k" | awk -F': ' '/PublicKey/ {print $2}')
echo "$k" | sed -E 's/(: .{6}).*/\1.../; s/^/  /'
id=$($X uuid); sid=$(openssl rand -hex 4)
echo "  shortId: $sid"
cat > "$d/server.json" <<EOF
{ "log": { "logLevel": "info", "error": "$d/server-error.log" },
  "inbounds": [ { "listen": "10.20.0.1", "port": 443, "protocol": "vless",
    "settings": { "users": [ { "id": "$id", "flow": "xtls-rprx-vision" } ], "decryption": "none" },
    "streamSettings": { "network": "tcp", "security": "reality",
      "realitySettings": { "target": "198.51.100.20:443", "serverNames": [ "www.target.test" ],
                           "privateKey": "$priv", "shortIds": [ "$sid" ] } } } ],
  "outbounds": [ { "protocol": "freedom", "settings": { "finalRules": [ { "action": "allow", "ip": [ "198.51.100.0/24" ] } ] } } ] }
EOF
ob() { # ob тег shortId открытый-ключ fingerprint
cat <<EOF
    { "tag": "$1", "protocol": "vless",
      "settings": { "address": "10.20.0.1", "port": 443, "id": "$id", "encryption": "none", "flow": "xtls-rprx-vision" },
      "streamSettings": { "network": "tcp", "security": "reality",
        "realitySettings": { "serverName": "www.target.test", "fingerprint": "$4", "password": "$3", "shortId": "$2" } } }
EOF
}
cat > "$d/client.json" <<EOF
{ "log": { "logLevel": "warning", "error": "$d/client-error.log" },
  "inbounds": [
    { "tag": "in-ok",  "listen": "127.0.0.1", "port": 1080, "protocol": "socks" },
    { "tag": "in-sid", "listen": "127.0.0.1", "port": 1081, "protocol": "socks" },
    { "tag": "in-key", "listen": "127.0.0.1", "port": 1082, "protocol": "socks" },
    { "tag": "in-old", "listen": "127.0.0.1", "port": 1083, "protocol": "socks" } ],
  "outbounds": [
$(ob ok "$sid" "$pub" chrome),
$(ob bad-sid "$(openssl rand -hex 4)" "$pub" chrome),
$(ob bad-key "$sid" "$($X x25519 | awk -F': ' '/PublicKey/ {print $2}')" chrome),
$(ob old-fp "$sid" "$pub" ios) ],
  "routing": { "rules": [
    { "inboundTag": [ "in-ok" ], "outboundTag": "ok" },
    { "inboundTag": [ "in-sid" ], "outboundTag": "bad-sid" },
    { "inboundTag": [ "in-key" ], "outboundTag": "bad-key" },
    { "inboundTag": [ "in-old" ], "outboundTag": "old-fp" } ] } }
EOF
for f in server client; do echo "  $f.json: $($X run -test -c "$d/$f.json" 2>&1 | grep -oE 'Configuration OK|Failed.*' | head -1 | cut -c1-120)"; done
touch "$d"/server-error.log "$d"/client-error.log   # от своего имени: иначе Xray под sudo создаст их с правами 0600 для root
(sudo ip netns exec $s "$X" run -c "$d/server.json" >/dev/null 2>&1 &)
# SSL_CERT_FILE: клиент доверяет нашему Lab CA, как настоящий клиент доверяет сертификату настоящего сайта
(sudo ip netns exec $c env SSL_CERT_FILE="$d/ca.crt" "$X" run -c "$d/client.json" >/dev/null 2>&1 &)
sleep 2
(sudo ip netns exec $c tcpdump -i a0 -U --immediate-mode -w "$d/rw/r.pcap" tcp port 443 >/dev/null 2>&1 &)
sleep 1
echo '--- 2. the client with the right key and shortId'
r=$(sudo ip netns exec $c curl -s -m 5 --socks5-hostname 127.0.0.1:1080 http://198.51.100.10/); echo "  -> ${r:-no answer}"
echo '--- 3. a visitor opens https://www.target.test on the REALITY server address'
sudo ip netns exec $c curl -sv -m 5 --http1.1 --cacert "$d/ca.crt" --resolve www.target.test:443:10.20.0.1 https://www.target.test/index.html 2>&1 \
  | grep -E '^\*  (subject|issuer):|^\*  SSL certificate verify|SSL connection using|^<h1>' | sed 's/^/  /'
echo '--- 4. a wrong shortId, a wrong public key, and the right keys with an old fingerprint (ios, no post-quantum key)'
for p in 1081:'wrong shortId' 1082:'wrong publicKey' 1083:'fingerprint ios'; do
  r=$(sudo ip netns exec $c curl -s -m 5 --socks5-hostname 127.0.0.1:${p%%:*} http://198.51.100.10/); echo "  ${p#*:} -> ${r:-no answer}"
done
sleep 0.5; sudo pkill -f "^tcpdump -i a0 -U --immediate-mode -w $d/rw/r.pcap"; sleep 0.5
sleep 3
echo "  server log, the reason for each \"not ours\" connection (a line appears when its hand-over to the site ends):"
sed -nE 's/.*REALITY: processed invalid connection from [0-9.:]+: */    /p' "$d/server-error.log" | sort -u
echo "  client log:"; grep -oE 'REALITY: received real certificate.*' "$d/client-error.log" | sort | uniq -c | sed 's/^ */    /'
echo '--- 5. what the wire shows: the ClientHello of each connection'
tshark -r "$d/rw/r.pcap" -Y 'tls.handshake.type==1' -T fields -E separator=' ' \
  -e tls.handshake.extensions_server_name -e tls.handshake.session_id_length -e frame.len 2>/dev/null \
  | awk 'NR==1 {w="the right client"} NR==2 {w="the visitor (curl)"} NR<=2 {printf "  %-19s SNI=%s, session_id %s bytes, frame %s bytes\n", w":", $1, $2, $3}
         NR>2 {n++; if ($1 != "www.target.test") other++} END {printf "  then %d more ClientHello from the three wrong clients, all with SNI www.target.test: %s\n", n, (other ? "no" : "yes")}'
echo '--- cleanup'
cleanup; trap - EXIT
ip netns list | grep -cE "^hbh-(qc|qs|qw)( |$)"
```

Вот что получилось на нашем сервере (Xray 26.11.9, tshark 4.2.2):
```
--- 1. REALITY keys: X25519, the server keeps the private one
  PrivateKey: qC71h5...
  Password (PublicKey): dYim6m...
  Hash32: A13bLJ...
  shortId: abbdd0a9
  server.json: Configuration OK
  client.json: Configuration OK
--- 2. the client with the right key and shortId
  -> hello from the site
--- 3. a visitor opens https://www.target.test on the REALITY server address
  * SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / X25519 / id-ecPublicKey
  *  subject: CN=www.target.test
  *  issuer: CN=Lab CA
  *  SSL certificate verify ok.
  <h1>The real www.target.test</h1>
--- 4. a wrong shortId, a wrong public key, and the right keys with an old fingerprint (ios, no post-quantum key)
  wrong shortId -> no answer
  wrong publicKey -> no answer
  fingerprint ios -> no answer
  server log, the reason for each "not ours" connection (a line appears when its hand-over to the site ends):
    authentication failed or validation criteria not met
  client log:
    15 REALITY: received real certificate (potential MITM or redirection)
--- 5. what the wire shows: the ClientHello of each connection
  the right client:   SNI=www.target.test, session_id 32 bytes, frame 2053 bytes
  the visitor (curl): SNI=www.target.test, session_id 32 bytes, frame 583 bytes
  then 15 more ClientHello from the three wrong clients, all with SNI www.target.test: yes
--- cleanup
0
```

Разберём.

**Шаг 1: ключи.** `xray x25519` выдал пару ключей; закрытый (`PrivateKey`) ушёл в настройки сервера, открытый (`Password (PublicKey)`) - в поле `password` клиента. Мы показываем только начало ключей. Третья строка, `Hash32`, - хэш открытого ключа (BLAKE3); для REALITY она не нужна. shortId - восемь случайных шестнадцатеричных цифр. Оба файла настроек прошли проверку.

**Шаг 2: свой клиент.** С правильным открытым ключом и shortId клиент прошёл и получил страницу сайта через сервер.

**Шаг 3: посторонний.** curl открыл `https://www.target.test` по адресу сервера REALITY, как сделал бы браузер или сканер. Он получил сертификат `www.target.test`, выданный `Lab CA`, проверка прошла (`SSL certificate verify ok`), и пришла настоящая страница целевого сайта. Сервер REALITY в этом соединении был просто посредником: рукопожатие провёл и страницу отдал сам целевой сайт.

**Шаг 4: чужие метки и старый fingerprint.** Ни один из трёх клиентов ничего не получил. Сервер не смог прочитать или принять метку (или отверг ClientHello без постквантового ключа) и обошёлся с ними как с посторонними - переслал к целевому сайту. Клиент же ждал временного сертификата своего сервера, а получил настоящий сертификат сайта - в его журнале `received real certificate (potential MITM or redirection)`. Клиент сообщает об ошибке (с настройками по умолчанию - сразу), но соединение не закрывает: в фоне он ещё ходит по этому сайту как браузер (параметр `spiderX`, урок 94). А выход VLESS повторяет попытку - всего пять раз, отсюда 15 строк на трёх клиентов. Если бы сертификат оказался недоверенным (как было бы без `SSL_CERT_FILE`), клиент счёл бы его подделкой и оборвал рукопожатие с ошибкой проверки сертификата. В журнале сервера у таких соединений (и у постороннего curl из шага 3) одна причина: `authentication failed or validation criteria not met`. Строка появляется, когда пересылка к сайту закончилась, поэтому их число зависит от того, в какой момент заглянуть в журнал.

**Шаг 5: на линии.** У всех ClientHello одинаковый SNI - `www.target.test`, и у всех поле session_id длиной 32 байта. Кадр с ClientHello нашего клиента - около 2 КБ, как у Chrome с постквантовым ключом (fingerprint `chrome`; больше MTU он потому, что tcpdump на виртуальном интерфейсе видит его ещё не нарезанным на сегменты, урок 90), а кадр с ClientHello curl - 583 байта: это OpenSSL. Ещё 15 ClientHello - по пять попыток трёх неверных клиентов. Что внутри session_id - метка или случайные байты, - снаружи не видно.

В конце `0`: все пространства имён удалены.

## Безопасность: на чём держится REALITY

Принцип: **у REALITY три разных уровня защиты, и каждый держится на своём**:

- **шифрование и подлинность сервера** - на закрытом ключе сервера: без него нельзя ни вычислить общий секрет для временного сертификата, ни прочитать метку; ключи самой сессии к тому же выводятся из отдельного эфемерного обмена;
- **незаметность для зондов** - на том, что открытый ключ и shortId есть только у своих, а посторонним отвечает настоящий сайт;
- **доступ к прокси** - на UUID (VLESS).

Что из этого следует:

- **закрытый ключ X25519 - только на сервере**: с ним можно и читать метки, и выдавать себя за сервер; при утечке генерируют новую пару и раздают новый открытый ключ;
- **открытый ключ и shortId - тоже не для публикации**: трафик с ними не прочитать, но любой сделает правильную метку и распознает сервер REALITY; поэтому при их утечке меняют ключи и shortId;
- **UUID и shortId - разные уровни**: UUID - пропуск к прокси (VLESS), shortId - метка в рукопожатии; у каждого пользователя свои значения, чтобы отзывать по одному;
- **часы**: если задан `maxTimeDiff`, часы сервера и клиентов должны совпадать в его пределах;
- **REALITY отвечает за рукопожатие, но не за всё остальное**: трафик внутри по-прежнему VLESS, а размеры и тайминги вложенного TLS видны так же, как в уроках 88 и 90, - поэтому вместе с REALITY используют flow Vision (урок 90). Другие слабые места - в уроке 94.

## Итог

- REALITY заменяет TLS без своего сертификата: посторонних сервер прозрачно пересылает к настоящему целевому сайту, а своих узнаёт и дальше ведёт рукопожатие сам, по образцу ответа сайта.
- Свой клиент кладёт зашифрованную метку (версия, время, shortId) в поле session_id ClientHello; ключ для неё выводится из общего секрета X25519 - эфемерного ключа клиента и постоянного ключа сервера.
- Прочитать метку может только владелец закрытого ключа, а сделать - любой, у кого есть открытый ключ и shortId; закрытый ключ защищает шифрование и подлинность сервера, открытый ключ и shortId - незаметность для зондов, UUID - доступ к прокси.
- Первые проверки - TLS 1.3 и SNI из serverNames; время проверяется, только если задан maxTimeDiff.
- fingerprint (uTLS) делает ClientHello клиента похожим на браузерный; в Xray 26.11.9 годятся только варианты с ключом X25519MLKEM768 - гарантированно chrome, firefox и safari.
- Целевой сайт должен поддерживать TLS 1.3; README проекта требует ещё и HTTP/2.

## Что почитать

- README проекта REALITY (github.com/XTLS/REALITY) и документация Xray (xtls.github.io): раздел о `realitySettings` (target, serverNames, privateKey, shortIds, maxTimeDiff, fingerprint, password, spiderX).
- RFC 8446, разд. 4.1.2 (поле legacy_session_id в ClientHello TLS 1.3) и 4.2.8 (key_share); RFC 7748 (X25519).
