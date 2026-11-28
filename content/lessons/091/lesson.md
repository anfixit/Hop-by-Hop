# Урок 91. Xray-core: inbound, outbound, routing

В уроке 90 мы уже запускали Xray, но смотрели на протоколы. Теперь разберём саму программу. **Xray-core** - это не "клиент VLESS" и не "сервер Trojan", а конструктор прокси: он принимает соединения через **входы** (inbounds), решает по **правилам маршрутизации** (routing), куда их отправить, и отправляет через **выходы** (outbounds). Одна и та же программа с разными настройками работает и как клиент на компьютере, и как сервер, и как промежуточный узел. Похожая схема у sing-box (уроки 96-97), поэтому, поняв её один раз, легче понять и его. Разбираем по документации Xray (xtls.github.io).

## Устройство настройки

Настройка Xray - один файл JSON с разделами верхнего уровня. Главные из них:

- `log` - журналы: журнал ошибок (файл `error`, подробность `logLevel`) и журнал доступа (`access`), куда пишется каждое принятое соединение;
- `dns` - встроенный DNS Xray: свои серверы, статические записи (`hosts`), правила;
- `inbounds` - список входов;
- `outbounds` - список выходов;
- `routing` - правила, связывающие входы с выходами;
- ещё есть `policy` (тайм-ауты и лимиты), `api` и `stats` (управление и счётчики), `observatory` (проверка доступности выходов) - их мы пока не трогаем.

Проверить файл без запуска можно командой `xray run -test -c файл`. Формат настроек меняется от версии к версии (урок 90); мы используем Xray 26.11.9.

## Входы (inbounds)

Вход принимает соединения. Важные поля:

- `listen` и `port` - где слушать. Для локального клиента почти всегда `127.0.0.1`: вход, открытый всем, превращается в открытый прокси (урок 84);
- `protocol` - на каком языке говорить с теми, кто подключается: `socks` (понимает и HTTP-прокси) и `http` для программ на этом же компьютере, `vless`, `vmess`, `trojan`, `shadowsocks` для удалённых клиентов, `tunnel` (бывший `dokodemo-door`) для проброса порта и прозрачного перенаправления (урок 59);
- `settings` - параметры протокола (пользователи, UUID, пароли);
- `streamSettings` - как передавать байты: транспорт (RAW - бывший TCP, WebSocket, gRPC, XHTTP - урок 95) и слой безопасности (`tls` - уроки 77-83, или `reality` - уроки 93-94);
- `sniffing` - подсматривать в начало потока, чтобы узнать имя сайта (урок 92);
- `tag` - имя входа, на которое ссылаются правила.

## Выходы (outbounds)

Выход отправляет соединение дальше:

- `freedom` - напрямую в сеть с адреса самой машины ("direct"); как разрешать домены, задаёт `streamSettings.sockopt.domainStrategy` (`UseIP` - через встроенный DNS Xray, `AsIs` - системным способом; старое поле `settings.domainStrategy` пока принимается с предупреждением). В новых версиях у него есть `finalRules` - последние проверки адреса назначения в самом freedom (до соединения и после него; в ветке разработки после 26.11.9 поле переименовано в `firewall`). По умолчанию для соединений, пришедших через входы прокси-протоколов (VLESS, VMess, Trojan, Shadowsocks и др.), они не пускают на частные и служебные адреса, чтобы прокси не стал проходом во внутреннюю сеть сервера. Для входов `socks`, `http` и `tunnel` такого запрета нет, где бы они ни слушали: правило выбирается по протоколу входа, а не по адресу;
- `blackhole` - "чёрная дыра": соединение никуда не идёт (так блокируют рекламу или запрещённые направления);
- выходы протоколов `vless`, `vmess`, `trojan`, `shadowsocks`, `socks`, `http` - отправить через другой прокси-сервер;
- `dns`, `loopback` и другие служебные.

**Первый выход в списке - выход по умолчанию**: туда идёт всё, что не совпало ни с одним правилом.

## Маршрутизация (routing)

Правила проверяются **по порядку, срабатывает первое подходящее**. Условия в одном правиле объединяются через "и", а значения в одном списке - через "или". Основные условия, например:

