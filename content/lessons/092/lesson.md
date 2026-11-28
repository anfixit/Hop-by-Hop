# Урок 92. Xray на практике: конфиг, sniffing, логи, отладка

В уроке 91 мы разобрали устройство Xray: входы, правила, выходы. Теперь - практические вещи, без которых настройка не работает или работает не так, как задумано: как Xray узнаёт имя сайта, если программа дала ему только IP (**sniffing**), где смотреть, что пошло не так (**журналы**), как проверять настройку (**отладка**) и какие ошибки настройки открывают сервер постороннему. Всё по документации Xray и опыту.

## Sniffing: имя сайта из самого трафика

Многие программы сами разрешают имя сайта в IP и просят прокси подключиться к адресу (SOCKS5 без `h`, прозрачное перенаправление, режим tun). Тогда правила по домену (урок 91) не срабатывают: домена Xray не видит. **Sniffing** решает это: вход узнаёт имя по самому соединению:

- в HTTP - заголовок `Host`;
- в TLS - SNI из ClientHello (урок 80);
- в QUIC - SNI из первых пакетов Initial (урок 43);
- `fakedns` - не чтение потока, а имя по подменному адресу из пула встроенного DNS Xray (та же идея, что FakeIP в sing-box, урок 97); для него подменный адрес всегда заменяется именем.

Чтобы прочитать начало потока, Xray недолго ждёт первых данных клиента. Если первым говорит сервер (например, SMTP), имя не найдётся, и соединение пойдёт по исходному адресу с небольшой задержкой (документация называет такие протоколы несовместимыми со sniffing). Флаг `metadataOnly: true` отключает чтение потока совсем: остаётся только fakedns.

Настройка - в разделе `sniffing` входа: `enabled`, список `destOverride` (что распознавать) и два важных флага:

- `routeOnly: true` - найденное имя используется **только для правил**, а подключаться выход будет к тому IP, который дала программа;
- `routeOnly: false` (по умолчанию) - найденное имя **заменяет адрес назначения**: дальше идёт имя, `freedom` разрешит его сам, а выход-прокси передаст его серверу (и тот разрешит его через свой DNS).

Первое надёжнее: соединение идёт туда же, куда собиралась программа, а подмена адреса ломает часть программ. Второе полезно, когда IP от локального DNS неверный или неудачный: имя заново разрешит сервер. От утечки DNS второе не спасает: к моменту sniffing запрос DNS программы уже ушёл (урок 97). Sniffing видит только то, что открыто: при ECH (урок 82) он найдёт внешнее, публичное имя, а не настоящее.

## Журналы

Раздел `log`:

- `logLevel` - подробность журнала ошибок: `debug`, `info`, `warning` (по умолчанию), `error`, `none` (выключает оба журнала);
- `error` и `access` - файлы журнала ошибок и журнала доступа; `none` вместо пути выключает журнал; без них журналы идут в стандартный вывод, а под systemd он попадает в journald и хранится;
- журнал доступа уровней не имеет. Он ведётся, если в настройках есть раздел `log` (без `access` - в стандартный вывод); если раздела `log` нет совсем, журнала доступа нет; `"access": "none"` или `logLevel: none` выключают его. Ловушка: добавив `log` только ради уровня, ты заодно включаешь журнал доступа;
- `maskAddress` прячет в журналах только IP-адреса (полностью или частично); имена сайтов и UUID остаются;
- в журнале доступа - каждое соединение: откуда, куда, через какой вход и выход (`->` - правило, `>>` - выход по умолчанию, урок 91). Строку `accepted` пишет диспетчер после выбора маршрута (а строку `rejected` - сам вход); соединение, оборванное раньше (например, из-за несуществующего тега), в этот журнал не попадает. `dnsLog` добавляет запросы DNS.

Типичные строки, которые стоит узнавать (первые две видны в журнале ошибок только начиная с уровня `info`):

- `invalid request user id: <UUID>` - клиент пришёл с неизвестным UUID (опечатка, старый ключ или просто посторонний); отказ виден и в журнале доступа строкой `rejected`, причём вместе с предъявленным UUID;
- `certificate signed by unknown authority` - клиент не доверяет сертификату сервера (урок 82);
- `target blocked by a finalrule` - выход `freedom` не пустил по `finalRules` (по умолчанию - на частные и служебные адреса, урок 91);
- `non existing outTag: ...` - правило отправляет соединение на выход, которого нет (опечатка в теге);
- предупреждения об устаревших протоколах (урок 90).

## Порядок отладки

