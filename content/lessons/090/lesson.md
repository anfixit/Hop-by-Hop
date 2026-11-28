# Урок 90. VMess, VLESS, Trojan: эволюция протоколов

Shadowsocks (урок 89) показал два пути развития шифрующих прокси: либо всё шифровать самому и выглядеть случайным потоком, либо спрятаться внутри обычного TLS. Три протокола этого урока - VMess, Trojan и VLESS - прошли этот путь за несколько лет. Все они - прокси потоков (урок 85): в начале соединения клиент передаёт серверу свои учётные данные и адрес назначения, а дальше идёт поток байтов. Различаются они тем, кто отвечает за шифрование и как сервер ведёт себя с чужими. Разберём устройство по документации проектов V2Ray и Xray и спецификации Trojan, а в опыте посмотрим на первый пакет каждого протокола.

## VMess: всё своё

**VMess** появился в проекте V2Ray (2015-2016). Пользователь опознаётся по **UUID** - 128-битному идентификатору, который знают клиент и сервер; сам UUID по сети не передаётся: из него и текущего времени вычисляется метка подлинности. В первом пакете клиент отправляет зашифрованный заголовок (версия, ключи для данных, команда, адрес назначения, случайное заполнение) и дальше - зашифрованные данные (AES-128-GCM или ChaCha20-Poly1305).

- В исходной версии проверка подлинности заголовка опиралась на UUID и **текущее время**: часы клиента и сервера должны были совпадать с точностью до пары минут. Заголовок защищался слабыми средствами (MD5, режим без проверки целостности), и в 2020 году нашли способ отличать серверы VMess активным зондированием (урок 88).
- Ответом стал заголовок **VMessAEAD** (2020): заголовок шифруется и проверяется AEAD-шифром; позже старый режим отключили, а в Xray его нет вовсе. Синхронизация часов (расхождение до 2 минут) нужна и в VMessAEAD: в заголовок встроена метка времени.
- Как и Shadowsocks, VMess - это поток, случайный с первого байта, и у него нет прямой секретности: всё держится на постоянном UUID. Поэтому в начале 2026 года разработчики Xray объявили VMess устаревшим: в журнале запуска об этом пишет предупреждение "VMess (with no Forward Secrecy, etc.)", мы увидим его в опыте.

## Trojan: спрятаться в настоящем TLS

**Trojan** (проект trojan-gfw, 2017) пошёл другим путём: вместо своего шифра - **настоящий TLS** с настоящим сертификатом на домен, обычно на порту 443. Снаружи соединение выглядит как подключение к сайту по HTTPS (урок 80). Уже внутри TLS клиент отправляет:

- 56 символов - SHA-224 от пароля в шестнадцатеричной записи, затем CRLF (байты `0D 0A`);
- команду (TCP или UDP), тип и адрес назначения, порт, снова CRLF;
- данные.

Главная находка Trojan - **запасной сайт** (fallback): если после рукопожатия TLS пришли данные без правильного пароля (например, обычный HTTP-запрос браузера или зонд), сервер не закрывает соединение, а передаёт его обычному веб-серверу. В Xray эту идею переняли и Trojan, и VLESS поверх TLS (раздел `fallbacks`), но работает она, только если запасной сайт задан в настройках. Посетитель и проверяющий видят обычный сайт - именно то поведение, о котором говорилось в уроке 88.

Слабые места Trojan: шифрование и прямая секретность держатся на TLS, но **TLS внутри TLS** узнаётся по размерам и числу обменов вложенного рукопожатия (Xue и др., USENIX Security 2024, урок 88) - этот признак есть у любого прокси, через который открывают HTTPS, включая VMess и Shadowsocks; отпечаток ClientHello клиента без подражания браузеру (например, исходного trojan-gfw на OpenSSL) не совпадает с браузерным (урок 80); нужен домен и сертификат. В Xray Trojan тоже помечен как устаревший - с формулировкой "Trojan (with no Flow, etc.)": прямую секретность он получает от TLS, но у него нет режима Flow (см. ниже).

