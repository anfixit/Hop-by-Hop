# Урок 105. Итоговый проект: проектируем инфраструктуру с нуля

Это последний урок курса. В нём мы не узнаём ничего нового, а собираем всё вместе на небольшой, но настоящей задаче: сайт на своём сервере, вход на сервер для администратора и домашняя сеть, из которой этим пользуются. Важнее самого результата - порядок работы: **требования - модель угроз - проект - приёмочные проверки - сопровождение**. Так проектируют и большие системы, а принцип "сверху вниз" из урока 104 (Олифер, с. 817-818) для одного сервера сводится к тому же: сначала решить, что нужно и что важно защищать, потом выбирать средства.

## Шаг 1. Требования

Задача: у человека есть арендованный сервер (VPS) с адресом `203.0.113.10` и имя `www.site.example`; на сервере работает его небольшое веб-приложение. Дома - роутер и компьютер. Требования записывают так, чтобы каждое можно было **проверить** - не "сайт должен быть безопасным", а конкретно:

Что должно работать:

- **R1.** Сайт открывается по HTTPS с домашнего компьютера (и из любого места).
- **R2.** Приложение знает настоящий адрес клиента (для журналов и ограничений), хотя само стоит за веб-сервером.
- **R3.** Кто пришёл по `http://`, получает переадресацию на `https://`.
- **R9.** С домашнего компьютера открывается панель управления роутером.

Чего быть не должно:

- **R4.** Старых версий TLS: только TLS 1.3. Версии 1.0 и 1.1 запрещены везде (урок 77), а TLS 1.2 по современным рекомендациям (RFC 9325) допустим, но мы отключаем и его - это строже минимума.
- **R5.** Возможности тихо увести браузер на HTTP: сайт присылает заголовок HSTS (уроки 75, 82). Он защищает с момента, когда браузер получил его по HTTPS; запросы до этого закрывает прежде всего список предзагрузки HSTS (урок 82; для него в заголовке нужны `includeSubDomains`, `preload` и `max-age` не меньше года, и отдавать такой заголовок должен корневой домен).
- **R6, R7.** Лишних открытых портов на сервере: снаружи открыты только 22, 80 и 443, а порт приложения и, например, порт базы данных - нет.
- **R8.** Входа на сервер по паролю: SSH только по ключам (урок 104).
- **R10, R11.** Доступа из интернета к панели роутера и к домашним компьютерам - даже если пакет на частный адрес дойдёт до роутера: частный адрес сам по себе не защита (уроки 23, 56).

Требования "чего быть не должно" так же важны, как функции, и проверяются так же. У требований есть цена: из-за R4 старые клиенты, которые не умеют TLS 1.3, сайт не откроют - это осознанный компромисс (урок 104).

## Шаг 2. Модель угроз

Коротко, по вопросам урока 104. **Активы**: само приложение и его данные, ключи (SSH, TLS), доступность сайта, сервер как ресурс, домашние устройства. **Нарушители и угрозы**: сканеры интернета, которые перебирают пароли SSH и ищут открытые панели и базы; посредник в чужой сети Wi-Fi, который пытается подменить HTTP; отдельно - свои ошибки: "временно" открытый порт или включённый пароль. **Поверхность атаки**: открытые порты сервера, веб-сервер и само приложение (запросы через nginx доходят до него), SSH, панель роутера. **Что будет, если**: утечка ключа SSH - полный контроль над сервером; взлом панели роутера - перехват всего домашнего трафика; уязвимость в приложении - его данные. **Меры** - требования шага 1: почти каждое закрывает одну из этих дверей.

## Шаг 3. Проект

Каждое требование превращается в решение:

- **Адреса.** Домашняя сеть - частные адреса `192.168.1.0/24` (урок 23), роутер выходит в интернет с адреса `192.0.2.2` и подменяет адреса компьютеров своим - NAT (уроки 56-57). Имя `www.site.example` указывает на `203.0.113.10` (запись A, урок 63).
- **Сервер: слои.** Приложение слушает только `127.0.0.1:8080` - снаружи до него не достучаться даже без файервола (урок 46). Перед ним - **обратный прокси** nginx (урок 84): на порту 80 он отвечает переадресацией `301` на `https://www.site.example` (имя задано в настройке, а не взято из присланного клиентом заголовка `Host`), на 443 принимает только TLS 1.3, присылает `Strict-Transport-Security` и передаёт запрос приложению, добавив заголовок `X-Real-IP` с адресом клиента (R2). Приложение может верить этому заголовку по двум причинам: nginx ставит его сам, заменяя присланный клиентом, а подключиться к приложению можно только с самого сервера. Если бы клиент мог достучаться до приложения напрямую или nginx пропускал его заголовок, адрес подделать было бы легко (урок 84).
- **Сертификат.** Выдан на имя `www.site.example` (уроки 73, 82). В опыте его подписывает учебный центр сертификации; в жизни - общедоступный, обычно автоматически по протоколу ACME (RFC 8555).
- **SSH.** Только ключи, без входа root, мало попыток (урок 104).
- **Файервол сервера.** Политика `drop` для входящих; разрешены ответы на свои соединения, порты 22, 80, 443, ping с ограничением частоты и служебные сообщения ICMPv6 для поиска соседей и MLD (уроки 31, 104).
- **Домашний роутер.** Входящие к самому роутеру - только из LAN (там панель); пересылка - только новые соединения из LAN наружу и ответы на них; NAT наружу (уроки 55-57; в OpenWrt похожее делает firewall4 зонами `lan` и `wan`, урок 100).

И для каждого требования - **приёмочная проверка**: команда, которая смотрит на систему так, как её увидит пользователь или нарушитель, - снаружи, а не по файлам настроек. Настройки говорят, что задумано, а проверка - что получилось: в уроке 98 правило в INPUT, какое ставит ufw, не закрыло порт, опубликованный Docker.

![Проект: требования, решения и проверки](img/project.png)

## Как это увидеть в Linux

Соберём проект в пяти пространствах имён: **домашний компьютер** `192.168.1.10`, **домашний роутер** (LAN `192.168.1.1`, WAN `192.0.2.2`, nftables с NAT и "панелью" на порту 80), **интернет** - маршрутизатор, к которому подключены роутер, **сервер** `203.0.113.10` и **посторонний** `198.51.100.66` - узел где-то в интернете, глазами которого мы смотрим на систему снаружи. Маршрутизатор "интернета" при этом знает путь в домашнюю сеть `192.168.1.0/24` через роутер - так может поступить провайдер или другой узел в одном сегменте с WAN роутера; иначе R11 проходил бы и без файервола, просто из-за отсутствия маршрута, и ничего бы не проверял. Имя `www.site.example` компьютер и посторонний находят через свой файл `hosts`: файлы из `/etc/netns/<имя>/` команда `ip netns exec` подставляет вместо одноимённых файлов в `/etc` (`man ip-netns`).

Функция `req` - это приёмка: у каждого требования есть проверка и ожидаемый ответ, а результат - `PASS` или `FAIL`. На сервере, кроме приложения и nginx, мы оставили "забытую" службу на `0.0.0.0:3306` - как будто базу открыли для отладки: её закрывает только файервол, и R7 проверяет именно его. Сначала проверим всё (этап 1 опыта), потом изменим одну настройку, как это бывает в жизни, и прогоним те же проверки ещё раз. Нужны Linux (подойдёт WSL2), права sudo, curl, openssl, python3, nginx, nftables, openssh-server, openssh-client и netcat (пакеты nginx и openssh-server после установки сами запускают свои службы; если они не нужны - `sudo systemctl disable --now nginx` и `sudo systemctl disable --now ssh.socket ssh.service`, но не на машине, куда ты сам заходишь по SSH); всё создаётся в пространствах имён и удаляется в конце.