1. **Проверить файл**: `xray run -test -c файл`. Он ловит сломанный JSON (с номером строки), неверные типы и многие неизвестные значения (протокол, пункт `destOverride`), но не все: опечатка в значении `logLevel` молча даст `warning`. Поле с опечаткой в имени он пропустит (неизвестные поля просто игнорируются), не сверит теги выходов (выход может появиться позже, например через API) и не заметит занятый порт - сервер при проверке не запускается.
2. **Посмотреть журнал доступа** обеих сторон: дошло ли соединение, какое правило сработало, куда ушло. Если строки нет, это ещё не значит, что соединение не дошло: загляни и в журнал ошибок.
3. **Временно поднять `logLevel` до `info`** (а если мало - до `debug`) и прочитать журнал ошибок; потом вернуть: на сервере подробный журнал - это личные данные пользователей.
4. **Проверять по частям**: сначала в лаборатории или локальной сети без шифрования и без маршрутизации, потом добавлять слои (TLS, REALITY, транспорт). Голый протокол на настоящем сервере в интернете не запускают: UUID и адреса пойдут открытым текстом (урок 90).
5. **Сверять часы**, если используется VMess (урок 90) или REALITY с заданным `maxTimeDiff` (урок 93), а сертификаты и их сроки - если TLS.

![Sniffing и отладка](img/debug.png)

## Как это увидеть в Linux

Клиент `hbh-pc` (`10.20.0.10`), сервер Xray `hbh-ps` (`10.20.0.1`) и сайт `site.test` (`198.51.100.10`). На сервере два входа VLESS: на порту 443 - без запасного сайта, на 8443 - с запасным сайтом (fallback) на `127.0.0.1:8080`. На клиенте три SOCKS-входа: 1080 без sniffing, 1081 со sniffing и `routeOnly: true`, 1082 со sniffing и `routeOnly: false`; правило "`site.test` - в выход `named`" и отдельный выход с намеренно неверным UUID. Сервер знает имя `site.test` из своего `dns.hosts`. У сервера уровень журнала `info`, чтобы отказ попал и в журнал ошибок (в журнале доступа он виден при любом уровне). Файлы журналов скрипт создаёт заранее от твоего имени: Xray, запущенный через sudo, создал бы их с правами только для root. Нужны Linux (подойдёт WSL2), права sudo, Xray (официальный релиз; у нас в `/opt/hbh-xray`), curl и python3; всё создаётся в пространствах имён и удаляется в конце.