## VLESS: протокол без шифрования

**VLESS** (2020, автор RPRX; с конца 2020 развивается в проекте Xray, ответвлении V2Ray) - намеренно минимальный протокол. Сам он **ничего не шифрует** и не зависит от времени: шифрование отдано внешнему слою - TLS (уроки 77-83) или REALITY (уроки 93-94). Заголовок запроса:

| Поле | Размер | Что это |
|---|---|---|
| версия | 1 байт | 0 |
| UUID | 16 байт | кто подключается |
| длина дополнений и дополнения | 1 + N байт | например, режим flow |
| команда | 1 байт | 1 - TCP, 2 - UDP, 3 - мультиплексирование, 4 - обратный прокси |
| порт | 2 байта | порт назначения |
| тип и адрес | 1 + N байт | IPv4, домен или IPv6 |

Без внешнего шифрования всё это, включая UUID, идёт открытым текстом, - и мы это увидим. Поэтому голый VLESS (без TLS, REALITY или VLESS Encryption) - как и Trojan без TLS - Xray отказывается запускать к публичным адресам сервера: разрешены только частные адреса, loopback и "частные" домены, иначе программа не стартует. В опыте нам пришлось использовать частные адреса. Для команд 3 и 4 порт и адрес не передаются.

Над VLESS в Xray надстроены два режима с разными задачами:

- **flow `xtls-rprx-vision`** (конец 2022) - призван ослабить признаки "TLS внутри TLS": дополняет до случайных размеров пакеты вложенного рукопожатия, а после него пересылает уже зашифрованные данные приложения без второго слоя шифрования;
- **VLESS Encryption** (Xray 25.9, сентябрь 2025) - собственное шифрование VLESS на замену VMess и Shadowsocks: гибридный обмен ключами ML-KEM-768 и X25519, устойчивый к квантовым компьютерам, прямая секретность, синхронизация часов не нужна. Это не TLS: рукопожатие своё, записи данных в основном режиме оформлены как записи TLS 1.3, а в одном из режимов весь поток выглядит случайным; с ним VLESS можно запускать и без TLS, а запасной сайт с ним не совместим.

![Эволюция: VMess, Trojan, VLESS](img/evolution.png)

## Как это увидеть в Linux

Запустим сервер Xray с тремя входами (inbound): VMess на порту 10001, VLESS без шифрования на 10002 и Trojan с TLS на 10003. У Trojan - сертификат `www.site.test` от своего центра и запасной сайт на `127.0.0.1:8080`. Клиент Xray поднимет три SOCKS-входа на `127.0.0.1:1081-1083`, каждый со своим выходом (outbound) к серверу по одному протоколу. Корень лаборатории клиенту задан в настройках TLS (`certificates` с `usage: verify`) - проверку сертификата мы не отключаем. Сайт за сервером - `198.51.100.10`. Есть две особенности новых версий Xray. Голый VLESS он запускает только к частным адресам, поэтому участок клиент-сервер здесь в сети `10.20.0.0/24`. А на частные и служебные адреса назначения его выход `freedom` по умолчанию не ходит - это защита от доступа во внутренние сети через прокси; учебную сеть сайта мы разрешаем явно в `finalRules`. Точнее, этот запрет по умолчанию действует для соединений, пришедших через входы прокси-протоколов (VLESS, VMess, Trojan и др.), и заблокированное соединение не сбрасывается, а молча задерживается на десятки секунд - на отладке это выглядит как зависание. Формат настроек Xray меняется от версии к версии: плоский формат выходов (адрес, порт и пользователь прямо в `settings`) появился в Xray 25.9-25.10 (осень 2025), в мае 2026 года `clients` у входов переименовали в `users`; в 26.11.9 старые формы (`clients`, вложенные `vnext` и `servers`) ещё принимаются; в ветке разработки после 26.11.9 вложенный формат уже удалён, а `finalRules` переименовано в `firewall` (старое имя пока принимается). Мы используем Xray 26.11.9 и уже новый формат; если что-то не запускается, сверяйся с документацией своей версии. Нужны Linux (подойдёт WSL2), права sudo, Xray (официальный релиз с github.com/XTLS/Xray-core; мы распаковали его в `/opt/hbh-xray`), curl, openssl, python3, tcpdump и tshark; всё создаётся в пространствах имён и удаляется в конце.

