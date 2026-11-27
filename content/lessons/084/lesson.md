# Урок 84. Прокси: прямой и обратный, HTTP CONNECT, SOCKS5

Начинаем блок про прокси и туннели. **Прокси** - посредник, который выполняет запросы по поручению другого (Таненбаум, разд. 7.5.2): принимает запрос, сам выполняет его и возвращает результат. Олифер (гл. 28, раздел "Прокси-серверы") описывает прокси как посредника, который логически разрывает прямое соединение между клиентом и сервером, чтобы его контролировать. В этом уроке разберём, от чьего имени действует прокси (клиента или сервера), как через него проходят HTTP, HTTPS и любые TCP-соединения, что он при этом видит, и почему прокси, открытый всему интернету, - проблема его владельца.

## Прямой прокси: от имени клиента

**Прямой прокси** (forward proxy) стоит на стороне клиентов. Клиент знает о нём и отправляет запросы ему, а прокси сам устанавливает соединение с сервером - от своего адреса, но по поручению клиента. Сервер видит адрес прокси, а не клиента (Олифер, с. 877).

Зачем это нужно:

- **контроль доступа**: прокси проверяет запрос по правилам администратора, может потребовать аутентификацию, запретить сайты или виды файлов, вести журнал (Олифер, с. 877-879);
- **общий кеш**: популярные страницы прокси отдаёт из своего кеша, не обращаясь к серверу (Таненбаум, с. 790-792). Сегодня, когда почти весь веб зашифрован, такой кеш для HTTPS не работает: прокси не видит содержимого;
- **выход из закрытой сети**: если у клиентов нет прямого маршрута в интернет, прокси - единственный путь наружу. Олифер подчёркивает, что прокси работает как средство защиты, только если трафик нельзя пустить в обход;
- **сокрытие клиента**: на уровне IP сервер видит только прокси (Таненбаум, с. 792). Но HTTP-прокси может сам выдать клиента в заголовке: Squid, например, по умолчанию добавляет X-Forwarded-For с адресом клиента. Сокрытие - это и плюс для приватности, и минус для защиты: в журналах сервера и других средств защиты виден не настоящий источник (Олифер, с. 874).

Олифер различает **прокси прикладного уровня**, который понимает конкретный протокол (HTTP, почту) и видит содержимое, и **прокси сеансового уровня**, который просто передаёт TCP-соединения любого приложения (с. 879). Первый умнее, второй универсальнее. HTTP-прокси - пример первого, SOCKS - второго. Граница не жёсткая: после команды CONNECT (ниже) и HTTP-прокси просто ретранслирует TCP, как прокси сеансового уровня.

## HTTP-прокси

Клиент, настроенный на HTTP-прокси, отправляет ему обычный запрос HTTP, но с **полным адресом** в строке запроса: не `GET / HTTP/1.1`, а `GET http://www.site.test/ HTTP/1.1` (absolute-form, RFC 9112, разд. 3.2.2). По адресу прокси понимает, куда идти. Ответ он возвращает клиенту и добавляет заголовок **Via** со своим именем и в запрос к серверу, и в ответ клиенту (RFC 9110, разд. 7.6.3, требует этого от прокси, но многие реализации, например nginx, его не ставят) - так видно, что сообщение прошло через посредника. При открытом HTTP прокси видит и может менять всё: адреса, заголовки, cookies, содержимое (урок 75).

## HTTPS через прокси: CONNECT

С HTTPS прокси так поступить не может: шифрование идёт между клиентом и сервером, и прокси не должен его видеть. Для этого есть метод **CONNECT** (RFC 9110, разд. 9.3.6; у Таненбаума он есть в таблице методов HTTP, с. 742):

- клиент отправляет прокси `CONNECT www.site.test:443 HTTP/1.1`;
- прокси устанавливает TCP-соединение с сервером и отвечает `200 Connection established`;
- дальше прокси превращается в **туннель**: просто пересылает байты в обе стороны, а клиент проводит рукопожатие TLS прямо с сервером.