- `domain` - по имени: `full:` (точное совпадение), `domain:` (домен и все поддомены), подстрока (`keyword:` или без префикса), `regexp:`, наборы `geosite:`;
- `ip` - по адресу назначения: CIDR или наборы `geoip:` (например, `geoip:private`);
- `port`, `network` (tcp или udp), `sourceIP` (адрес клиента, старое имя `source`), `inboundTag` (через какой вход пришло), `protocol` (что распознал sniffing), `user` (какой пользователь) и другие.

А `outboundTag` - не условие, а действие: куда отправить совпавшее (или `balancerTag` - на группу выходов).

Важная тонкость - **по чему вообще можно сопоставить домен**. Если программа передала прокси имя (SOCKS5 с `socks5h`, HTTP-прокси), Xray видит домен. Если программа сама разрешила имя и передала только IP, правила по домену не сработают, пока не включён sniffing (урок 92). Параметр `routing.domainStrategy` решает, что делать с доменами и правилами по IP:

- `AsIs` - правила по IP проверяются только для соединений, пришедших с IP;
- `IPIfNonMatch` - если не подошло ни одно правило, а цель - домен, Xray разрешает его в IP и проходит все правила ещё раз;
- `IPOnDemand` - разрешает домен сразу, как только встречает правило по IP.

![Вход, правила, выходы](img/routing.png)

## Как это увидеть в Linux

Соберём четыре пространства имён. У клиента `hbh-rc` есть локальная сеть `198.51.100.0/24` с сайтом `intranet` (`198.51.100.10`) и канал к серверу Xray `hbh-rs` (`10.20.0.1`); у сервера - выход к сайту `remote` (`203.0.113.10`), до которого клиент напрямую не достаёт. На сервере - вход VLESS и выход `freedom`. На клиенте - два входа (SOCKS на 1080 и HTTP на 8080) и три выхода: `proxy` (VLESS к серверу, первый - значит, по умолчанию), `direct` и `block`. Правила клиента:

1. `ads.test` - в `block`;
2. `intranet.test` - в `direct`;
3. адреса `198.51.100.0/24` - в `direct`;
4. всё, что пришло через HTTP-вход на порты 8000-8999, - в `block`.

Имена сайтов знает встроенный DNS Xray (`dns.hosts`), а `freedom` использует его (`sockopt.domainStrategy: UseIP`). На сервере в `finalRules` явно разрешена сеть сайта `remote`: соединения туда приходят через вход VLESS, и без этого freedom не пустил бы их на служебный адрес; у клиента это не нужно - его входы `socks` и `http`, для них запрета нет. Журналы доступа клиента и сервера покажут, какое правило сработало. VLESS идёт здесь без TLS только потому, что это учебный стенд на частных адресах; о защите канала - уроки 93-95. Нужны Linux (подойдёт WSL2), права sudo, Xray (официальный релиз; у нас в `/opt/hbh-xray`), curl и python3; всё создаётся в пространствах имён и удаляется в конце.