Создай файл `capstone.sh` и запусти `bash capstone.sh`:
```
set -u
for c in curl openssl python3 nginx nft ssh nc; do
  command -v "$c" >/dev/null || [ -x "/usr/sbin/$c" ] || { echo "нужны curl, openssl, python3, nginx, nftables, openssh-client и netcat: sudo apt install curl openssl python3 nginx nftables openssh-client netcat-openbsd"; exit 1; }
done
[ -x /usr/sbin/sshd ] || { echo "нужен openssh-server (sudo apt install openssh-server)"; exit 1; }
NGINX=$(command -v nginx || echo /usr/sbin/nginx)
p=hbh-zp; r=hbh-zr; i=hbh-zi; v=hbh-zv; o=hbh-zo
all="$p $r $i $v $o"
d=$(mktemp -d); chmod 755 "$d"
cleanup() { for n in $all; do sudo ip netns pids $n 2>/dev/null | xargs -r sudo kill; done; sleep 0.5
  for n in $all; do sudo ip netns del $n 2>/dev/null; sudo rm -rf /etc/netns/$n; done; sudo rmdir /etc/netns 2>/dev/null; sudo rm -rf "$d"; }
trap cleanup EXIT
for n in $all; do sudo ip netns del $n 2>/dev/null; sudo ip netns add $n; sudo ip -n $n link set lo up; done
link() { sudo ip link add $2 netns $1 type veth peer name $4 netns $3; sudo ip -n $1 link set $2 up; sudo ip -n $3 link set $4 up; }
# --- сеть: дом (компьютер и роутер с NAT) - "интернет" (маршрутизатор) - VPS с сайтом и посторонний
link $p e0 $r lan; link $r wan $i a0; link $i b0 $v e0; link $i c0 $o e0
sudo ip -n $p addr add 192.168.1.10/24 dev e0; sudo ip -n $p route add default via 192.168.1.1
sudo ip -n $r addr add 192.168.1.1/24 dev lan; sudo ip -n $r addr add 192.0.2.2/30 dev wan; sudo ip -n $r route add default via 192.0.2.1
sudo ip -n $i addr add 192.0.2.1/30 dev a0; sudo ip -n $i addr add 203.0.113.1/24 dev b0; sudo ip -n $i addr add 198.51.100.1/24 dev c0
sudo ip -n $v addr add 203.0.113.10/24 dev e0; sudo ip -n $v route add default via 203.0.113.1
sudo ip -n $o addr add 198.51.100.66/24 dev e0; sudo ip -n $o route add default via 198.51.100.1
for n in $r $i; do sudo ip netns exec $n sysctl -qw net.ipv4.ip_forward=1; done
# провайдер (сосед по WAN) знает маршрут в домашнюю сеть: пакет на частный адрес дойдёт до роутера, и защищать будет только его файервол
sudo ip -n $i route add 192.168.1.0/24 via 192.0.2.2
for n in $p $o; do sudo mkdir -p /etc/netns/$n; echo "203.0.113.10 www.site.example" | sudo tee /etc/netns/$n/hosts >/dev/null; done
# --- домашний роутер: NAT наружу, внутрь - только ответы; панель управления - только из LAN (уроки 55-57, 100)
sudo ip netns exec $r nft -f - <<'EOF'
table inet home {
  chain input {
    type filter hook input priority 0; policy drop;
    iif lo accept
    ct state established,related accept
    iifname "lan" accept
  }
  chain forward {
    type filter hook forward priority 0; policy drop;
    ct state established,related accept
    iifname "lan" oifname "wan" accept
  }
  chain post {
    type nat hook postrouting priority srcnat;
    oifname "wan" masquerade
  }
}
EOF
mkdir -m 755 "$d/panel"; echo "router panel" > "$d/panel/index.html"
(cd "$d/panel"; sudo ip netns exec $r python3 -m http.server 80 --bind 0.0.0.0 >/dev/null 2>&1 &)   # "панель" слушает все адреса
# --- VPS: приложение только на 127.0.0.1, перед ним nginx с TLS 1.3 и переадресацией с http (уроки 84, 79)
cat > "$d/app.py" <<'PYEND'
import http.server
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        b = ("app: hello, client %s\n" % self.headers.get("X-Real-IP", "?")).encode()
        self.send_response(200); self.send_header("Content-Length", str(len(b))); self.end_headers(); self.wfile.write(b)
    def log_message(self, *a): pass
class S(http.server.ThreadingHTTPServer):
    def server_bind(self): self.socket.bind(self.server_address)   # без поиска имени в DNS
S(("127.0.0.1", 8080), H).serve_forever()
PYEND
(sudo ip netns exec $v python3 "$d/app.py" >/dev/null 2>&1 &)
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -days 1 -subj "/CN=Lab CA" \
  -addext "basicConstraints=critical,CA:TRUE" -keyout "$d/ca.key" -out "$d/ca.crt" 2>/dev/null
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -subj "/CN=www.site.example" -keyout "$d/s.key" -out "$d/s.csr" 2>/dev/null
printf 'subjectAltName=DNS:www.site.example\n' > "$d/s.cnf"
openssl x509 -req -in "$d/s.csr" -CA "$d/ca.crt" -CAkey "$d/ca.key" -CAcreateserial -days 1 -extfile "$d/s.cnf" -out "$d/s.crt" 2>/dev/null
mkdir -p "$d/ng"
cat > "$d/ng/nginx.conf" <<EOF
user $(id -un) $(id -gn); pid $d/ng/nginx.pid; error_log $d/ng/error.log; events {}
http { access_log off; client_body_temp_path $d/ng; proxy_temp_path $d/ng;
  server { listen 203.0.113.10:80; return 301 https://www.site.example\$request_uri; }
  server { listen 203.0.113.10:443 ssl; server_name www.site.example;
    ssl_certificate $d/s.crt; ssl_certificate_key $d/s.key; ssl_protocols TLSv1.3;
    add_header Strict-Transport-Security "max-age=31536000" always;
    location / { proxy_pass http://127.0.0.1:8080; proxy_set_header X-Real-IP \$remote_addr; } } }
EOF
sudo ip netns exec $v $NGINX -p "$d/ng" -c "$d/ng/nginx.conf"
# SSH: только ключи (урок 104)
sudo install -d -m 755 /run/sshd
ssh-keygen -q -t ed25519 -N '' -f "$d/hostkey"
printf 'Port 22\nHostKey %s\nPidFile %s\nUsePAM yes\nKbdInteractiveAuthentication no\nPasswordAuthentication no\nPermitRootLogin no\nMaxAuthTries 3\n' "$d/hostkey" "$d/sshd.pid" > "$d/sshd_config"
sudo ip netns exec $v /usr/sbin/sshd -f "$d/sshd_config"
# "забытая" служба на всех адресах (например, база, открытая для отладки): закрыть её может только файервол
mkdir -m 755 "$d/empty"; (cd "$d/empty"; sudo ip netns exec $v python3 -m http.server 3306 --bind 0.0.0.0 >/dev/null 2>&1 &)
# файервол VPS: по умолчанию запрещено, открыты 22, 80, 443 (урок 104)
sudo ip netns exec $v nft -f - <<'EOF'
table inet vps {
  chain input {
    type filter hook input priority 0; policy drop;
    iif lo accept
    ct state established,related accept
    icmp type echo-request limit rate 5/second accept
    icmpv6 type echo-request limit rate 5/second accept
    icmpv6 type { nd-neighbor-solicit, nd-neighbor-advert, nd-router-advert, mld-listener-query } accept
    tcp dport { 22, 80, 443 } accept
  }
}
EOF
sleep 2
# --- приёмка: каждое требование - проверка с результатом; all - печатать все строки, иначе только FAIL
req() { n=$((n + 1)); if [ "$2" = "$3" ]; then ok=$((ok + 1)); res=PASS; else res=FAIL; fi
  [ $res = FAIL ] || [ $show = all ] && printf '  R%-2s %-4s %-56s got: %s\n' $n $res "$1" "$2"; true; }
pcx() { sudo ip netns exec $p "$@"; }
out() { sudo ip netns exec $o "$@"; }
port() { out nc -z -w 2 203.0.113.10 $1 2>/dev/null && echo open || echo closed; }
tests() { show=$1; n=0; ok=0
  req "home pc opens https://www.site.example" "$(pcx curl -s --cacert "$d/ca.crt" -o /dev/null -w '%{http_code}' https://www.site.example/)" 200
  req "the app sees the client's public address" "$(pcx curl -s --cacert "$d/ca.crt" https://www.site.example/ | grep -o 'client [0-9.]*' | cut -d' ' -f2)" 192.0.2.2
  req "http:// is redirected to https://" "$(out curl -s -o /dev/null -w '%{http_code} %{redirect_url}' http://www.site.example/)" "301 https://www.site.example/"
  req "TLS 1.2 is refused: curl exit code 35 (TLS error)" "$(out curl -s --cacert "$d/ca.crt" --tls-max 1.2 -o /dev/null https://www.site.example/; echo $?)" 35
  req "HSTS header is sent, max-age > 0" "$(out curl -s -D - -o /dev/null --cacert "$d/ca.crt" https://www.site.example/ | grep -ciE '^strict-transport-security: max-age=[1-9]')" 1
  req "from outside: ports 22, 80, 443 open" "$(port 22) $(port 80) $(port 443)" "open open open"
  req "from outside: app port 8080 and forgotten 3306 closed" "$(port 8080) $(port 3306)" "closed closed"
  req "SSH offers only keys" "$(out ssh -o BatchMode=yes -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o ConnectTimeout=3 admin@203.0.113.10 true 2>&1 | grep -oE 'Permission denied \([^)]*\)' | grep -oE '\(.*\)')" "(publickey)"
  req "the home pc reaches the router's panel" "$(pcx curl -s -m 3 http://192.168.1.1/)" "router panel"
  req "router's panel from outside, WAN and LAN addr: exit 28" "$(out curl -s -m 3 -o /dev/null http://192.0.2.2/; echo $?) $(out curl -s -m 3 -o /dev/null http://192.168.1.1/; echo $?)" "28 28"
  req "the outsider cannot reach the home pc (route exists)" "$(out ping -c1 -W1 192.168.1.10 >/dev/null 2>&1 && echo reachable || echo unreachable)" unreachable
  echo "  result: $ok of $n requirements passed"; }
sshd_restart() { sudo kill "$(sudo cat "$d/sshd.pid")"; sleep 1; sudo ip netns exec $v /usr/sbin/sshd -f "$d/sshd_config"; sleep 1; }
echo '--- 1. acceptance tests'
echo "  listening on the server: $(sudo ip netns exec $v ss -Htln | awk '{print $4}' | sort -u | tr '\n' ' ')"
echo "  the internet's route to the home pc: $(sudo ip -n $i route get 192.168.1.10 | grep -oE 'via [0-9.]+')"
tests all
echo '--- 2. a change: passwords "temporarily" allowed in sshd for a colleague; the same tests again'
sed -i 's/^PasswordAuthentication no/PasswordAuthentication yes/' "$d/sshd_config"; sshd_restart
tests fail
echo '--- 3. the change reverted'
sed -i 's/^PasswordAuthentication yes/PasswordAuthentication no/' "$d/sshd_config"; sshd_restart
tests fail
echo '--- cleanup'
sudo ip netns exec $v $NGINX -p "$d/ng" -c "$d/ng/nginx.conf" -s stop 2>/dev/null   # nginx пишет о сигнале в stderr
cleanup; trap - EXIT
ip netns list | grep -cE "^hbh-z[privo]( |$)" || true
```