Прокси видит строку CONNECT (имя и порт), весь открытый ClientHello - SNI (если не используется ECH, урок 82), ALPN, наборы шифров и расширения, то есть отпечаток клиента (урок 80), - ответ сервера ServerHello, а ещё адрес клиента, объёмы и время передачи. Не видит он содержимого: прочитать его он сможет, только если перехватывает TLS собственным корневым сертификатом (урок 82). Через CONNECT можно провести любой протокол поверх TCP, не только TLS. Поэтому прокси обычно разрешает CONNECT только на порт 443 - так через него не попасть на SSH, почтовые серверы и другие службы. Но что идёт внутри туннеля на порт 443, прокси всё равно не знает.

## SOCKS5

**SOCKS5** (RFC 1928) - прокси сеансового уровня: он ничего не знает о прикладном протоколе и передаёт любые TCP-соединения (а с командой UDP ASSOCIATE - и UDP). Разговор с ним двоичный и короткий:

1. Клиент здоровается: версия 5 и список способов аутентификации, которые он умеет (без аутентификации, логин и пароль по RFC 1929 и другие). Сервер выбирает один.
2. Клиент отправляет **запрос**: команду (CONNECT - установить соединение, BIND - принять входящее, UDP ASSOCIATE - для UDP) и адрес назначения - IPv4, IPv6 или **доменное имя**.
3. Сервер отвечает, удалось ли, и дальше просто пересылает данные.

Важная деталь - **кто разрешает имя**. Если клиент сам превращает имя в адрес и передаёт прокси IP, то запрос DNS уходит из сети клиента мимо прокси. Если клиент передаёт прокси имя, разрешает его прокси. В curl первое - `--socks5` (или `socks5://`), второе - `--socks5-hostname` (`socks5h://`). Разница важна для приватности: запрос DNS мимо прокси выдаёт, куда идёт клиент (утечки DNS, урок 97).

И главное: **сами протоколы SOCKS5 и HTTP-прокси ничего не шифруют**. Адрес назначения, логин и пароль (в SOCKS5 по RFC 1929 они идут как есть, в HTTP Basic - в base64) и открытые данные видит любой на пути между клиентом и прокси; содержимое HTTPS при этом защищено самим TLS. Соединение с HTTP-прокси можно завернуть в TLS (HTTPS-прокси), но и тогда наблюдатель видит, что это TLS к прокси. Протоколы вроде Shadowsocks (урок 89) решают ещё одну задачу - чтобы поток нельзя было отличить по виду (урок 88).

## Прозрачный прокси

Бывает, что клиент о прокси не знает: маршрутизатор или шлюз сам перенаправляет его соединения на прокси правилами netfilter (REDIRECT, если прокси на той же машине, или TPROXY, урок 59). Такой прокси называют **прозрачным** (в RFC 9110 - interception proxy, перехватывающий). Это не то же, что поддержка прокси в ОС клиента, о которой пишет Олифер (с. 880): там приложения о прокси не знают, но знает сама ОС, а при прозрачном прокси о нём не знает и ОС клиента. Так работают многие корпоративные фильтры и маршрутизаторы, через которые весь трафик домашней сети заворачивают в прокси (урок 101).

## Обратный прокси: от имени сервера

**Обратный прокси** (reverse proxy) стоит на стороне серверов и действует от их имени (Таненбаум, с. 734-735). Клиент думает, что говорит с сайтом, а на самом деле говорит с прокси, который берёт ответ у одного из серверов за ним (бэкенда). Зачем:

- **завершение TLS**: сертификат и ключ хранятся на прокси, он расшифровывает запросы и передаёт бэкенду, часто уже по открытому HTTP во внутренней сети;
- **балансировка**: распределяет запросы между несколькими серверами и не отправляет их упавшим (Таненбаум, с. 789-790);
- **кеш и раздача статики**, сжатие, ограничение частоты запросов;
- **защита**: бэкенд не виден из интернета; облачные сервисы защиты от DDoS - это огромные обратные прокси, которые отсеивают вредный трафик (Таненбаум, с. 843-844). Когда клиентов направляют к ним через DNS, защита держится, пока настоящий адрес бэкенда скрыт: иначе атакующий пойдёт к нему напрямую.