Создай файл `xrayrouting.sh` и запусти `bash xrayrouting.sh`:
```
set -u
X=$(command -v xray || ls /opt/hbh-xray/xray 2>/dev/null)
for c in curl python3; do command -v "$c" >/dev/null || { echo "нужны curl и python3: sudo apt install curl python3"; exit 1; }; done
[ -n "$X" ] || { echo "нужен xray: официальный релиз github.com/XTLS/Xray-core (файл xray в PATH)"; exit 1; }
c=hbh-rc; s=hbh-rs; w1=hbh-w1; w2=hbh-w2
all="$c $s $w1 $w2"
d=$(mktemp -d); chmod 755 "$d"
cleanup() { for n in $all; do sudo ip netns pids $n 2>/dev/null | xargs -r sudo kill; done; sleep 0.5
  for n in $all; do sudo ip netns del $n 2>/dev/null; done; rm -rf "$d"; }
trap cleanup EXIT
for n in $all; do sudo ip netns del $n 2>/dev/null; sudo ip netns add $n; sudo ip -n $n link set lo up; done
# клиент: локальная сеть 198.51.100.0/24 с сайтом intranet (w1) и канал 10.20.0.0/24 к серверу Xray;
# сервер: выход в "интернет" 203.0.113.0/24 с сайтом remote (w2). Сайт remote клиенту напрямую недоступен.
sudo ip link add l0 netns $c type veth peer name l1 netns $w1
sudo ip link add t0 netns $c type veth peer name t1 netns $s
sudo ip link add i0 netns $s type veth peer name i1 netns $w2
sudo ip -n $c addr add 198.51.100.1/24 dev l0;  sudo ip -n $w1 addr add 198.51.100.10/24 dev l1
sudo ip -n $c addr add 10.20.0.10/24 dev t0;    sudo ip -n $s addr add 10.20.0.1/24 dev t1
sudo ip -n $s addr add 203.0.113.1/24 dev i0;   sudo ip -n $w2 addr add 203.0.113.10/24 dev i1
for x in "$c l0" "$w1 l1" "$c t0" "$s t1" "$s i0" "$w2 i1"; do set -- $x; sudo ip -n $1 link set $2 up; done
web() { # web пространство адрес имя
  sudo ip netns exec $1 python3 -c '
import http.server, sys
name = sys.argv[2].encode()
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        b = b"this is " + name + b"\n"; self.send_response(200); self.send_header("Content-Length", str(len(b))); self.end_headers(); self.wfile.write(b)
    def log_message(self, *a): pass
http.server.HTTPServer((sys.argv[1], 80), H).serve_forever()' "$2" "$3" >/dev/null 2>&1 &
}
web $w1 198.51.100.10 intranet; web $w2 203.0.113.10 remote
id=$($X uuid)
cat > "$d/server.json" <<EOF
{ "log": { "logLevel": "warning", "access": "$d/server-access.log" },
  "dns": { "hosts": { "remote.test": "203.0.113.10" } },
  "inbounds": [ { "tag": "vless-in", "listen": "10.20.0.1", "port": 443, "protocol": "vless",
                  "settings": { "users": [ { "id": "$id" } ], "decryption": "none" } } ],
  "outbounds": [ { "tag": "direct", "protocol": "freedom",
                   "settings": { "finalRules": [ { "action": "allow", "ip": [ "203.0.113.0/24" ] } ] },
                   "streamSettings": { "sockopt": { "domainStrategy": "UseIP" } } } ] }
EOF
cat > "$d/client.json" <<EOF
{ "log": { "logLevel": "warning", "access": "$d/client-access.log" },
  "dns": { "hosts": { "intranet.test": "198.51.100.10", "remote.test": "203.0.113.10", "ads.test": "198.51.100.66" } },
  "inbounds": [
    { "tag": "socks-in", "listen": "127.0.0.1", "port": 1080, "protocol": "socks", "settings": { "udp": false } },
    { "tag": "http-in",  "listen": "127.0.0.1", "port": 8080, "protocol": "http" } ],
  "outbounds": [
    { "tag": "proxy", "protocol": "vless",
      "settings": { "address": "10.20.0.1", "port": 443, "id": "$id", "encryption": "none" } },
    { "tag": "direct", "protocol": "freedom", "streamSettings": { "sockopt": { "domainStrategy": "UseIP" } } },
    { "tag": "block", "protocol": "blackhole" } ],
  "routing": { "domainStrategy": "IPIfNonMatch", "rules": [
    { "domain": [ "full:ads.test" ], "outboundTag": "block" },
    { "domain": [ "full:intranet.test" ], "outboundTag": "direct" },
    { "ip": [ "198.51.100.0/24" ], "outboundTag": "direct" },
    { "inboundTag": [ "http-in" ], "port": "8000-8999", "outboundTag": "block" } ] } }
EOF
echo '--- 1. check the configs'
for f in server client; do
  $X run -test -c "$d/$f.json" 2>&1 | grep -oE '\[Warning\].*|Configuration OK|Failed.*' | grep -v 'core: Xray' | sed "s/^/  $f.json: /" | cut -c1-140
done
sudo ip netns exec $s "$X" run -c "$d/server.json" >/dev/null 2>&1 &
sudo ip netns exec $c "$X" run -c "$d/client.json" >/dev/null 2>&1 &
sleep 2
echo '--- 2. requests through the client: which outbound takes them'
get() { # get прокси-опция цель
  r=$(sudo ip netns exec $c curl -s -m 4 -w '|%{http_code}|%{exitcode}' $1 "$2" 2>/dev/null)
  body=$(printf %s "${r%%|*}" | tr -d '\n'); code=${r#*|}; code=${code%%|*}; ex=${r##*|}
  [ "$code" = 000 ] && empty="no answer (curl exit $ex)" || empty="HTTP $code with an empty body"
  printf '  %-46s -> %s\n' "$2 via ${1%% *}" "${body:-$empty}"
}
get "--socks5-hostname 127.0.0.1:1080" http://intranet.test/
get "--socks5-hostname 127.0.0.1:1080" http://remote.test/
get "--socks5-hostname 127.0.0.1:1080" http://ads.test/
get "--socks5-hostname 127.0.0.1:1080" http://198.51.100.10/
get "--socks5-hostname 127.0.0.1:1080" http://203.0.113.10/
get "--proxy 127.0.0.1:8080" http://remote.test/
get "--proxy 127.0.0.1:8080" http://remote.test:8081/
sleep 0.5
echo '--- 3. the client access log'
sed -E 's/^[0-9/]+ [0-9:.]+ //; s/^from (tcp:)?127\.0\.0\.1:[0-9]+ /from local /' "$d/client-access.log" | sed 's/^/  /'
echo '--- 4. what the server saw'
sed -E 's/^[0-9/]+ [0-9:.]+ //; s/:[0-9]{4,5} accepted/ accepted/' "$d/server-access.log" | sed 's/^/  /'
echo '--- 5. can the client reach remote directly?'
sudo ip netns exec $c curl -s -m 3 -o /dev/null -w '  curl http://203.0.113.10/ without the proxy -> exit %{exitcode} %{errormsg}\n' http://203.0.113.10/
echo '--- cleanup'
cleanup; trap - EXIT
ip netns list | grep -cE "^hbh-(rc|rs|w1|w2)( |$)"
```