Создай файл `xraydebug.sh` и запусти `bash xraydebug.sh`:
```
set -u
X=$(command -v xray || ls /opt/hbh-xray/xray 2>/dev/null)
for c in curl python3; do command -v "$c" >/dev/null || { echo "нужны curl и python3: sudo apt install curl python3"; exit 1; }; done
[ -n "$X" ] || { echo "нужен xray: официальный релиз github.com/XTLS/Xray-core (файл xray в PATH)"; exit 1; }
c=hbh-pc; s=hbh-ps; w=hbh-pw
all="$c $s $w"
d=$(mktemp -d); chmod 755 "$d"
cleanup() { for n in $all; do sudo ip netns pids $n 2>/dev/null | xargs -r sudo kill; done; sleep 0.5
  for n in $all; do sudo ip netns del $n 2>/dev/null; done; rm -rf "$d"; }
trap cleanup EXIT
for n in $all; do sudo ip netns del $n 2>/dev/null; sudo ip netns add $n; sudo ip -n $n link set lo up; done
# клиент 10.20.0.10 - сервер Xray 10.20.0.1 | 198.51.100.1 - сайт 198.51.100.10 (имя site.test)
sudo ip link add a0 netns $c type veth peer name a1 netns $s
sudo ip link add b0 netns $w type veth peer name b1 netns $s
sudo ip -n $c addr add 10.20.0.10/24 dev a0;     sudo ip -n $s addr add 10.20.0.1/24 dev a1
sudo ip -n $w addr add 198.51.100.10/24 dev b0;  sudo ip -n $s addr add 198.51.100.1/24 dev b1
for x in "$c a0" "$s a1" "$w b0" "$s b1"; do set -- $x; sudo ip -n $1 link set $2 up; done
page() { # page пространство адрес порт текст
  sudo ip netns exec $1 python3 -c '
import http.server, sys
t = sys.argv[3].encode() + b"\n"
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200); self.send_header("Content-Length", str(len(t))); self.end_headers(); self.wfile.write(t)
    def log_message(self, *a): pass
http.server.HTTPServer((sys.argv[1], int(sys.argv[2])), H).serve_forever()' "$2" "$3" "$4" >/dev/null 2>&1 &
}
page $w 198.51.100.10 80 "hello from site.test"
page $s 127.0.0.1 8080 "an ordinary web page"
id=$($X uuid)
# сервер: 443 - VLESS без запасного сайта, 8443 - VLESS с запасным сайтом
cat > "$d/server.json" <<EOF
{ "log": { "logLevel": "info", "access": "$d/server-access.log", "error": "$d/server-error.log" },
  "inbounds": [
    { "tag": "plain", "listen": "10.20.0.1", "port": 443, "protocol": "vless",
      "settings": { "users": [ { "id": "$id" } ], "decryption": "none" } },
    { "tag": "with-fallback", "listen": "10.20.0.1", "port": 8443, "protocol": "vless",
      "settings": { "users": [ { "id": "$id" } ], "decryption": "none", "fallbacks": [ { "dest": "127.0.0.1:8080" } ] } } ],
  "dns": { "hosts": { "site.test": "198.51.100.10" } },
  "outbounds": [ { "protocol": "freedom", "settings": { "finalRules": [ { "action": "allow", "ip": [ "198.51.100.0/24" ] } ] },
                   "streamSettings": { "sockopt": { "domainStrategy": "UseIP" } } } ] }
EOF
# клиент: три SOCKS-входа - без sniffing, со sniffing и routeOnly true, со sniffing и routeOnly false; правило site.test -> "named"
cat > "$d/client.json" <<EOF
{ "log": { "logLevel": "warning", "access": "$d/client-access.log", "error": "$d/client-error.log" },
  "inbounds": [
    { "tag": "no-sniff", "listen": "127.0.0.1", "port": 1080, "protocol": "socks" },
    { "tag": "sniff", "listen": "127.0.0.1", "port": 1081, "protocol": "socks",
      "sniffing": { "enabled": true, "destOverride": [ "http", "tls" ], "routeOnly": true } },
    { "tag": "sniff-override", "listen": "127.0.0.1", "port": 1082, "protocol": "socks",
      "sniffing": { "enabled": true, "destOverride": [ "http", "tls" ], "routeOnly": false } } ],
  "outbounds": [
    { "tag": "proxy", "protocol": "vless",
      "settings": { "address": "10.20.0.1", "port": 443, "id": "$id", "encryption": "none" } },
    { "tag": "named", "protocol": "vless",
      "settings": { "address": "10.20.0.1", "port": 8443, "id": "$id", "encryption": "none" } },
    { "tag": "wrong-id", "protocol": "vless",
      "settings": { "address": "10.20.0.1", "port": 443, "id": "$($X uuid)", "encryption": "none" } } ],
  "routing": { "rules": [
    { "domain": [ "full:site.test" ], "outboundTag": "named" },
    { "domain": [ "full:wrong.test" ], "outboundTag": "wrong-id" } ] } }
EOF
echo '--- 1. what xray run -test catches'
t() { $X run -test -c "$1" 2>&1 | grep -oE 'Configuration OK|failed to read config file at line [0-9]+ char [0-9]+' | head -1; }
echo "  client.json as is:              $(t "$d/client.json")"
sed '0,/"outboundTag": "named"/s//"outboundTag": "namd"/' "$d/client.json" > "$d/typo-tag.json"
echo "  typo in an outboundTag:         $(t "$d/typo-tag.json")"
sed '0,/"protocol": "socks" },/s//"protocol": "socks" }/' "$d/client.json" > "$d/typo-json.json"
echo "  missing comma (broken JSON):    $(t "$d/typo-json.json")"
# файлы журналов создаём заранее от своего имени: Xray, запущенный через sudo, создал бы их с правами 0600 для root
touch "$d"/server-access.log "$d"/server-error.log "$d"/client-access.log "$d"/client-error.log
(sudo ip netns exec $s "$X" run -c "$d/server.json" >/dev/null 2>&1 &)
echo '  running typo-tag.json and asking for site.test through the sniffing input:'
(sudo ip netns exec $c "$X" run -c "$d/typo-tag.json" >/dev/null 2>&1 &)
sleep 2
sudo ip netns exec $c curl -s -m 4 -o /dev/null -w '    curl -> exit %{exitcode}\n' --socks5 127.0.0.1:1081 --resolve site.test:80:198.51.100.10 http://site.test/
grep -oE 'non existing outTag: [a-z]+' "$d/client-error.log" | head -1 | sed 's/^/    client error log: /'
sudo pkill -f "run -c $d/typo-tag.json"; sleep 1; : > "$d/client-access.log"; : > "$d/client-error.log"
(sudo ip netns exec $c "$X" run -c "$d/client.json" >/dev/null 2>&1 &)
sleep 2
C="sudo ip netns exec $c"
echo '--- 2. sniffing: the program gives the proxy only an IP'
for p in 1080 1081 1082; do
  $C curl -s -m 4 -o /dev/null --socks5 127.0.0.1:$p --resolve site.test:80:198.51.100.10 http://site.test/
done
sleep 0.5
sed -E 's/^[0-9/]+ [0-9:.]+ //; s/^from (tcp:)?127\.0\.0\.1:[0-9]+ /from local /' "$d/client-access.log" | sed 's/^/  client: /'
grep -E 'accepted' "$d/server-access.log" | sed -E 's/^[0-9/]+ [0-9:.]+ //; s/:[0-9]{4,5} accepted/ accepted/' | sed 's/^/  server: /'
echo '--- 3. a wrong UUID'
$C curl -s -m 4 -o /dev/null -w '  curl through the wrong id -> exit %{exitcode}\n' --socks5-hostname 127.0.0.1:1080 http://wrong.test/
sleep 0.5
grep -oE 'invalid request user id' "$d/server-error.log" | head -1 | sed 's/^/  server error log (level info): /'
grep -oE 'rejected .*' "$d/server-access.log" | head -1 | sed -E 's/[0-9a-f]{8}-[0-9a-f-]{27}/<uuid>/' | cut -c1-110 | sed 's/^/  server access log: /'
echo '--- 4. a stranger sends an ordinary HTTP request to the server ports'
for p in 443 8443; do
  $C python3 - $p <<'EOF'
import socket, sys, time
p = int(sys.argv[1]); s = socket.create_connection(("10.20.0.1", p)); s.settimeout(5)
s.send(b"GET / HTTP/1.1\r\nHost: 10.20.0.1\r\n\r\n")
try:
    r = b""
    while True:
        chunk = s.recv(500)
        if not chunk: break
        r += chunk
    how = "closed with no answer" if r == b"" else "answered: " + r.split(b"\r\n")[0].decode() + " ... " + r.split(b"\r\n\r\n", 1)[-1].decode().strip()
except ConnectionResetError: how = "reset (RST)"
except socket.timeout: how = "no answer for 5 s"
print(f"  port {p}: {how}")
EOF
done
echo '--- cleanup'
cleanup; trap - EXIT
ip netns list | grep -cE "^hbh-(pc|ps|pw)( |$)"
```