Бэкенд видит адрес прокси, поэтому прокси передаёт адрес клиента в заголовке **X-Forwarded-For** (или стандартном **Forwarded**, RFC 7239), а схему - в X-Forwarded-Proto. Осторожно: клиент может прислать X-Forwarded-For и сам, а прокси в частой настройке (в nginx - `$proxy_add_x_forwarded_for`) не заменяет его, а дописывает в конец списка адрес, с которого к нему пришло соединение. Доверять можно только записи, которую добавил ваш собственный прокси (крайней правой), а на внешнем прокси лучше записывать адрес соединения вместо присланного списка - так и сделано в опыте (`$remote_addr`). Обратный прокси бывает и без завершения TLS: он может только смотреть на SNI и отправлять соединение нужному серверу целиком - это пригодится в уроках про Xray.

![Прямой прокси, CONNECT и обратный прокси](img/proxy.png)

## Как это увидеть в Linux

Соберём сеть из четырёх пространств имён: клиент `hbh-cl` (`192.0.2.10`) во внутренней сети, прокси `hbh-px`, сервер `hbh-sv` (`198.51.100.10`) и посторонний `hbh-out` (`203.0.113.5`) "из интернета". У клиента нет маршрута к сети сервера, а пересылку пакетов на прокси мы явно выключаем, поэтому у клиента нет пути к серверу, кроме как через программы-прокси. Имя `www.site.test` знает только прокси: для его пространства имён мы кладём отдельный файл `/etc/netns/hbh-px/hosts`, который `ip netns exec` подставляет вместо `/etc/hosts`. На прокси запустим:

- **tinyproxy** - HTTP-прокси на порту 8888, принимает только сеть `192.0.2.0/24`, CONNECT разрешён только на порт 443;
- **microsocks** - SOCKS5 на порту 1080, слушает только внутренний адрес `192.0.2.1`;
- **nginx** - обратный прокси: снаружи на `203.0.113.1:443` принимает HTTPS для `www.shop.test` и передаёт запросы серверу по открытому HTTP.

Сервер - маленькая программа на Python, которая записывает, с какого адреса к ней пришли и какие заголовки Via и X-Forwarded-For увидела; ещё один сервер `openssl s_server` отвечает по HTTPS. Нужны Linux (подойдёт WSL2), права sudo, tinyproxy, microsocks, nginx, curl, openssl, python3, tcpdump и tshark. Пакеты tinyproxy и nginx после установки сами запускают свои службы; если они тебе не нужны, останови их: `sudo systemctl disable --now tinyproxy nginx`. Наш опыт запускает свои копии программ в пространствах имён, а в конце всё удаляет, включая файл в `/etc/netns`.