Создай файл `xrayprotocols.sh` и запусти `bash xrayprotocols.sh`:
```
set -u
X=$(command -v xray || ls /opt/hbh-xray/xray 2>/dev/null)
for c in curl openssl python3 tcpdump tshark; do
  command -v "$c" >/dev/null || { echo "нужны curl, openssl, python3, tcpdump и tshark: sudo apt install curl openssl python3 tcpdump tshark"; exit 1; }
done
[ -n "$X" ] || { echo "нужен xray: официальный релиз github.com/XTLS/Xray-core (файл xray в PATH)"; exit 1; }
c=hbh-xc; s=hbh-xs; w=hbh-xw
d=$(mktemp -d); chmod 755 "$d"; mkdir -m 777 "$d/rw"   # rw/ - для записей tcpdump, он сбрасывает права
cleanup() { for n in $c $s $w; do sudo ip netns pids $n 2>/dev/null | xargs -r sudo kill; done; sleep 0.5
  for n in $c $s $w; do sudo ip netns del $n 2>/dev/null; done; rm -rf "$d"; }
trap cleanup EXIT
for n in $c $s $w; do sudo ip netns del $n 2>/dev/null; sudo ip netns add $n; sudo ip -n $n link set lo up; done
# клиент 10.20.0.10 - сервер Xray 10.20.0.1 (частные адреса: голый VLESS Xray разрешает только к ним) | 198.51.100.1 - сайт 198.51.100.10
sudo ip link add a0 netns $c type veth peer name a1 netns $s
sudo ip link add b0 netns $w type veth peer name b1 netns $s
sudo ip -n $c addr add 10.20.0.10/24 dev a0;     sudo ip -n $s addr add 10.20.0.1/24 dev a1
sudo ip -n $w addr add 198.51.100.10/24 dev b0;  sudo ip -n $s addr add 198.51.100.1/24 dev b1
for x in "$c a0" "$s a1" "$w b0" "$s b1"; do set -- $x; sudo ip -n $1 link set $2 up; done
sudo ip netns exec $w python3 -c '
import http.server
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        b = b"hello from the site\n"; self.send_response(200); self.send_header("Content-Length", str(len(b))); self.end_headers(); self.wfile.write(b)
    def log_message(self, *a): pass
http.server.HTTPServer(("198.51.100.10", 80), H).serve_forever()' >/dev/null 2>&1 &
# Xray по умолчанию не ходит на частные и служебные адреса (защита от доступа во внутренние сети);
# учебную сеть сайта разрешаем явно в finalRules ниже
# запасной сайт на самом сервере: его увидит всякий, кто придёт на порт Trojan без пароля
sudo ip netns exec $s python3 -c '
import http.server
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        b = b"<h1>Just a normal website</h1>\n"; self.send_response(200); self.send_header("Content-Length", str(len(b))); self.end_headers(); self.wfile.write(b)
    def log_message(self, *a): pass
http.server.HTTPServer(("127.0.0.1", 8080), H).serve_forever()' >/dev/null 2>&1 &
# сертификат для Trojan от своего центра
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -days 1 -subj "/CN=Lab CA" \
  -addext "basicConstraints=critical,CA:TRUE" -keyout "$d/ca.key" -out "$d/ca.crt" 2>/dev/null
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -subj "/CN=www.site.test" -keyout "$d/t.key" -out "$d/t.csr" 2>/dev/null
printf 'subjectAltName=DNS:www.site.test\n' > "$d/t.cnf"
openssl x509 -req -in "$d/t.csr" -CA "$d/ca.crt" -CAkey "$d/ca.key" -CAcreateserial -days 1 -extfile "$d/t.cnf" -out "$d/t.crt" 2>/dev/null
id=$($X uuid); pw=$(openssl rand -hex 16)
cat > "$d/server.json" <<EOF
{ "log": { "loglevel": "warning" },
  "inbounds": [
    { "port": 10001, "listen": "10.20.0.1", "protocol": "vmess", "settings": { "users": [ { "id": "$id" } ] } },
    { "port": 10002, "listen": "10.20.0.1", "protocol": "vless", "settings": { "users": [ { "id": "$id" } ], "decryption": "none" } },
    { "port": 10003, "listen": "10.20.0.1", "protocol": "trojan",
      "settings": { "users": [ { "password": "$pw" } ], "fallbacks": [ { "dest": "127.0.0.1:8080" } ] },
      "streamSettings": { "security": "tls", "tlsSettings": { "alpn": [ "http/1.1" ], "certificates": [ { "certificateFile": "$d/t.crt", "keyFile": "$d/t.key" } ] } } } ],
  "outbounds": [ { "protocol": "freedom",
      "settings": { "finalRules": [ { "action": "allow", "ip": [ "198.51.100.0/24" ] } ] } } ] }
EOF
cat > "$d/client.json" <<EOF
{ "log": { "loglevel": "warning" },
  "inbounds": [
    { "tag": "in-vmess",  "port": 1081, "listen": "127.0.0.1", "protocol": "socks" },
    { "tag": "in-vless",  "port": 1082, "listen": "127.0.0.1", "protocol": "socks" },
    { "tag": "in-trojan", "port": 1083, "listen": "127.0.0.1", "protocol": "socks" } ],
  "outbounds": [
    { "tag": "vmess", "protocol": "vmess", "settings": { "address": "10.20.0.1", "port": 10001, "id": "$id", "security": "aes-128-gcm" } },
    { "tag": "vless", "protocol": "vless", "settings": { "address": "10.20.0.1", "port": 10002, "id": "$id", "encryption": "none" } },
    { "tag": "trojan", "protocol": "trojan", "settings": { "address": "10.20.0.1", "port": 10003, "password": "$pw" },
      "streamSettings": { "security": "tls", "tlsSettings": { "serverName": "www.site.test",
        "certificates": [ { "usage": "verify", "certificateFile": "$d/ca.crt" } ] } } } ],
  "routing": { "rules": [
    { "inboundTag": [ "in-vmess" ], "outboundTag": "vmess" },
    { "inboundTag": [ "in-vless" ], "outboundTag": "vless" },
    { "inboundTag": [ "in-trojan" ], "outboundTag": "trojan" } ] } }
EOF
sudo ip netns exec $s "$X" run -c "$d/server.json" > "$d/server.log" 2>&1 &
# клиенту доверенный корень задан в tlsSettings (certificates с usage "verify"); проверку сертификата не отключаем
sudo ip netns exec $c "$X" run -c "$d/client.json" > "$d/client.log" 2>&1 &
sleep 2
sudo ip netns exec $c tcpdump -i a0 -U --immediate-mode -w "$d/rw/x.pcap" tcp portrange 10001-10003 >/dev/null 2>&1 &
sleep 1
echo '--- 1. one request through each protocol'
for p in 1081:VMess 1082:VLESS 1083:Trojan; do
  r=$(sudo ip netns exec $c curl -s -m 5 --socks5-hostname 127.0.0.1:${p%%:*} http://198.51.100.10/)
  printf '  %-7s -> %s\n' "${p##*:}" "$r"
done
sleep 0.5; sudo pkill -f "tcpdump -i a0 -U --immediate-mode -w $d/rw/x.pcap"; sleep 0.5
echo '  warnings in the server log:'
grep -oE 'The feature [A-Za-z]+ \([^)]*\) is deprecated' "$d/server.log" | sort -u | sed 's/^/    /'
echo '--- 2. the first client packet on the wire'
echo "  (the UUID is $id)"
tshark -r "$d/rw/x.pcap" -Y 'tcp.len>0 and ip.src==10.20.0.10' -T fields -e tcp.dstport -e tcp.payload 2>/dev/null \
  | python3 -c '
import sys
seen = set(); uid = bytes.fromhex(sys.argv[1].replace("-", ""))
names = {"10001": "VMess", "10002": "VLESS", "10003": "Trojan"}
for line in sys.stdin:
    port, h = line.split("\t"); h = h.strip()
    if port in seen or not h: continue
    seen.add(port); b = bytes.fromhex(h)
    pr = sum(32 <= x < 127 for x in b) / len(b)
    has_uid, has_ip, has_get = uid in b, bytes([198, 51, 100, 10]) in b, bytes.fromhex("474554") in b
    print(f"  {names[port]:<7} {len(b):4} bytes, starts {b[:20].hex()}")
    print(f"          UUID in clear: {has_uid}, target IP in clear: {has_ip}, GET in clear: {has_get}, printable {pr:.0%}")
' "$id"
echo '--- 3. a visitor without the Trojan password'
sudo ip netns exec $c curl -s -m 5 --cacert "$d/ca.crt" --resolve www.site.test:10003:10.20.0.1 https://www.site.test:10003/ | sed 's/^/  browser gets: /'
echo '--- cleanup'
cleanup; trap - EXIT
ip netns list | grep -cE "^hbh-(xc|xs|xw)( |$)"
```

