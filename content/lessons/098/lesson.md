# Урок 98. Сети Docker: bridge, публикация портов, правила netfilter от Docker

Многие серверы - и наш бот тоже - запускают программы в контейнерах Docker. У контейнера своё сетевое пространство имён (урок 49), а Docker сам строит вокруг него сеть: мост, виртуальные кабели, трансляцию адресов и правила netfilter (уроки 52-57). Пока всё работает, этого не видно. Но правила Docker живут рядом с правилами файервола и иногда обходят их - и тогда порт, который администратор считает закрытым, открыт всему интернету. В этом уроке - как устроены сети Docker, что происходит при публикации порта и почему файервол вроде ufw этого не замечает. Источник - документация Docker (разделы о сетях и о фильтрации пакетов) и опыт на Docker 29.

## Сеть bridge

По умолчанию контейнер попадает в сеть **bridge**:

- на машине есть мост **docker0** (урок 50) с адресом вроде `172.17.0.1/16` - это шлюз для контейнеров;
- каждый контейнер получает пару **veth**: один конец - `eth0` внутри контейнера с адресом из `172.17.0.0/16`, другой подключён к docker0;
- наружу контейнеры выходят через **маскарадинг** (NAT источника, урок 57): правило `MASQUERADE` в таблице `nat` подменяет адрес контейнера адресом машины; для этого Docker включает пересылку пакетов (`net.ipv4.ip_forward`).

Кроме стандартного моста можно создать **свою сеть** (`docker network create`, тоже типа bridge, со своим мостом `br-...`). Отличия, которые важны на практике: в своей сети контейнеры находят друг друга **по имени** (встроенный DNS Docker), а в стандартной - только по адресу; и контейнеры из разных сетей не видят друг друга напрямую - это изоляция (опубликованные порты через адрес машины им доступны). Есть и другие типы: `host` (контейнер работает прямо в сети машины, без изоляции), `none` (без сети) и другие.

## Публикация порта

Контейнер в мосте снаружи недоступен. Чтобы открыть его службу, порт **публикуют**: `docker run -p 18080:80` - "порт 18080 машины ведёт на порт 80 контейнера". Docker делает это правилами netfilter:

- в таблице `nat`, в своей цепочке `DOCKER` (в неё переходят из `PREROUTING`), - **DNAT** (урок 57): пакет к порту 18080 машины получает новый адрес назначения - адрес контейнера и порт 80;
- в таблице `filter` - разрешение пропустить такой пакет к контейнеру: из `FORWARD` пакеты идут в цепочки `DOCKER-USER` и `DOCKER-FORWARD`, а оттуда (через `DOCKER-BRIDGE`) в `DOCKER`, где для опубликованного порта стоит `ACCEPT`, а последним правилом - `DROP` для всего остального, что идёт к мосту снаружи. А в таблице `raw` для каждого контейнера стоит правило, которое отбрасывает пакеты к его адресу, пришедшие не с его моста, - даже к опубликованному порту: снаружи к контейнеру можно попасть только через адрес машины и DNAT. Поэтому неопубликованные порты закрыты, даже если политика `FORWARD` - `ACCEPT`. (Исправление 28.0 для `127.0.0.1`, о котором ниже, сделано таким же правилом в `raw`.)

Без указания адреса порт публикуется **на всех адресах машины** (`0.0.0.0` и `::`). Тонкость с IPv6: если у сети контейнера нет IPv6 (как у стандартного моста) и не отключён userland-proxy (по умолчанию он включён), часть `::` обслуживает не DNAT, а **docker-proxy** - обычная программа на самой машине, которая принимает соединение и сама передаёт его контейнеру. Такие соединения идут через `INPUT`, а не через `FORWARD`. docker-proxy слушает и `0.0.0.0`, но внешние пакеты IPv4 до него не доходят - их раньше перехватывает DNAT; через него идут подключения с самой машины к `127.0.0.1`. Чтобы служба была доступна только с самой машины, адрес указывают явно: `-p 127.0.0.1:18080:80`. Версии Docker до 28.0 позволяли соседям по локальной сети добраться и до таких портов; в 28.0 это исправлено.