Создай файл `proxies.sh` и запусти `bash proxies.sh`:
```
set -u
for c in tinyproxy microsocks nginx curl openssl python3 tcpdump tshark; do
  command -v "$c" >/dev/null || { echo "нужны tinyproxy, microsocks, nginx, curl, openssl, python3, tcpdump и tshark:"
    echo "sudo apt install tinyproxy microsocks nginx-light curl openssl python3 tcpdump tshark"; exit 1; }
done
cl=hbh-cl; px=hbh-px; sv=hbh-sv; out=hbh-out
for n in $cl $px $sv $out; do sudo ip netns pids $n 2>/dev/null | xargs -r sudo kill; sudo ip netns del $n 2>/dev/null; done
d=$(mktemp -d); chmod 755 "$d"; mkdir -m 777 "$d/rw"; mkdir "$d/ngx"   # rw/ - для программ, которые сбрасывают права (tcpdump, tinyproxy)
cleanup() {
  for n in $cl $px $sv $out; do sudo ip netns pids $n 2>/dev/null | xargs -r sudo kill; done
  sleep 0.5
  for n in $cl $px $sv $out; do sudo ip netns del $n 2>/dev/null; done
  sudo rm -rf /etc/netns/$px "$d"; sudo rmdir /etc/netns 2>/dev/null
}
trap cleanup EXIT
for n in $cl $px $sv $out; do sudo ip netns add $n; sudo ip -n $n link set lo up; done
# клиент 192.0.2.10 - прокси 192.0.2.1; посторонний 203.0.113.5 - прокси 203.0.113.1; прокси 198.51.100.1 - сервер 198.51.100.10
sudo ip link add c0 netns $cl type veth peer name c1 netns $px
sudo ip link add o0 netns $out type veth peer name o1 netns $px
sudo ip link add s0 netns $sv type veth peer name s1 netns $px
sudo ip -n $cl addr add 192.0.2.10/24 dev c0;    sudo ip -n $px addr add 192.0.2.1/24 dev c1
sudo ip -n $out addr add 203.0.113.5/24 dev o0;  sudo ip -n $px addr add 203.0.113.1/24 dev o1
sudo ip -n $sv addr add 198.51.100.10/24 dev s0; sudo ip -n $px addr add 198.51.100.1/24 dev s1
for x in "$cl c0" "$px c1" "$out o0" "$px o1" "$sv s0" "$px s1"; do set -- $x; sudo ip -n $1 link set $2 up; done
# пересылку пакетов на прокси выключаем: клиент может достучаться до сервера только через прокси-программу
sudo ip netns exec $px sysctl -qw net.ipv4.ip_forward=0
sudo mkdir -p /etc/netns/$px
echo "198.51.100.10 www.site.test" | sudo tee /etc/netns/$px/hosts >/dev/null   # имя сайта знает только прокси
# сертификаты: свой центр, сайт www.site.test и витрина www.shop.test на обратном прокси
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -days 1 -subj "/CN=Lab CA" \
  -addext "basicConstraints=critical,CA:TRUE" -keyout "$d/ca.key" -out "$d/ca.crt" 2>/dev/null
cert() {
  openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -subj "/CN=$1" -keyout "$d/$1.key" -out "$d/$1.csr" 2>/dev/null
  printf 'subjectAltName=DNS:%s\n' "$1" > "$d/$1.cnf"
  openssl x509 -req -in "$d/$1.csr" -CA "$d/ca.crt" -CAkey "$d/ca.key" -CAcreateserial -days 1 -extfile "$d/$1.cnf" -out "$d/$1.crt" 2>/dev/null
}
cert www.site.test; cert www.shop.test; chmod 600 "$d"/*.key
# сервер: HTTP на 80 записывает, кто к нему пришёл; HTTPS на 443
cat > "$d/web.py" <<'EOF'
import http.server, sys
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        h = self.headers
        line = f"server saw: peer={self.client_address[0]} Via={h.get('Via')} X-Forwarded-For={h.get('X-Forwarded-For')} X-Forwarded-Proto={h.get('X-Forwarded-Proto')}"
        open(sys.argv[1], "a").write(line + "\n")
        body = b"hello from the site\n"
        self.send_response(200); self.send_header("Content-Length", str(len(body))); self.end_headers(); self.wfile.write(body)
    def log_message(self, *a): pass
http.server.HTTPServer(("198.51.100.10", 80), H).serve_forever()
EOF
sudo ip netns exec $sv python3 "$d/web.py" "$d/server.log" >/dev/null 2>&1 &
sudo ip netns exec $sv openssl s_server -quiet -accept 443 -cert "$d/www.site.test.crt" -key "$d/www.site.test.key" -www >/dev/null 2>&1 &
# прямой прокси HTTP: только для своей сети 192.0.2.0/24, CONNECT только на порт 443
cat > "$d/tinyproxy.conf" <<EOF
User nobody
Group nogroup
Port 8888
Timeout 30
LogFile "$d/rw/tinyproxy.log"
LogLevel Connect
PidFile "$d/rw/tinyproxy.pid"
MaxClients 20
Allow 192.0.2.0/24
ConnectPort 443
ViaProxyName "px"
EOF
sudo ip netns exec $px tinyproxy -d -c "$d/tinyproxy.conf" >/dev/null 2>&1 &
# SOCKS5: microsocks слушает только адрес во внутренней сети
sudo ip netns exec $px microsocks -i 192.0.2.1 -p 1080 >/dev/null 2>&1 &
# обратный прокси: nginx снаружи принимает HTTPS для www.shop.test и передаёт серверу по HTTP
cat > "$d/nginx.conf" <<EOF
worker_processes 1;
error_log $d/nginx-error.log;
pid $d/nginx.pid;
events { worker_connections 64; }
http {
  access_log off;
  client_body_temp_path $d/ngx; proxy_temp_path $d/ngx; fastcgi_temp_path $d/ngx; uwsgi_temp_path $d/ngx; scgi_temp_path $d/ngx;
  server {
    listen 203.0.113.1:443 ssl;
    server_name www.shop.test;
    ssl_certificate $d/www.shop.test.crt;
    ssl_certificate_key $d/www.shop.test.key;
    location / {
      proxy_pass http://198.51.100.10:80;
      proxy_set_header X-Forwarded-For \$remote_addr;   # внешний прокси: адрес соединения, а не присланный список
      proxy_set_header X-Forwarded-Proto \$scheme;
    }
  }
}
EOF
sudo ip netns exec $px nginx -e "$d/nginx-error.log" -c "$d/nginx.conf" -g 'daemon off;' >/dev/null 2>&1 &
sleep 1.5
C="sudo ip netns exec $cl"
res() { tail -1 "$d/server.log"; }
echo '--- 1. the client cannot reach the server directly'
$C curl -s -m 3 -o /dev/null -w '  curl http://198.51.100.10/ -> exit %{exitcode} %{errormsg}\n' http://198.51.100.10/
echo '--- 2. forward HTTP proxy'
$C curl -sv -m 5 -x http://192.0.2.1:8888 http://www.site.test/ 2>&1 | grep -E '^> (GET|Host)|^< (HTTP|Via)' | sed 's/^/  /'
echo "  $(res)"
echo '--- 3. HTTPS through the proxy: CONNECT'
$C curl -sv -m 5 -x http://192.0.2.1:8888 --cacert "$d/ca.crt" -o /dev/null https://www.site.test/ 2>&1 \
  | grep -E '^> CONNECT|^< HTTP/1.[01] 200|SSL connection using|subject:' | sed 's/^/  /'
$C curl -s -m 5 -x http://192.0.2.1:8888 -o /dev/null -w '  CONNECT to port 22 -> exit %{exitcode}, proxy answered %{http_connect}\n' \
  --proxytunnel telnet://www.site.test:22
sudo grep -oE 'Request \(file descriptor [0-9]+\): .*' "$d/rw/tinyproxy.log" | sed 's/Request (file descriptor [0-9]*): /  proxy log, request: /'
echo '--- 4. SOCKS5: who resolves the name'
sudo ip netns exec $cl tcpdump -i c0 -U --immediate-mode -w "$d/rw/socks.pcap" tcp port 1080 >/dev/null 2>&1 &
sleep 1
$C curl -s -m 5 -o /dev/null -w '  socks5  (the client resolves) -> exit %{exitcode} %{errormsg}\n' --socks5 192.0.2.1:1080 http://www.site.test/
$C curl -s -m 5 -o /dev/null -w '  socks5h (the proxy resolves)  -> exit %{exitcode}\n' --socks5-hostname 192.0.2.1:1080 http://www.site.test/
echo "  $(res)"
sleep 0.5; sudo pkill -f "tcpdump -i c0 -U --immediate-mode -w $d/rw/socks.pcap"; sleep 0.5
tshark -r "$d/rw/socks.pcap" -Y socks -T fields -e tcp.srcport -e _ws.col.info 2>/dev/null | sed 's/^/  tshark: /'
echo '--- 5. reverse proxy: TLS ends at nginx, the server gets plain HTTP'
sudo ip netns exec $out curl -s -m 5 --cacert "$d/ca.crt" --resolve www.shop.test:443:203.0.113.1 https://www.shop.test/ | sed 's/^/  outsider got: /'
echo "  $(res)"
echo '--- 6. the forward proxy is not open to everyone'
sudo ip netns exec $out curl -s -m 5 -o /dev/null -w '  outsider via http://203.0.113.1:8888 -> HTTP %{http_code}\n' -x http://203.0.113.1:8888 http://www.site.test/
sudo ip netns exec $out curl -s -m 5 -o /dev/null -w '  outsider via socks5h://203.0.113.1:1080 -> exit %{exitcode} %{errormsg}\n' --socks5-hostname 203.0.113.1:1080 http://www.site.test/
echo '--- cleanup'
cleanup; trap - EXIT
ip netns list | grep -cE "^hbh-(cl|px|sv|out)"
```