Вот что получилось на нашем сервере (Xray 26.11.9):
```
--- 1. check the configs
  server.json: Configuration OK
  client.json: Configuration OK
--- 2. requests through the client: which outbound takes them
  http://intranet.test/ via --socks5-hostname    -> this is intranet
  http://remote.test/ via --socks5-hostname      -> this is remote
  http://ads.test/ via --socks5-hostname         -> no answer (curl exit 56)
  http://198.51.100.10/ via --socks5-hostname    -> this is intranet
  http://203.0.113.10/ via --socks5-hostname     -> this is remote
  http://remote.test/ via --proxy                -> this is remote
  http://remote.test:8081/ via --proxy           -> HTTP 503 with an empty body
--- 3. the client access log
  from local accepted tcp:intranet.test:80 [socks-in -> direct]
  from local accepted tcp:remote.test:80 [socks-in >> proxy]
  from local accepted tcp:ads.test:80 [socks-in -> block]
  from local accepted tcp:198.51.100.10:80 [socks-in -> direct]
  from local accepted tcp:203.0.113.10:80 [socks-in >> proxy]
  from local accepted http://remote.test/ [http-in >> proxy]
  from local accepted http://remote.test:8081/ [http-in -> block]
--- 4. what the server saw
  from 10.20.0.10 accepted tcp:remote.test:80 [vless-in >> direct]
  from 10.20.0.10 accepted tcp:203.0.113.10:80 [vless-in >> direct]
  from 10.20.0.10 accepted tcp:remote.test:80 [vless-in >> direct]
--- 5. can the client reach remote directly?
  curl http://203.0.113.10/ without the proxy -> exit 7 Failed to connect to 203.0.113.10 port 80 after 0 ms: Couldn't connect to server
--- cleanup
0
```

Разберём.

**Шаг 1: проверка настроек.** `xray run -test` разобрал оба файла и ответил `Configuration OK`; предупреждений (их скрипт тоже показывает) нет. Ошибки синтаксиса и недопустимые значения он показал бы здесь, до запуска. Но поле с опечаткой в имени он молча пропустит - подробнее в уроке 92.

**Шаг 2 и 3: куда ушли запросы.** В журнале доступа клиента после каждого соединения указано `[вход -> выход]` или `[вход >> выход]`. Стрелка `->` значит, что сработало одно из правил, `>>` - что ни одно не подошло и соединение ушло на выход по умолчанию (первый в списке, `proxy`).