Docker сам включает пересылку пакетов, если она выключена, и в этом случае ставит цепочке `FORWARD` политику `DROP`: так он защищает остальную пересылку машины. Если пересылка уже была включена до него, политику он не трогает.

## Почему файервол не видит опубликованный порт

Ключ - в пути пакета через netfilter (урок 52). Пакет, адресованный **самой машине**, проходит `PREROUTING`, потом `INPUT`. Именно в `INPUT` ставят правила для портов (`ufw allow/deny`) ufw и большинство простых файерволов; свои цепочки для пересылки ufw ставит в `FORWARD`, но после переходов Docker. Но пакет к опубликованному порту ещё в `PREROUTING` получил DNAT: теперь его адрес назначения - контейнер, и машина его **пересылает** - через `FORWARD`, а не `INPUT`. Правила ufw в `INPUT` его просто не видят. Документация Docker говорит об этом прямо: при публикации порта трафик уходит в сторону раньше, чем доходит до цепочек ufw.

Место для своих правил Docker оставляет само: цепочка **`DOCKER-USER`** (её мы уже встречали в уроке 53). Переход в неё стоит в `FORWARD` первым, Docker не заполняет её своими правилами, и правила в ней проверяются раньше правил Docker. Две тонкости. В `DOCKER-USER` пакет приходит уже после DNAT, его порт назначения - 80 (порт контейнера), а не 18080; чтобы сравнить с первоначальным портом назначения (до DNAT), используют модуль **conntrack** (урок 55): `-m conntrack --ctorigdstport 18080`. И в эту цепочку попадает вся пересылка, включая исходящие соединения контейнеров, поэтому правило ограничивают внешним интерфейсом (`-i eth0`).

С Docker 29 появился экспериментальный режим с nftables вместо iptables (`firewall-backend`); в нём цепочки `DOCKER-USER` нет, свои правила пишут в собственную таблицу nftables, а пересылку Docker сам не включает. Мы работаем со стандартным режимом iptables.

![Путь пакета к опубликованному порту](img/docker.png)

## Как это увидеть в Linux

Запустим контейнер nginx с портом 80, опубликованным как 18080, и посмотрим на его сеть и правила. Затем "внешний компьютер" - пространство имён `hbh-dx` с адресом `192.0.2.10`, соединённое с машиной (`192.0.2.1`), - обратится к двум портам машины: 18080 (контейнер) и 18081 (обычная служба на самой машине, python). Поставим правило файервола в `INPUT`, как это делает ufw, - закрыть оба порта для этого интерфейса, - и посмотрим, что закроется. Потом поставим тот же фильтр в `DOCKER-USER`, проверим тот же порт по IPv6 (у машины и "внешнего компьютера" есть адреса `2001:db8::1` и `2001:db8::10`) и опубликуем ещё один контейнер только на `127.0.0.1`.

**Важно:** опыт меняет правила iptables самой машины (временно, только для интерфейса `hbhx0`, и в конце всё удаляет) и запускает контейнеры (образ `nginx:alpine` после опыта остаётся; удалить его - `sudo docker rmi nginx:alpine`). Запускай его на учебной машине или виртуальной машине, а не на рабочем сервере. Если на машине включён ufw с запретом входящих, строки шагов 4 (IPv6) и 5 будут другими: ufw отбросит эти пакеты. Нужны Linux, Docker в стандартном режиме iptables (`sudo apt install docker.io`), curl, python3, iptables и права sudo; скачивается образ `nginx:alpine`.