Вот что получилось на нашем сервере (tinyproxy 1.11.1, microsocks 1.0.3, nginx 1.24.0, curl 8.5.0):
```
--- 1. the client cannot reach the server directly
  curl http://198.51.100.10/ -> exit 7 Failed to connect to 198.51.100.10 port 80 after 0 ms: Couldn't connect to server
--- 2. forward HTTP proxy
  > GET http://www.site.test/ HTTP/1.1
  > Host: www.site.test
  < HTTP/1.0 200 OK
  < Via: 1.1 px (tinyproxy/1.11.1)
  server saw: peer=198.51.100.1 Via=1.1 px (tinyproxy/1.11.1) X-Forwarded-For=None X-Forwarded-Proto=None
--- 3. HTTPS through the proxy: CONNECT
  > CONNECT www.site.test:443 HTTP/1.1
  < HTTP/1.0 200 Connection established
  * SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / X25519 / id-ecPublicKey
  *  subject: CN=www.site.test
  < HTTP/1.0 200 ok
  CONNECT to port 22 -> exit 56, proxy answered 403
  proxy log, request: GET http://www.site.test/ HTTP/1.1
  proxy log, request: CONNECT www.site.test:443 HTTP/1.1
  proxy log, request: CONNECT www.site.test:22 HTTP/1.1
--- 4. SOCKS5: who resolves the name
  socks5  (the client resolves) -> exit 97 Could not resolve host: www.site.test
  socks5h (the proxy resolves)  -> exit 0
  server saw: peer=198.51.100.1 Via=None X-Forwarded-For=None X-Forwarded-Proto=None
  tshark: 38356	Version: 5 Connect to server request
  tshark: 1080	Version: 5 Connect to server response
  tshark: 38370	Version: 5 Connect to server request
  tshark: 1080	Version: 5 Connect to server response
  tshark: 38370	Version: 5 Command Request - Connect
  tshark: 1080	Version: 5 Command Response - Connect
  tshark: 38370	GET / HTTP/1.1 
  tshark: 1080	HTTP/1.0 200 OK  [TCP segment of a reassembled PDU]
  tshark: 1080	HTTP/1.0 200 OK 
--- 5. reverse proxy: TLS ends at nginx, the server gets plain HTTP
  outsider got: hello from the site
  server saw: peer=198.51.100.1 Via=None X-Forwarded-For=203.0.113.5 X-Forwarded-Proto=https
--- 6. the forward proxy is not open to everyone
  outsider via http://203.0.113.1:8888 -> HTTP 403
  outsider via socks5h://203.0.113.1:1080 -> exit 7 Failed to connect to 203.0.113.1 port 1080 after 0 ms: Couldn't connect to server
--- cleanup
0
```