Вот что получилось на нашем сервере (Ubuntu 24.04, curl 8.5.0, nginx 1.24, OpenSSH 9.6):
```
--- 1. acceptance tests
  listening on the server: 0.0.0.0:22 0.0.0.0:3306 127.0.0.1:8080 203.0.113.10:443 203.0.113.10:80 [::]:22 
  the internet's route to the home pc: via 192.0.2.2
  R1  PASS home pc opens https://www.site.example                   got: 200
  R2  PASS the app sees the client's public address                 got: 192.0.2.2
  R3  PASS http:// is redirected to https://                        got: 301 https://www.site.example/
  R4  PASS TLS 1.2 is refused: curl exit code 35 (TLS error)        got: 35
  R5  PASS HSTS header is sent, max-age > 0                         got: 1
  R6  PASS from outside: ports 22, 80, 443 open                     got: open open open
  R7  PASS from outside: app port 8080 and forgotten 3306 closed    got: closed closed
  R8  PASS SSH offers only keys                                     got: (publickey)
  R9  PASS the home pc reaches the router's panel                   got: router panel
  R10 PASS router's panel from outside, WAN and LAN addr: exit 28   got: 28 28
  R11 PASS the outsider cannot reach the home pc (route exists)     got: unreachable
  result: 11 of 11 requirements passed
--- 2. a change: passwords "temporarily" allowed in sshd for a colleague; the same tests again
  R8  FAIL SSH offers only keys                                     got: (publickey,password)
  result: 10 of 11 requirements passed
--- 3. the change reverted
  result: 11 of 11 requirements passed
--- cleanup
0
```

