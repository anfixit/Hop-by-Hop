# Урок 96. sing-box: inbound, outbound, route, selector, urltest

Xray, с которым мы работали в уроках 90-95, чаще ставят на сервер. На стороне клиента - на компьютере, телефоне или домашнем роутере (урок 101) - популярен **sing-box** (проект SagerNet, язык Go): одна программа, которая умеет и прокси-протоколы, и перехват всего трафика устройства (tun, урок 97), и маршрутизацию по правилам. Устроен он похоже на Xray - входы, выходы, правила, - но в деталях иначе. В этом уроке - строение настроек, правила маршрутизации и две группы выходов: ручной выбор (selector) и автоматический по задержке (urltest). Источник - документация и исходный код sing-box 1.14.5.

## Строение настроек

Настройки sing-box - один файл JSON с разделами верхнего уровня; главные из них:

- `log` - журнал: `level` (`trace`, `debug`, `info`, `warn`, `error`, `fatal`, `panic`), `output` - файл;
- `dns` - собственный DNS sing-box (урок 97);
- `inbounds` - **входы**: откуда трафик попадает в sing-box. Например, `mixed` - SOCKS и HTTP-прокси на одном порту, `tun` - виртуальный сетевой интерфейс (урок 50) для всего трафика устройства, а также серверные входы протоколов (`vless`, `shadowsocks` и другие);
- `outbounds` - **выходы**: куда он отправляет соединения. `direct` - напрямую, выходы протоколов (`socks`, `http`, `shadowsocks`, `vless`, `trojan` и другие) - через прокси, а `selector` и `urltest` - **группы**, которые сами ничего не передают, а выбирают один из других выходов;
- `endpoints` - то, что одновременно и вход, и выход, например WireGuard (урок 87);
- `route` - **маршрутизация**: правила и выход по умолчанию;
- `experimental` - дополнительное, например **Clash API** для управления на ходу.

У каждого входа и выхода есть `type`, а `tag` - имя, по которому на него ссылаются правила, группы и API (без тега на объект не сослаться).

Отличие от Xray, которое сразу бросается в глаза: **sing-box строго проверяет настройки**. Неизвестное поле - ошибка, и программа не запустится, тогда как Xray опечатку в имени поля молча пропускает (урок 92). Формат тоже меняется от версии к версии: в sing-box 1.11 выходы `dns` и `block` и настройки sniffing во входах объявлены устаревшими и заменены **действиями правил** (rule actions); в 1.13 выход `dns` и эти поля входов удалены, а `block` документация тоже считает удалённым, хотя в 1.14.5 он ещё работает.

## Правила маршрутизации

`route.rules` - список правил, которые проверяются **по порядку**. У правила есть условия и действие:

- **условия**: `inbound` (с какого входа), `domain`, `domain_suffix`, `domain_keyword`, `domain_regex`, `ip_cidr`, `port`, `protocol` (какой протокол распознал sniff), `process_name` (какая программа), `rule_set` (готовые наборы правил: встроенные, из файла или скачиваемые) и другие. Внутри одного правила условия о назначении (все виды `domain...` и `ip_cidr`) объединяются через "или", а с остальными группами (порт, источник, вход, процесс) - через "и"; из списка значений достаточно любого;
- **действие** (`action`): **итоговые** - `route` (отправить в выход, по умолчанию; достаточно указать `outbound`), `reject` (отказать), `hijack-dns` (передать запрос DNS в DNS sing-box, урок 97) и особый `bypass` (для режима `auto_redirect` в Linux; без него с указанным `outbound` работает как `route`), - и **неитоговые**, после которых проверка продолжается: `sniff` (распознать протокол и имя), `resolve` (разрешить имя в адрес), `route-options` (параметры соединения).

Первое правило, которое подошло и дало итоговое действие, решает судьбу соединения. Если ни одно не подошло, соединение уходит в `route.final` (если его нет - в первый выход списка).

Как и в Xray (урок 92), правила по домену не сработают, если программа дала прокси только IP. Поэтому первым правилом обычно ставят `{"action": "sniff"}`: sing-box прочитает имя из `Host` HTTP, SNI TLS или QUIC, и дальше правила по домену его увидят.

## Группы: selector и urltest

**selector** - выход-переключатель: список выходов (`outbounds`) и выбранный по умолчанию (`default`, иначе первый). Переключают его на ходу, без перезапуска: через Clash API (им пользуются веб-панели) или, с версии 1.14, через службу API самого sing-box (`services`, тип `api`, протокол gRPC - её используют официальные графические клиенты). Если включён файл кэша (`experimental.cache_file`), после перезапуска selector вернётся к последнему выбору, а не к `default`. `interrupt_exist_connections` решает, рвать ли уже открытые соединения при переключении.