Создай файл `docker-net.sh` и запусти `bash docker-net.sh`:
```
set -u
for c in docker curl python3 iptables; do
  command -v "$c" >/dev/null || [ -x "/usr/sbin/$c" ] || { echo "нужны docker, curl, python3 и iptables: sudo apt install docker.io curl python3 iptables"; exit 1; }
done
sudo docker info >/dev/null 2>&1 || { echo "Docker не запущен: sudo systemctl start docker"; exit 1; }
sudo iptables -L DOCKER-USER -n >/dev/null 2>&1 || { echo "нет цепочки DOCKER-USER: опыт рассчитан на Docker в стандартном режиме iptables"; exit 1; }
n=hbh-dx; ctr=hbh-web; ctr2=hbh-web-local; ctr3=hbh-web-b; wd=$(mktemp -d)   # пустой каталог для учебной службы
cleanup() { sudo docker rm -f $ctr $ctr2 $ctr3 >/dev/null 2>&1; sudo docker network rm hbh-net >/dev/null 2>&1; pkill -f "http.server 18081 --bind 192.0.2.1" 2>/dev/null
  sudo iptables -D INPUT -j HBH-INPUT 2>/dev/null; sudo iptables -F HBH-INPUT 2>/dev/null; sudo iptables -X HBH-INPUT 2>/dev/null
  sudo iptables -D DOCKER-USER -i hbhx0 -j HBH-DU 2>/dev/null; sudo iptables -F HBH-DU 2>/dev/null; sudo iptables -X HBH-DU 2>/dev/null
  sudo ip link del hbhx0 2>/dev/null; sudo ip netns del $n 2>/dev/null; rm -rf "$wd"; }
trap cleanup EXIT
sudo docker rm -f $ctr $ctr2 $ctr3 >/dev/null 2>&1; sudo docker network rm hbh-net >/dev/null 2>&1
# "внешний" компьютер: пространство имён hbh-dx (192.0.2.10), соединённое с этой машиной (192.0.2.1)
sudo ip netns add $n; sudo ip link add hbhx0 type veth peer name e0 netns $n
sudo ip addr add 192.0.2.1/24 dev hbhx0; sudo ip addr add 2001:db8::1/64 dev hbhx0 nodad; sudo ip link set hbhx0 up
sudo ip -n $n addr add 192.0.2.10/24 dev e0; sudo ip -n $n addr add 2001:db8::10/64 dev e0 nodad; sudo ip -n $n link set e0 up; sudo ip -n $n link set lo up
try() { # try адрес-и-порт: что получит "внешний компьютер"
  r=$(sudo ip netns exec $n curl -s -m 3 -o /dev/null -w '%{http_code}' "http://$1/"); e=$?
  case $e in 0) echo "HTTP $r, open" ;; 7) echo "refused (nobody listens there)" ;; *) echo "no answer (dropped)" ;; esac; }
echo '--- 1. a container on the default bridge, port 80 published as 18080'
sudo docker run -d --name $ctr -p 18080:80 nginx:alpine >/dev/null || exit 1
sleep 1
ip4=$(sudo docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' $ctr)
echo "  container address: $ip4, its gateway: $(sudo docker inspect -f '{{range .NetworkSettings.Networks}}{{.Gateway}}{{end}}' $ctr)"
echo "  docker0 on this machine: $(ip -4 -o addr show docker0 | awk '{print $4}'); attached to it: $(ip -o link show master docker0 | awk -F': ' '{print $2}' | cut -d@ -f1 | paste -sd' ')"
echo "  by name on the default bridge: $(sudo docker run --rm nginx:alpine wget -q -T 3 -O /dev/null http://$ctr 2>&1 | head -1 || true)"
sudo docker network create hbh-net >/dev/null; sudo docker run -d --name $ctr3 --network hbh-net nginx:alpine >/dev/null; sleep 1
echo "  by name on a user-defined network hbh-net: $(sudo docker run --rm --network hbh-net nginx:alpine wget -q -T 3 -O - http://$ctr3 2>&1 | grep -o '<title>.*</title>')"
echo '--- 2. what Docker added to netfilter for this port'
sudo iptables -t nat -S DOCKER | grep -- '--dport 18080' | sed 's/^/  nat:    /'
sudo iptables -S FORWARD | grep -E '^-P|DOCKER' | sed 's/^/  filter: /'
sudo iptables -S DOCKER | grep -E -- "$ip4|-j DROP" | sed 's/^/  filter: /'
sudo iptables -t raw -S PREROUTING | grep -- "$ip4" | sed 's/^/  raw:    /'
sudo iptables -t nat -S POSTROUTING | grep MASQUERADE | sed 's/^/  nat:    /'
echo '--- 3. a firewall rule in INPUT (as ufw does) closes ports 18080 and 18081 for the outside'
(cd "$wd"; python3 -m http.server 18081 --bind 192.0.2.1 >/dev/null 2>&1 &)   # обычная служба на самой машине
sudo iptables -N HBH-INPUT; for p in 18080 18081; do sudo iptables -A HBH-INPUT -i hbhx0 -p tcp --dport $p -j DROP; done
sudo iptables -I INPUT -j HBH-INPUT
sleep 1
for p in 18081 18080; do echo "  from 192.0.2.10 to port $p: $(try 192.0.2.1:$p)"; done
sudo iptables -L HBH-INPUT -v -n -x | awk '/DROP/ {print "  INPUT rule for " $NF ": " $1 " packets dropped"}'
echo '--- 4. the same filter in DOCKER-USER, the chain Docker leaves for the administrator'
sudo iptables -N HBH-DU; sudo iptables -A HBH-DU -p tcp -m conntrack --ctorigdstport 18080 -j DROP
sudo iptables -I DOCKER-USER -i hbhx0 -j HBH-DU
echo "  from 192.0.2.10 to port 18080: $(try 192.0.2.1:18080)"
echo "  the same port over IPv6, [2001:db8::1]:18080: $(try '[2001:db8::1]:18080')"
echo "  who listens on 18080: $(sudo ss -Hltnp 'sport = :18080' | grep -oE '(\[::\]|0\.0\.0\.0):18080.*"[a-z-]+"' | sed -E 's/ +.*\(\("/ /; s/"//' | paste -sd',' - | sed 's/,/, /')"
echo '--- 5. publishing only on 127.0.0.1'
sudo docker run -d --name $ctr2 -p 127.0.0.1:18082:80 nginx:alpine >/dev/null; sleep 1
echo "  docker port: $(sudo docker port $ctr2 | head -1)"
r=$(curl -s -m 3 -o /dev/null -w '%{http_code}' http://127.0.0.1:18082/); echo "  from this machine, 127.0.0.1:18082: HTTP $r"
echo "  from 192.0.2.10 to port 18082: $(try 192.0.2.1:18082)"
echo '--- cleanup'
cleanup; trap - EXIT   # образ nginx:alpine остаётся; удалить: sudo docker rmi nginx:alpine
echo "  left: $(sudo docker ps -a --filter name=hbh-web -q | wc -l) containers, $(sudo docker network ls -q --filter name=hbh-net | wc -l) networks, $(sudo iptables -S | grep -c HBH) rules, $(ip netns list | grep -c hbh-dx) namespaces"
```