Разберём.

**Этап 1: приёмка.** Первые строки показывают, что слушает сервер (приложение - только на `127.0.0.1:8080`, nginx - на внешнем адресе, "забытая" служба - на всех адресах) и что у "интернета" есть маршрут к домашнему компьютеру через роутер. Все 11 требований выполнены. Несколько строк стоит разобрать:

- **R2**: приложение видит не `192.168.1.10`, а `192.0.2.2` - адрес домашнего роутера после NAT; это и есть "настоящий" адрес клиента для сервера. Само соединение к приложению приходит от nginx с `127.0.0.1`, адрес клиента приносит заголовок;
- **R4**: curl с `--tls-max 1.2` завершился с кодом 35 - ошибка TLS: сервер ответил предупреждением `protocol_version`, потому что умеет только TLS 1.3. Проверяем именно код: так другой сбой (нет соединения, нет имени) не сойдёт за выполненное требование;
- **R5**: заголовок смотрим в ответе на обычный запрос GET и проверяем, что `max-age` больше нуля: `max-age=0` выключает HSTS;
- **R6, R7**: порт 3306 слушает "забытая" служба на всех адресах, и снаружи он закрыт только благодаря файерволу. Порт 8080 закрыт двумя рубежами: приложение слушает только `127.0.0.1`, и файервол этот порт не пропускает - эшелонированная защита в малом (урок 104). Проверка выборочная - пять портов TCP по IPv4. Полнее - сканировать снаружи все порты своего адреса по TCP, IPv4 и IPv6 (например, `nmap`; сканировать можно только свои адреса или с разрешения владельца; о сканировании портов - урок 34) и смотреть на самом сервере `ss -tuln`: при политике `drop` внешнее сканирование UDP не отличит закрытый порт от отброшенного;
- **R10**: код 28 - curl три секунды не получил никакого ответа: правило роутера для входящих молча отбросило запрос постороннего - и на адрес WAN, и на адрес LAN `192.168.1.1`, до которого посторонний тоже может дотянуться по маршруту; панель слушает все адреса, и закрывает её только файервол;
- **R11**: маршрут в домашнюю сеть у "интернета" есть, пакет постороннего дошёл до роутера - и его отбросила пересылка: она разрешает новые соединения только из LAN. Частный адрес и NAT сами по себе защитой не являются (уроки 23, 56) - закрывает именно файервол.