Вот что получилось на нашем сервере (Xray 26.11.9, tshark 4.2.2):
```
--- 1. one request through each protocol
  VMess   -> hello from the site
  VLESS   -> hello from the site
  Trojan  -> hello from the site
  warnings in the server log:
    The feature Trojan (with no Flow, etc.) is deprecated
    The feature VMess (with no Forward Secrecy, etc.) is deprecated
--- 2. the first client packet on the wire
  (the UUID is e35fcfb4-3db2-485f-b95f-875565db0e18)
  VMess    220 bytes, starts 02ee89be08d8e06407d09434da450484b6c5661a
          UUID in clear: False, target IP in clear: False, GET in clear: False, printable 35%
  VLESS    102 bytes, starts 00e35fcfb43db2485fb95f875565db0e18000100
          UUID in clear: True, target IP in clear: True, GET in clear: True, printable 75%
  Trojan  1921 bytes, starts 160301077c010007780303e581c71660fce6e4b8
          UUID in clear: False, target IP in clear: False, GET in clear: False, printable 34%
--- 3. a visitor without the Trojan password
  browser gets: <h1>Just a normal website</h1>
--- cleanup
0
```

Разберём.

**Шаг 1: все три работают.** Через каждый протокол запрос дошёл до сайта. Ниже - предупреждения из журнала сервера: VMess и Trojan устарели и не рекомендуются (VMess - без прямой секретности, Trojan - без Flow); Xray советует перейти на VLESS Encryption вместо VMess и на VLESS с Flow вместо Trojan, но удалять их в ближайшее время не планирует.