Разберём.

**Шаг 1: напрямую нельзя.** У клиента нет маршрута к `198.51.100.10`, и curl не смог соединиться (код 7). Так устроены сети, где выход наружу есть только через прокси.

**Шаг 2: HTTP-прокси.** В подробном выводе curl видно, что строка запроса содержит полный адрес `GET http://www.site.test/` - так прокси узнаёт, куда идти. В ответе прокси добавил `Via: 1.1 px (tinyproxy/1.11.1)`: версию протокола и имя посредника. Сервер увидел соединение с адреса прокси `198.51.100.1`, а не клиента, и тот же заголовок Via. Строка `HTTP/1.0 200 OK` - это ответ нашего сервера на Python (он по умолчанию отвечает по HTTP/1.0); tinyproxy переслал её без изменений, а запрос серверу отправил с той версией, что прислал клиент. Поэтому и в Via стоит `1.1` - версия запроса клиента.

**Шаг 3: CONNECT.** Для HTTPS curl сначала отправил прокси `CONNECT www.site.test:443`, получил `200 Connection established` и уже через этот туннель провёл рукопожатие TLS 1.3 с сервером: сертификат `www.site.test` прислал сам сервер, прокси его не подменял. Последняя строка `HTTP/1.0 200 ok` - ответ `openssl s_server` внутри TLS, а не прокси. Попытка открыть туннель на порт 22 получила от прокси `403`, и curl завершился с кодом 56 - так curl сообщает, что прокси отказал в туннеле (CONNECT tunnel failed, response 403): tinyproxy пускает CONNECT только на порты из списка `ConnectPort`. Журнал прокси (он принадлежит пользователю nobody, поэтому читаем его через sudo) показывает разницу: для HTTP он записал запрос с полным адресом, а для HTTPS - только строки CONNECT с именем и портом. Содержимое туннеля ему недоступно.