Вот что получилось (Ubuntu 24.04, Docker 29.1.3, iptables 1.8.10 с nf_tables; мы запускали опыт в отдельной учебной машине - контейнере Ubuntu со своим Docker, поэтому мост здесь получил `172.18.0.0/16`, а не обычный `172.17.0.0/16`):
```
--- 1. a container on the default bridge, port 80 published as 18080
  container address: 172.18.0.2, its gateway: 172.18.0.1
  docker0 on this machine: 172.18.0.1/16; attached to it: vethba06a35
  by name on the default bridge: wget: bad address 'hbh-web'
  by name on a user-defined network hbh-net: <title>Welcome to nginx!</title>
--- 2. what Docker added to netfilter for this port
  nat:    -A DOCKER ! -i docker0 -p tcp -m tcp --dport 18080 -j DNAT --to-destination 172.18.0.2:80
  filter: -P FORWARD ACCEPT
  filter: -A FORWARD -j DOCKER-USER
  filter: -A FORWARD -j DOCKER-FORWARD
  filter: -A DOCKER -d 172.18.0.2/32 ! -i docker0 -o docker0 -p tcp -m tcp --dport 80 -j ACCEPT
  filter: -A DOCKER ! -i docker0 -o docker0 -j DROP
  filter: -A DOCKER ! -i br-1125f8358542 -o br-1125f8358542 -j DROP
  raw:    -A PREROUTING -d 172.18.0.2/32 ! -i docker0 -j DROP
  nat:    -A POSTROUTING -s 172.19.0.0/16 ! -o br-1125f8358542 -j MASQUERADE
  nat:    -A POSTROUTING -s 172.18.0.0/16 ! -o docker0 -j MASQUERADE
--- 3. a firewall rule in INPUT (as ufw does) closes ports 18080 and 18081 for the outside
  from 192.0.2.10 to port 18081: no answer (dropped)
  from 192.0.2.10 to port 18080: HTTP 200, open
  INPUT rule for dpt:18080: 0 packets dropped
  INPUT rule for dpt:18081: 3 packets dropped
--- 4. the same filter in DOCKER-USER, the chain Docker leaves for the administrator
  from 192.0.2.10 to port 18080: no answer (dropped)
  the same port over IPv6, [2001:db8::1]:18080: HTTP 200, open
  who listens on 18080: 0.0.0.0:18080 docker-proxy, [::]:18080 docker-proxy
--- 5. publishing only on 127.0.0.1
  docker port: 80/tcp -> 127.0.0.1:18082
  from this machine, 127.0.0.1:18082: HTTP 200
  from 192.0.2.10 to port 18082: refused (nobody listens there)
--- cleanup
  left: 0 containers, 0 networks, 0 rules, 0 namespaces
```