**urltest** - выход, который выбирает сам: он периодически отправляет через каждый выход из списка запрос `HEAD` на адрес `url` (по умолчанию `https://www.gstatic.com/generate_204` - страница, которая отвечает пустым ответом с кодом 204) и измеряет время от начала подключения через выход (TCP, рукопожатие прокси) до заголовков ответа. Код ответа не проверяется: годится любой ответ HTTP, а проверка не проходит, только если ответа нет совсем. Выход меняется, только если другой быстрее больше чем на `tolerance` мс (по умолчанию 50); при разнице в пределах порога остаётся уже выбранный (или тот, что раньше в списке) - чтобы группа не скакала туда-сюда из-за случайных колебаний. Проверка идёт при запуске и затем каждые `interval` (по умолчанию 3 минуты) - с первого соединения через группу, после `idle_timeout` без соединений (по умолчанию 30 минут) проверки останавливаются. Выход, у которого проверка не прошла, из выбора выпадает (если не прошли все - берётся первый из списка); если не удалось соединение через текущий выход, группа сразу выбирает заново, не дожидаясь проверки.

Группы можно вкладывать: `urltest` внутри `selector` - частая схема "автоматически или вручную".

## Clash API

`experimental.clash_api` поднимает HTTP-интерфейс управления (совместимый с программой Clash): `external_controller` - адрес и порт, `secret` - ключ, который нужно передавать в заголовке `Authorization: Bearer <ключ>`. Через него смотрят состояние групп (`GET /proxies/<тег>`), меняют выбор selector (`PUT /proxies/<тег>`; urltest так не переключить), видят соединения и результаты проверок. Пустой `external_controller` - API выключен.

![Входы, правила и группы sing-box](img/singbox.png)

## Как это увидеть в Linux

Пять пространств имён: клиент `hbh-bc` (`10.20.0.10`), где работает sing-box, маршрутизатор `hbh-br`, два SOCKS-прокси - A (`10.20.1.2`) и B (`10.20.2.2`, оба на microsocks) - и сайт `198.51.100.10`, который отвечает, с какого адреса к нему пришли. На пути к A маршрутизатор добавляет 20 мс задержки, к B - 60 мс. У sing-box один вход `mixed` на `127.0.0.1:2080`, выходы `proxy-a`, `proxy-b` и `direct`, группа `select` (по умолчанию `proxy-b`) и группа `auto` (urltest по A и B, проверка каждые 3 секунды запросом `HEAD /generate_204` к сайту, который отвечает 204). Правила: sniff; `corp.test` и его поддомены (`domain_suffix`) - отказ; `site.test` - в `select`; остальное - `auto`. Clash API слушает на `127.0.0.1:9090` со случайным ключом. Нужны Linux (подойдёт WSL2), права sudo, sing-box (официальный релиз; у нас в `/opt/hbh-singbox`), curl, python3, microsocks и tc; всё создаётся в пространствах имён и удаляется в конце.