**Этап 2: изменение.** Администратор "временно" включил вход по паролю - например, для коллеги без ключа. Сайт работает, ничего не сломалось, и без проверок этого никто бы не заметил. Те же проверки сразу показали `FAIL` у R8: сервер стал предлагать `password`, и пароли можно перебирать.

**Этап 3: откат.** Настройку вернули - снова 11 из 11. Проверки, которые легко запустить, становятся проверками после каждого изменения, а не только при сдаче проекта.

В конце `0`: все пространства имён удалены.

## Безопасность: проект живёт после сдачи

Принцип: **требования безопасности проверяют так же, как функции, - снаружи, регулярно и после каждого изменения**. Защита - непрерывный процесс (урок 104): сервер меняется, программы обновляются, люди ошибаются.

Как поддерживать:

- **автоматизировать приёмку**: запускать проверки по расписанию и после каждого изменения, причём часть - извне, с другого сервера или из другой сети: только так видно то, что видит нарушитель; сканировать при этом можно только свои адреса или с разрешения владельца (о сканировании портов - урок 34);
- **обновлять**: систему, nginx, OpenSSH, прошивку роутера - вместе с проверкой после обновления (урок 104);
- **хранить настройки как код**: файлы настроек и проверки - в репозитории, с историей изменений; секреты (ключи, пароли) - отдельно, не в репозитории;
- **смотреть журналы**: попытки входа, ошибки, необычные запросы; приложение пишет в журнал настоящий адрес клиента благодаря R2;
- **резервные копии** данных и настроек - проверенные восстановлением и хранящиеся отдельно от сервера;
- **пересматривать модель угроз** при каждом заметном изменении: новая служба, новый пользователь, новый способ доступа - и добавлять для них требования и проверки.