Разберём.

**Шаг 1: мост.** Контейнер получил адрес `172.18.0.2` в сети моста, шлюз - `172.18.0.1`, это адрес docker0 на машине; к docker0 подключён один конец veth контейнера. В стандартной сети контейнер по имени не нашёлся (`bad address 'hbh-web'`), а в своей сети `hbh-net` - нашёлся: ответила страница nginx.

**Шаг 2: правила Docker.** В таблице `nat` - DNAT: всё, что приходит на порт 18080 любого адреса машины не с docker0, направляется на `172.18.0.2:80`. В `filter` - переходы из `FORWARD` в `DOCKER-USER` и `DOCKER-FORWARD` и разрешение в `DOCKER` для порта 80 этого контейнера. Ещё два правила `MASQUERADE` - по одному на каждую сеть (`172.18.0.0/16` у docker0 и `172.19.0.0/16` у моста `br-...` сети `hbh-net`): выход контейнеров наружу. Последние правила `DOCKER` (по одному на мост) отбрасывают всё прочее, что идёт к контейнерам снаружи, а правило в `raw` закрывает прямой доступ к адресу контейнера. Политика `FORWARD` здесь `ACCEPT`: пересылка в нашей учебной машине была включена ещё до Docker, и он её не менял; на обычной машине у тебя, скорее всего, будет `DROP`.

**Шаг 3: файервол в INPUT.** Правила "закрыть 18080" и "закрыть 18081" сработали только для обычной службы: порт 18081 не ответил, а контейнер на 18080 ответил `HTTP 200`. Счётчики показывают: правило для 18081 отбросило 3 пакета (первый SYN и его повторы, которые отправляет ядро; на другой машине их может быть 2), а правило для 18080 - ни одного: пакеты к 18080 до `INPUT` не дошли, после DNAT они пошли через `FORWARD`. Ровно так ведёт себя и ufw.