Создай файл `singbox.sh` и запусти `bash singbox.sh`:
```
set -u
SB=$(command -v sing-box || ls /opt/hbh-singbox/sing-box 2>/dev/null)
for c in curl python3 microsocks tc; do
  command -v "$c" >/dev/null || { echo "нужны curl, python3, microsocks и tc: sudo apt install curl python3 microsocks iproute2"; exit 1; }
done
[ -n "$SB" ] || { echo "нужен sing-box: официальный релиз github.com/SagerNet/sing-box (файл sing-box в PATH)"; exit 1; }
c=hbh-bc; r=hbh-br; pa=hbh-ba; pb=hbh-bb; w=hbh-bw
all="$c $r $pa $pb $w"
d=$(mktemp -d); chmod 755 "$d"
cleanup() { for n in $all; do sudo ip netns pids $n 2>/dev/null | xargs -r sudo kill; done; sleep 0.5
  for n in $all; do sudo ip netns del $n 2>/dev/null; done; rm -rf "$d"; }
trap cleanup EXIT
for n in $all; do sudo ip netns del $n 2>/dev/null; sudo ip netns add $n; sudo ip -n $n link set lo up; done
# маршрутизатор hbh-br соединяет всех: клиент 10.20.0.10, прокси A 10.20.1.2, прокси B 10.20.2.2, сайт 198.51.100.10
i=0; for x in "$c 10.20.0" "$pa 10.20.1" "$pb 10.20.2" "$w 198.51.100"; do set -- $x
  sudo ip link add e$i netns $r type veth peer name e0 netns $1
  sudo ip -n $r addr add $2.1/24 dev e$i; sudo ip -n $r link set e$i up
  h=2; [ $1 = $c ] && h=10; [ $1 = $w ] && h=10
  sudo ip -n $1 addr add $2.$h/24 dev e0; sudo ip -n $1 link set e0 up; sudo ip -n $1 route add default via $2.1
  i=$((i + 1)); done
sudo ip netns exec $r sysctl -qw net.ipv4.ip_forward=1
# задержка на пути к прокси: A - 20 мс, B - 60 мс (в одну сторону)
sudo ip netns exec $r tc qdisc add dev e1 root netem delay 20ms; sudo ip netns exec $r tc qdisc add dev e2 root netem delay 60ms
(sudo ip netns exec $w python3 -c '
import http.server
class H(http.server.BaseHTTPRequestHandler):
    def do_HEAD(self):   # так проверяет urltest; ответ 204 без тела
        self.send_response(204); self.end_headers()
    def do_GET(self):
        b = ("site %s: you came from %s\n" % (self.headers.get("Host"), self.client_address[0])).encode()
        self.send_response(200); self.send_header("Content-Length", str(len(b))); self.end_headers(); self.wfile.write(b)
    def log_message(self, *a): pass
http.server.ThreadingHTTPServer(("198.51.100.10", 80), H).serve_forever()' >/dev/null 2>&1 &)
(sudo ip netns exec $pa microsocks -i 10.20.1.2 -p 1080 >/dev/null 2>&1 &)
(sudo ip netns exec $pb microsocks -i 10.20.2.2 -p 1080 >/dev/null 2>&1 &)
# HTTPServer при запуске ищет имя своего адреса в DNS, а DNS в лаборатории нет: ждём, пока сайт начнёт слушать порт
for k in $(seq 50); do sudo ip netns exec $w ss -ltn | grep -q '198.51.100.10:80' && break; sleep 0.3; done
key=$(head -c 12 /dev/urandom | od -An -tx1 | tr -d ' \n')   # пароль Clash API
cat > "$d/config.json" <<EOF
{
  "log": { "level": "debug", "output": "$d/sing-box.log", "timestamp": false },
  "inbounds": [ { "type": "mixed", "tag": "in", "listen": "127.0.0.1", "listen_port": 2080 } ],
  "outbounds": [
    { "type": "socks", "tag": "proxy-a", "server": "10.20.1.2", "server_port": 1080 },
    { "type": "socks", "tag": "proxy-b", "server": "10.20.2.2", "server_port": 1080 },
    { "type": "direct", "tag": "direct" },
    { "type": "selector", "tag": "select", "outbounds": [ "proxy-a", "proxy-b", "direct" ], "default": "proxy-b" },
    { "type": "urltest", "tag": "auto", "outbounds": [ "proxy-a", "proxy-b" ],
      "url": "http://198.51.100.10/generate_204", "interval": "3s", "tolerance": 50 }
  ],
  "route": {
    "rules": [
      { "action": "sniff" },
      { "domain_suffix": [ "corp.test" ], "action": "reject" },
      { "domain": [ "site.test" ], "outbound": "select" }
    ],
    "final": "auto"
  },
  "experimental": { "clash_api": { "external_controller": "127.0.0.1:9090", "secret": "$key" } }
}
EOF
echo '--- 1. sing-box check'
out=$($SB check -c "$d/config.json" 2>&1) && echo "  config.json: ok" || echo "  config.json: $(echo "$out" | head -1)"
sed 's/"final": "auto"/"finall": "auto"/' "$d/config.json" > "$d/typo.json"
echo "  typo.json (finall): $($SB check -c "$d/typo.json" 2>&1 | grep -oE 'unknown field.*|json: .*' | head -1)"
touch "$d/sing-box.log"   # чтобы файл журнала принадлежал тебе
(sudo ip netns exec $c "$SB" run -c "$d/config.json" >/dev/null 2>&1 &)
sleep 3
get() { sudo ip netns exec $c curl -s -m 5 -x socks5://127.0.0.1:2080 --resolve "$1:80:198.51.100.10" "http://$1/" || echo "(no answer, curl exit $?)"; }
api() { sudo ip netns exec $c curl -s -m 5 -H "Authorization: Bearer $key" "$@"; }
now() { api "http://127.0.0.1:9090/proxies/$1" | python3 -c 'import json,sys; p=json.load(sys.stdin); print(p["now"])'; }
delays() { for o in proxy-a proxy-b; do printf '%s %s ms  ' $o "$(api "http://127.0.0.1:9090/proxies/$o" | python3 -c 'import json,sys; h=json.load(sys.stdin)["history"]; print(h[-1]["delay"] if h else "-")')"; done; echo; }
echo '--- 2. routing: curl gives the proxy only the IP 198.51.100.10, the name is in the Host header'
for h in site.test other.test app.corp.test; do
  n=$(wc -l < "$d/sing-box.log"); printf '  %-14s -> %s\n' "$h" "$(get $h)"
  tail -n +$((n + 1)) "$d/sing-box.log" | grep -E '^[A-Z]+ \[[0-9]+ ' | grep -oE 'router: (sniffed .*|match\[[0-9]+\].*)|outbound/[a-z]+\[[a-z-]+\]: outbound connection.*' | sed 's/^/      log: /'
done
echo '--- 3. Clash API: what the groups chose'
echo "  urltest auto: now $(now auto); last tests: $(delays)"
echo "  selector select: now $(now select)"
echo "  without the key: HTTP $(sudo ip netns exec $c curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:9090/proxies)"
api -X PUT -d '{"name":"direct"}' http://127.0.0.1:9090/proxies/select -o /dev/null -w '  PUT select = direct: HTTP %{http_code}\n'
printf '  %-14s -> %s\n' site.test "$(get site.test)"
echo '--- 4. proxy A becomes slow (20 ms -> 300 ms)'
sudo ip netns exec $r tc qdisc change dev e1 root netem delay 300ms
for k in 1 2 3; do get other.test >/dev/null; sleep 3; done   # ждём несколько проверок (раз в 3 секунды)
echo "  urltest auto: now $(now auto); last tests: $(delays)"
printf '  %-14s -> %s\n' other.test "$(get other.test)"
echo '--- cleanup'
cleanup; trap - EXIT
ip netns list | grep -cE "^hbh-b[crabw]( |$)"
```