Вот что получилось на нашем сервере (Xray 26.11.9):
```
--- 1. what xray run -test catches
  client.json as is:              Configuration OK
  typo in an outboundTag:         Configuration OK
  missing comma (broken JSON):    failed to read config file at line 4 char 5
  running typo-tag.json and asking for site.test through the sniffing input:
    curl -> exit 52
    client error log: non existing outTag: namd
--- 2. sniffing: the program gives the proxy only an IP
  client: from local accepted tcp:198.51.100.10:80 [no-sniff >> proxy]
  client: from local accepted tcp:198.51.100.10:80 [sniff -> named]
  client: from local accepted tcp:198.51.100.10:80 [sniff-override -> named]
  server: from 10.20.0.10 accepted tcp:198.51.100.10:80
  server: from 10.20.0.10 accepted tcp:198.51.100.10:80
  server: from 10.20.0.10 accepted tcp:site.test:80
--- 3. a wrong UUID
  curl through the wrong id -> exit 52
  server error log (level info): invalid request user id
  server access log: rejected  proxy/vless/encoding: invalid request user id: <uuid>
--- 4. a stranger sends an ordinary HTTP request to the server ports
  port 443: closed with no answer
  port 8443: answered: HTTP/1.0 200 OK ... an ordinary web page
--- cleanup
0
```

Разберём.

**Шаг 1: что ловит проверка.** Исходный файл - `Configuration OK`. Файл с опечаткой в теге выхода (`namd` вместо `named`) - **тоже** `Configuration OK`: проверка не сверяет, что упомянутый выход существует. А сломанный JSON (пропущена запятая) проверка поймала сразу и назвала место, где заметила ошибку, - строку 4, начало следующего входа; сама запятая пропущена в конце строки 3. Ищи ошибку в названной строке или чуть выше. Затем мы ненадолго запустили клиент с опечаткой: правило сработало, но выхода `namd` нет, и Xray закрыл соединение (curl - код 52) и записал в журнал ошибок `non existing outTag: namd`. Трафик не ушёл по умолчанию - он просто оборвался, и в журнал доступа такое соединение не попало. Вывод: `-test` - необходимая, но не достаточная проверка; журналы всё равно нужны.