**Шаг 2: первый пакет клиента.**

- **VMess**: поток случайных байт - ни UUID, ни адреса, ни `GET`, около трети печатаемых символов, как у Shadowsocks. Длина первого пакета от прогона к прогону разная: в заголовке VMess есть случайное заполнение.
- **VLESS**: 102 байта, и всё видно. Пакет начинается с `00` (версия), затем 16 байт - тот самый UUID из строки выше, затем `00` (дополнений нет), `01` (команда TCP), порт `0050` (80), тип адреса и `198.51.100.10`, а за ними - HTTP-запрос открытым текстом: 26 байт заголовка VLESS и 76 байт запроса. Любой на пути узнал бы и UUID (то есть пароль), и сайт. Вот почему VLESS используют только внутри TLS или REALITY (или с VLESS Encryption).
- **Trojan**: начинается с `1603 01` - это запись TLS с ClientHello, как у обычного HTTPS. Пароль, адрес и запрос спрятаны внутри TLS. ClientHello здесь почти 2 КБ: клиент Xray по умолчанию воспроизводит ClientHello Chrome (библиотека uTLS), а Chrome предлагает гибридный постквантовый обмен X25519MLKEM768 (урок 79) с ключом около 1,2 КБ. В реальной сети такой пакет ушёл бы двумя сегментами TCP; tcpdump на виртуальном интерфейсе видит его ещё не нарезанным.