**Шаг 4: SOCKS5 и разрешение имён.** С `--socks5` curl попытался сам узнать адрес `www.site.test` и не смог (код 97 - ошибка рукопожатия с прокси, а в тексте причина: имя не разрешилось), потому что это имя знает только прокси. С `--socks5-hostname` curl передал имя прокси, тот сам нашёл адрес, и запрос прошёл. Сервер снова увидел адрес прокси, а заголовка Via нет: SOCKS не понимает HTTP и ничего в него не добавляет. tshark разобрал двоичный разговор - и это значит, что любой на пути видит его так же. Метка `Connect to server request` у Wireshark означает приветствие с выбором способа аутентификации, а не команду CONNECT. В первом соединении клиент только поздоровался, после чего curl сам оборвал попытку, во втором поздоровался, отправил команду CONNECT (`Command Request - Connect`), и дальше по тому же соединению пошёл обычный HTTP.

**Шаг 5: обратный прокси.** Посторонний обратился по HTTPS к `www.shop.test` на адрес прокси и получил страницу сервера. Сертификат `www.shop.test` предъявил nginx, он же расшифровал запрос и передал его серверу по открытому HTTP. Сервер увидел соединение с адреса прокси, но узнал настоящего клиента из `X-Forwarded-For=203.0.113.5`, а то, что клиент пришёл по HTTPS, - из `X-Forwarded-Proto=https`. Заголовка Via нет (`Via=None`): nginx его не добавляет.

**Шаг 6: прокси не для всех.** Посторонний попробовал воспользоваться прямым HTTP-прокси через внешний адрес и получил `403`: tinyproxy принимает запросы только из `192.0.2.0/24` (директива `Allow`). К SOCKS-прокси он даже не смог подключиться (код 7): microsocks слушает только внутренний адрес. Это две простые меры против открытого прокси: ограничить, кого обслуживать, и не слушать там, где не нужно. Но привязка к адресу только снижает риск: Linux примет пакет на внутренний адрес и с внешнего интерфейса, если его туда смогут направить, поэтому настоящую границу ставит файервол.

В конце `0`: все пространства имён удалены.

## Безопасность: открытые прокси