**Шаг 2: sniffing.** Все три раза curl подключался через SOCKS5 **без `h`**: сам "разрешил" `site.test` в `198.51.100.10` (опцией `--resolve`) и передал прокси только IP, а имя осталось лишь в заголовке `Host` запроса. Через вход без sniffing Xray увидел только адрес: правило по домену не сработало, `>> proxy`. Через оба входа со sniffing он прочитал `Host: site.test`, правило сработало, `-> named`. В журнале клиента везде IP: адрес назначения вход заполняет ещё до sniffing, а маршрут (`-> named`) дописывается после. Разницу между `routeOnly` видно на сервере: при `true` к нему пришёл IP `198.51.100.10` (подключение туда же, куда собиралась программа), а при `false` - имя `site.test`, которое сервер разрешил сам.

**Шаг 3: неверный UUID.** Запрос к `wrong.test` ушёл в выход с чужим UUID. Сервер не нашёл такого пользователя, закрыл соединение (curl получил пустой ответ, код 52) и записал отказ в журнал ошибок (на уровне `info`) и в журнал доступа - строкой `rejected` вместе с предъявленным UUID (в выводе мы его заменили на `<uuid>`). Именно эту строку ищут первой, когда "клиент подключается, но ничего не работает".

**Шаг 4: посторонний на портах сервера.** Мы отправили на оба порта обычный HTTP-запрос, как это сделал бы браузер или сканер. Порт 443 без запасного сайта сразу закрыл соединение без единого байта ответа (первый байт `G` - не версия VLESS). Порт 8443 передал запрос запасному сайту и ответил `HTTP/1.0 200 OK ... an ordinary web page`. Так работает fallback, разобранный в уроке 90.

В конце `0`: все пространства имён удалены.

## Безопасность: ошибки настройки сервера

Принцип: **ошибки настройки открывают сервер постороннему**. Лишний открытый порт, журнал с личными данными, ключ в открытом виде или неверный сертификат видит или использует любой, кто до них доберётся.

Типичные ошибки и что с ними делать:

- **лишние открытые порты**: SOCKS и HTTP-входы на `0.0.0.0` - открытый прокси для любого (урок 84), а открытый вход API - управление сервером для любого: через него добавляют пользователей, входы и выходы; всё служебное - только на `127.0.0.1`, а наружу - только нужный порт, закрытый файерволом от остального;
- **сертификат не на то имя или самоподписанный** на входе с TLS: проверка браузером сразу покажет несоответствие (урок 82);
- **журналы на сервере**: журнал доступа ведётся при любом разделе `log` и хранит адреса пользователей, посещённые сайты и даже предъявленные UUID; на сервере его выключают (`"access": "none"`); `maskAddress` прячет только IP, имена сайтов и UUID остаются; `debug` включают только для отладки;
- **секреты в открытом виде**: UUID и ключи в файлах с широкими правами, в репозиториях и скриншотах; у каждого пользователя свой UUID, при утечке его меняют;
- **непроверенные изменения**: правка без `xray run -test` и без взгляда в журналы - правило с опечаткой в теге проходит проверку и обрывает соединения (шаг 1).

## Итог

- Sniffing находит имя сайта в `Host` или SNI из TLS и QUIC (а fakedns - по подменному адресу), когда программа дала прокси только IP; `routeOnly: true` использует имя только для правил, `false` заменяет им адрес назначения; от утечки DNS это не спасает.
- Журналы: `logLevel` для ошибок, `access` для соединений (ведётся, если есть раздел `log`); строки `invalid request user id`, `certificate signed by unknown authority` (видны с уровня `info`), `target blocked by a finalrule`, `non existing outTag` указывают на типичные проблемы.
- `xray run -test` ловит сломанный JSON, неверные типы и многие неверные значения, но не опечатки в именах полей, не ссылки на несуществующие теги и не занятые порты; поэтому смотрят ещё и журналы.
- Отлаживают по шагам: проверка файла, журналы обеих сторон, временно `info` или `debug`, слои по одному в лаборатории.
- Ошибки настройки: лишние открытые порты (открытый прокси, а открытый API - управление сервером), неверный сертификат, журналы с личными данными, секреты в открытом виде; служебное держат на `127.0.0.1`, журнал доступа на сервере выключают, секреты берегут.

## Что почитать

- Документация Xray (xtls.github.io): разделы о входах (sniffing, destOverride, routeOnly), о журнале (log), о fallbacks, "Краткий обзор функции маршрутизации" (часть 2).
- `xray help run`.