**Шаг 3: посетитель без пароля.** curl открыл `https://www.site.test:10003/` как обычный сайт и получил страницу `Just a normal website`: сервер Trojan понял, что это не его клиент, и передал соединение запасному сайту. Серверу задан ALPN `http/1.1`: без этого curl договорился бы о h2, а запасной сайт на Python HTTP/2 не понимает.

В конце `0`: все пространства имён удалены.

## Безопасность: по каким свойствам сравнивать протоколы

Принцип: **у прокси-протокола три задачи - не дать прочитать трафик, не дать выдать себя за клиента и не выдать сервер чужим**. Сравнивать протоколы удобно по этим задачам, а не по названию.

- **Шифрование и прямая секретность**: VMess и Shadowsocks шифруют сами, но без прямой секретности - утечка UUID или ключа раскрывает записанный трафик. Trojan и VLESS опираются на TLS (или REALITY) и получают от него прямую секретность; VLESS без внешнего слоя не шифрует ничего.
- **Учётные данные**: UUID и пароль - это секреты; у каждого пользователя свой, их меняют при утечке. В голом VLESS UUID виден любому на пути.
- **Поведение с чужими**: сервер, который на чужие данные отвечает как обычный сайт (fallback), труднее выявить зондированием, чем сервер, который молчит или закрывает соединение.
- **Форма трафика**: случайный поток (VMess, Shadowsocks) выделяется статистикой, а вложенное рукопожатие TLS - размерами и числом обменов у любого прокси, через который идёт HTTPS (урок 88).
- **Актуальность**: использовать то, что поддерживают и обновляют разработчики; предупреждения Xray говорят, что VMess и Trojan устарели и не рекомендуются.

## Итог

- VMess: свой шифр, опознание по UUID и метке времени; старый заголовок был слабым, VMessAEAD его исправил, но прямой секретности нет; в Xray помечен устаревшим.
- Trojan: настоящий TLS снаружи, внутри SHA-224 от пароля и адрес; на чужие данные отвечает запасным сайтом; слабое место - TLS внутри TLS и отпечаток клиента.
- VLESS: минимальный заголовок (версия, UUID, дополнения, команда, порт, адрес) без шифрования; голый VLESS используют только внутри TLS или REALITY; flow Vision ослабляет признаки TLS внутри TLS, а VLESS Encryption - отдельное шифрование с постквантовым обменом ключами на замену VMess.
- В опыте VMess выглядел случайным, голый VLESS выдал UUID и адрес открытым текстом, Trojan выглядел как HTTPS, а посетителю без пароля показал обычный сайт.

## Что почитать

- Документация Xray (xtls.github.io): разделы о протоколах VMess, VLESS и Trojan, о fallbacks, flow Vision и VLESS Encryption, о `finalRules` выхода freedom.
- Документация V2Ray (v2fly.org): описание протокола VMess и заголовка VMessAEAD.
- Спецификация Trojan (trojan-gfw.github.io/trojan/protocol).
- D. Xue и др., "Fingerprinting Obfuscated Proxy Traffic with Encapsulated TLS Handshakes", USENIX Security 2024.