## Итог

- Порядок работы: требования - модель угроз - проект - приёмочные проверки - сопровождение.
- Хорошее требование проверяемо; требования "чего быть не должно" так же важны, как функции.
- Проект собирается из пройденного: частные адреса и NAT, файервол с политикой `drop`, служба только на `127.0.0.1` за обратным прокси, TLS 1.3, HSTS, SSH по ключам.
- Проверка смотрит снаружи, как пользователь или нарушитель, а не по файлам настроек, и запускается после каждого изменения: в опыте она сразу поймала "временно" включённый пароль.
- Частный адрес и NAT - не защита: домашнюю сеть закрывает файервол роутера, и проверять это нужно так, чтобы пакет до него действительно доходил.

## Что дальше

Курс прошёл путь от битов и кадров Ethernet через IP, маршрутизацию, TCP, DNS, файерволы и NAT к криптографии, TLS, прокси и реальной инфраструктуре. Дальше полезно:

- читать первоисточники: RFC по протоколам, которыми пользуешься, и документацию своих программ - многие уроки курса опирались именно на них;
- возвращаться к книгам курса - Олифер, Таненбаум, Ристич - за подробностями, которые в уроки не поместились;
- собирать свои стенды в пространствах имён и контейнерах, как в опытах курса, и смотреть на трафик tcpdump и Wireshark: это самый быстрый способ понять, как работает сеть на самом деле.

## Что почитать

- Олифер, гл. 26: "Принципы защиты информационной системы" (с. 817-822).
- RFC 6797 (HSTS), RFC 8446 (TLS 1.3), RFC 8555 (ACME).
- Документация nginx (`ngx_http_proxy_module`, `ngx_http_ssl_module`), `man sshd_config`, `man nft`, `man ip-netns`.