**Шаг 4: DOCKER-USER.** Тот же фильтр в `DOCKER-USER` (по первоначальному порту назначения через conntrack) закрыл контейнер по IPv4. А по IPv6 тот же порт ответил: на `[::]:18080` слушает docker-proxy, соединение идёт к нему через `INPUT`, а не через `FORWARD`, и к тому же по IPv6 - фильтр в `DOCKER-USER` его не видит. Закрывать такой путь нужно правилом в ip6tables в цепочке `INPUT`, как для обычной службы на машине (а если в сети Docker включён IPv6, там уже DNAT, и правило ставят в `DOCKER-USER` ip6tables), либо не публиковать порт на `::`. Хорошая новость: ufw с включённым IPv6 (так по умолчанию) ставит правила и в ip6tables `INPUT`, поэтому этот путь он как раз закрывает; опасен путь IPv4.

**Шаг 5: только 127.0.0.1.** Контейнер, опубликованный на `127.0.0.1:18082`, ответил на самой машине, а "внешний компьютер" получил отказ: на внешнем адресе этот порт просто никто не слушает.

В конце: ни контейнеров, ни сети, ни правил, ни пространства имён не осталось.

## Безопасность: Docker открывает порты в обход ufw

Принцип: **опубликованный порт Docker по IPv4 обходит правила в цепочке `INPUT`, а значит, и ufw**, а по IPv6 может идти совсем другим путём, через docker-proxy. "Закрыто файерволом" и "недоступно снаружи" - для контейнеров разные вещи.

Как защищаться:

- **публиковать только то, что должно быть снаружи**: базы данных, панели управления и внутренние службы не публикуют вовсе - контейнеры одной сети и так видят друг друга;
- **указывать адрес**: `-p 127.0.0.1:порт:порт` для всего, к чему ходят только с самой машины (например, через обратный прокси, урок 84);
- **свои ограничения для IPv4 - в `DOCKER-USER`**, по первоначальному порту назначения через conntrack и по внешнему интерфейсу, а не в `INPUT`; путь IPv6 через docker-proxy закрывают в ip6tables `INPUT` (или не публикуют порт на `::`);
- **проверять снаружи и по IPv4, и по IPv6**: смотреть, какие порты действительно открыты, с другой машины (уроки 34 и 46), а не по настройкам ufw;
- **своя сеть вместо стандартной** для связанных контейнеров: имена вместо адресов и изоляция от чужих контейнеров;
- **не править правила Docker руками**: он их пересоздаёт; документация прямо говорит не изменять созданные им правила.

## Итог

- Стандартная сеть Docker - мост docker0, пары veth и маскарадинг для выхода наружу; в своей сети (`docker network create`) контейнеры находят друг друга по имени и изолированы от других сетей.
- Публикация порта (`-p`) - это DNAT в таблице `nat` и разрешение в `filter`; без адреса порт открыт на всех адресах машины.
- Пакет к опубликованному порту по IPv4 после DNAT идёт через `FORWARD`, а не через `INPUT`, поэтому правила ufw в `INPUT` его не останавливают; часть `::` у сети без IPv6 обслуживает docker-proxy через `INPUT`.
- Свои правила для контейнеров по IPv4 ставят в `DOCKER-USER`, сравнивая первоначальный порт назначения через conntrack; путь IPv6 через docker-proxy закрывают в ip6tables `INPUT`; закрытые от внешнего мира службы публикуют на `127.0.0.1` или не публикуют вовсе.

## Что почитать

- Документация Docker (docs.docker.com): Engine - Networking - Packet filtering and firewalls, Docker with iptables, Port publishing and mapping, Bridge network driver; Docker with nftables (экспериментальный режим Docker 29).
- `man iptables-extensions`: модуль conntrack (`--ctorigdstport`).