Вот что получилось на нашем сервере (sing-box 1.14.5):
```
--- 1. sing-box check
  config.json: ok
  typo.json (finall): json: route.finall: json: unknown field "finall"
--- 2. routing: curl gives the proxy only the IP 198.51.100.10, the name is in the Host header
  site.test      -> site site.test: you came from 10.20.2.2
      log: router: match[0] => sniff
      log: router: sniffed protocol: http, domain: site.test
      log: router: match[2] domain=site.test => route(select)
      log: outbound/socks[proxy-b]: outbound connection to 198.51.100.10:80
  other.test     -> site other.test: you came from 10.20.1.2
      log: router: match[0] => sniff
      log: router: sniffed protocol: http, domain: other.test
      log: outbound/socks[proxy-a]: outbound connection to 198.51.100.10:80
  app.corp.test  -> (no answer, curl exit 52)
      log: router: match[0] => sniff
      log: router: sniffed protocol: http, domain: app.corp.test
      log: router: match[1] domain_suffix=corp.test => reject
--- 3. Clash API: what the groups chose
  urltest auto: now proxy-a; last tests: proxy-a 122 ms  proxy-b 422 ms  
  selector select: now proxy-b
  without the key: HTTP 401
  PUT select = direct: HTTP 204
  site.test      -> site site.test: you came from 10.20.0.10
--- 4. proxy A becomes slow (20 ms -> 300 ms)
  urltest auto: now proxy-b; last tests: proxy-a 1802 ms  proxy-b 362 ms  
  other.test     -> site other.test: you came from 10.20.2.2
--- cleanup
0
```

Разберём.

**Шаг 1: проверка.** `sing-box check` принял файл, а копию с опечаткой `finall` отверг с ошибкой `unknown field "finall"` - в отличие от Xray.

**Шаг 2: правила.** curl каждый раз давал прокси только IP `198.51.100.10` (как в уроке 92, имя - только в заголовке `Host`). Журнал на уровне `debug` показывает, как решался маршрут:

- `site.test`: сначала сработало правило 0 - `sniff`, неитоговое, и проверка пошла дальше; sniff нашёл `http, domain: site.test`, сработало правило 2 (`match[2]`) - выход `select`, который по умолчанию указывает на `proxy-b`. Сайт увидел адрес прокси B `10.20.2.2`;
- `other.test`: имя найдено, но ни одно правило не подошло - соединение ушло в `final`, группу `auto`, а она выбрала более быстрый `proxy-a`. Сайт увидел `10.20.1.2`;
- `app.corp.test`: сработало правило 1 - `reject`, соединение закрыто, curl получил пустой ответ (код 52).