- `intranet.test` совпал со вторым правилом по домену и ушёл в `direct` - ответил сайт локальной сети;
- `remote.test` по доменам не совпал; из-за `IPIfNonMatch` Xray разрешил его в `203.0.113.10` и проверил правила по IP - тоже мимо, поэтому `>> proxy`, и ответ пришёл через сервер. Адрес нужен был только для сверки: на выход ушло исходное имя, поэтому сервер увидел `remote.test`. Здесь ответ дали статические `hosts`, и наружу ничего не ушло. С настоящими серверами в `dns.servers` запрос для сверки идёт через маршрутизацию Xray, как обычное соединение (здесь - на выход по умолчанию `proxy`). А без них (или с `localhost`) Xray спрашивает системный резолвер, и запрос уходит с машины клиента мимо прокси: это утечка DNS (урок 97);
- `ads.test` совпал с первым правилом и ушёл в `block`: `blackhole` просто закрыл соединение, и curl ничего не получил (код 52 - соединение закрыто без данных, 56 - оборвано; от прогона к прогону бывает и то и другое); при желании blackhole умеет отвечать и HTTP 403. Слово `accepted` в журнале значит только, что вход принял запрос: SOCKS-вход отвечает программе "успех" ещё до выбора выхода, а дошло ли соединение до цели, журнал доступа не говорит;
- `198.51.100.10` пришёл как IP и совпал с правилом по адресу (`-> direct`), а `203.0.113.10` - ни с чем (`>> proxy`);
- через HTTP-вход `remote.test` на порт 80 ушёл в `proxy`, а на порт 8081 совпал с четвёртым правилом (вход `http-in` и порт 8000-8999) и попал в `block`. Для обычного HTTP-запроса (не CONNECT) HTTP-вход Xray, не получив ответа от выхода, сам отвечает 503 с пустым телом. Для HTTPS через HTTP-прокси (метод CONNECT, урок 84) он сначала отвечает 200, и блокировка выглядит как обрыв.

**Шаг 4: что видел сервер.** До сервера дошли только три соединения, которые клиент отправил в `proxy`. Сервер видит адрес клиента (`10.20.0.10`) и имя или адрес назначения. Правил у него нет: единственный выход `freedom` - он же выход по умолчанию, поэтому в журнале `>>`.

**Шаг 5: напрямую нельзя.** Без прокси клиент до `203.0.113.10` не достаёт: маршрута нет. То есть `remote` открывался только благодаря выходу `proxy`.

В конце `0`: все пространства имён удалены.

## Безопасность: что настраивать осторожно

Принцип: **Xray выполняет ровно то, что написано в правилах, а по умолчанию отправляет всё на первый выход**. Ошибка в порядке правил или в выборе выхода по умолчанию незаметно меняет, куда идёт трафик.

Как защищаться:

- **слушать локальные входы только на `127.0.0.1`**; входы для удалённых клиентов - с аутентификацией (UUID, пароли) и закрытые файерволом от лишних;
- **не снимать защиту `finalRules`** без нужды: на сервере она не даёт клиентам через прокси попасть во внутреннюю сеть сервера, `127.0.0.1` и служебные адреса; разрешать только конкретные сети, как в опыте. Входы `socks`, `http` и `tunnel` этой защитой не прикрыты вовсе, поэтому открытыми наружу их не оставляют;
- **думать о выходе по умолчанию**: если первым стоит `direct`, всё неучтённое пойдёт мимо прокси, если `proxy` - наоборот; ставить первым то, что безопаснее для задачи;
- **учитывать, по чему сопоставляются правила**: правила по домену не видят соединений, пришедших с IP, без sniffing; утечки DNS - урок 97;
- **проверять настройку** `xray run -test` и смотреть в журнал доступа, куда реально ушли соединения;
- **беречь журнал доступа**: в нём адреса клиентов и все посещённые адреса; на сервере его лучше отключать (`"access": "none"`) или маскировать адреса (`maskAddress` скрывает IP, но не имена сайтов).

## Итог

- Xray состоит из входов, правил маршрутизации и выходов; настройка - один JSON с разделами `log`, `dns`, `inbounds`, `outbounds`, `routing`.
- Вход определяет, как программа принимает соединения (`socks`, `http`, `vless` и др., транспорт и безопасность в `streamSettings`).
- Выход определяет, куда соединение уходит: `freedom`, `blackhole` или другой прокси; первый выход - по умолчанию.
- Правила проверяются по порядку, первое совпавшее решает; условия - домен, IP, порт, вход, протокол, пользователь.
- `domainStrategy` решает, когда разрешать домены в IP для правил по адресу; в журнале доступа `->` значит правило, `>>` - выход по умолчанию.

## Что почитать

- Документация Xray (xtls.github.io): разделы "Конфигурация" - входы, выходы, маршрутизация (routing), DNS, freedom и blackhole; "Краткий обзор функции маршрутизации" (часть 1).
- `xray help`, `xray run -test`.