Принцип: **прокси действует от своего адреса, но по чужому поручению**. Если он обслуживает кого угодно из интернета, то любой может отправлять трафик от вашего имени: рассылать спам, перебирать пароли, обходить ограничения сайтов. Жалобы, блокировки и чёрные списки достанутся адресу прокси, то есть вам. Открытые прокси постоянно ищут автоматическими сканерами, поэтому найдут и такой, о котором никто не знает. Ещё хуже, если прокси видит внутреннюю сеть: тогда через него можно обратиться к внутренним сервисам, недоступным снаружи.

Как защищаться:

- **ограничить, кого обслуживать**: список разрешённых адресов клиентов (как `Allow` в tinyproxy) и, где возможно, аутентификация (логин и пароль в SOCKS5, Proxy-Authorization в HTTP; Олифер называет аутентификацию обычной функцией прокси);
- **слушать только на нужном адресе** (внутреннем интерфейсе), а не на всех; закрыть порт прокси файерволом снаружи (уроки 51-54);
- **ограничить, куда можно ходить**: CONNECT только на порт 443 (это закрывает другие службы, но не протокол внутри туннеля), запретить обращения к внутренним адресам, `127.0.0.1` и служебным сетям, если они не нужны клиентам;
- **помнить, что SOCKS5 и HTTP-прокси сами не шифруют**: пароль и открытые данные между клиентом и прокси видны на пути, поэтому такой прокси уместен во внутренней сети; через интернет - только внутри TLS (HTTPS-прокси) или VPN;
- **вести журналы** и следить за объёмом трафика: внезапный рост - признак того, что прокси нашли посторонние;
- **для обратного прокси**: доверять в X-Forwarded-For только адресу, который дописал свой прокси, а бэкенд закрыть файерволом так, чтобы к нему можно было обратиться только через прокси; иначе защиту в обход прокси можно просто миновать;
- **не ставить прокси "на время"** и не забывать о нём: прокси - это служба, открытая наружу, и её нужно обновлять как любую другую.

## Итог

- Прокси действует от чужого имени: прямой - от имени клиента, обратный - от имени сервера.
- HTTP-прокси получает полный адрес в строке запроса, видит и может менять всё содержимое открытого HTTP и добавляет заголовок Via.
- HTTPS проходит через прокси методом CONNECT: прокси строит туннель и видит имя, порт, открытый ClientHello и объёмы, но не содержимое; TLS идёт между клиентом и сервером.
- SOCKS5 - прокси сеансового уровня для любых TCP-соединений (и UDP); важно, кто разрешает имя: `socks5h` отдаёт это прокси. Сами протоколы SOCKS5 и HTTP-прокси не шифруют.
- Обратный прокси завершает TLS, балансирует, кеширует и прячет бэкенд; адрес клиента передаёт в X-Forwarded-For или Forwarded.
- Открытый прокси работает на чужих от вашего имени: ограничивать клиентов, адреса прослушивания и назначения, вести журналы.
- В следующем уроке сравним прокси с туннелями, которые передают не соединения, а целые IP-пакеты.

## Что почитать

- Олифер, "Компьютерные сети", гл. 28, раздел "Прокси-серверы", с. 877-880 (прокси-серверы, прикладной и сеансовый уровень, проксификация); с. 874 (прокси и сокрытие адреса клиента), с. 896 (прокси в DMZ).
- Таненбаум, "Компьютерные сети", разд. 7.5.2, с. 788-792 (серверные фермы и веб-прокси); с. 734-735 (обратный прокси); с. 742 (метод CONNECT); с. 843-844 (облачные прокси против DDoS).
- RFC 9110, разд. 7.6.3 (Via) и 9.3.6 (CONNECT); RFC 9112, разд. 3.2.2 (absolute-form); RFC 1928 (SOCKS5); RFC 1929 (логин и пароль в SOCKS5); RFC 7239 (заголовок Forwarded).
- `man 5 tinyproxy.conf`; README microsocks (`/usr/share/doc/microsocks/README.md`); документация nginx, модуль ngx_http_proxy_module.