**Шаг 3: Clash API.** Группа `auto` выбрала `proxy-a`: его проверка заняла около 122 мс, а у B - 422 мс. Задержка в опыте добавлена только в сторону прокси (20 мс к A, 60 мс к B), а за одну проверку пакеты проходят это плечо шесть раз: SYN к прокси, приветствие SOCKS, команда CONNECT, ответ сайта прокси на подключение, запрос HTTP и ответ на него. Отсюда 6 x 20 = 120 мс у A; у B ожидалось бы 6 x 60 = 360 мс. Показанные 122 и 422 мс - последние записи каждого выхода, и сделаны они в разные проверки; в 422 мс, вероятно, вошли разовые затраты первой проверки (например, запрос ARP маршрутизатора, который тоже задерживает netem). В шаге 4 у B уже 362. `select` указывает на `proxy-b`. Без ключа API ответил `401`. Запросом `PUT` мы переключили `select` на `direct` (ответ `204`) - и следующий запрос к `site.test` пришёл на сайт уже с адреса самого клиента `10.20.0.10`, без перезапуска sing-box.

**Шаг 4: urltest переключается.** Мы увеличили задержку к A до 300 мс и подождали несколько проверок (группа проверяет выходы с шага 2, когда ею впервые воспользовались). Очередная проверка показала у A 1802 мс (6 x 300) против 362 мс у B - разница больше `tolerance`, и `auto` переключилась на `proxy-b`: сайт увидел `10.20.2.2`.

В конце `0`: все пространства имён удалены.

## Безопасность: управление клиентом - тоже вход

Принцип: **всё, что управляет прокси-клиентом или принимает в него трафик, - это вход, и его надо закрывать так же, как вход сервера**.

Как защищаться:

- **Clash API - только на `127.0.0.1` и с ключом**: через него можно переключить выход (например, на `direct`, мимо прокси) и увидеть все соединения; документация прямо требует ключ, если API слушает на `0.0.0.0`, но он нужен и на `127.0.0.1` - к API может обратиться любая программа на этой машине, в том числе скрипт открытой веб-страницы (CORS по умолчанию разрешает любой источник; браузеры частично защищают локальные адреса от публичных страниц, но полагаться на это нельзя); у нас без ключа - `401`; то же касается службы `api` в `services` - на `127.0.0.1` и с `secret`;
- **локальные входы (`mixed`, `socks`, `http`) - на `127.0.0.1`**: на `0.0.0.0` это открытый прокси для всей сети (урок 84); если вход нужен другим устройствам (роутер, урок 101) - с паролями (`users`) и файерволом;
- **порядок правил**: правило выше перекрывает правило ниже; отказ (`reject`) для того, что не должно уходить через прокси, ставят до общих правил, а `final` выбирают осознанно;
- **автоматический выбор - это доверие к проверке**: urltest выбирает самый быстрый выход, а не самый надёжный, и засчитывает любой ответ HTTP - даже страницу-заглушку; в группе должны быть только выходы, которым ты доверяешь;
- **`direct` в группе** - соединение может пойти мимо прокси; это нормально, если так задумано, но об этом надо помнить;
- **строгая проверка настроек** - преимущество: `sing-box check` перед запуском ловит опечатки, которые в Xray прошли бы молча.

## Итог

- Настройки sing-box: `inbounds` (откуда трафик: mixed, tun, серверные входы), `outbounds` (куда: direct, протоколы, группы), `endpoints`, `route`, `dns`, `experimental`; у всего есть `type` и `tag`. Неизвестное поле - ошибка.
- Правила проверяются по порядку; первое подходящее с итоговым действием (`route`, `reject`, `hijack-dns`, `bypass`) решает судьбу соединения, иначе - `final`. `sniff` и `resolve` - неитоговые действия; sniff ставят первым, чтобы правила по домену видели имя.
- `selector` - ручной выбор выхода через Clash API; `urltest` - автоматический по задержке ответа на `HEAD` к `url` (любой ответ HTTP засчитывается), с порогом `tolerance` и проверками каждые `interval`, пока группой пользуются.
- Clash API и локальные входы - на `127.0.0.1`, API - с ключом.

## Что почитать

- Документация sing-box (sing-box.sagernet.org): разделы Configuration - Inbound, Outbound (selector, urltest), Route (Rule, Rule Action, Protocol Sniff), Experimental - Clash API; страницы Deprecated и Migration о том, что изменилось в 1.11-1.14.
