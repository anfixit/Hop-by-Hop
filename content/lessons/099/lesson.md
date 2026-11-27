# Урок 99. OpenWrt: procd, netifd, ubus, UCI, LuCI

**OpenWrt** - дистрибутив Linux для роутеров и других маленьких сетевых устройств. В уроке 101 мы направим через sing-box на OpenWrt весь трафик домашней сети, а сначала разберёмся, как OpenWrt устроена внутри. Это обычный Linux с ядром, командой `ip` (урок 45; в OpenWrt по умолчанию её урезанная версия из busybox) и netfilter (уроки 52-54), но управляется он не так, как сервер с Ubuntu: вместо systemd и файлов в `/etc/network` - свои небольшие программы, связанные общей шиной сообщений. В этом уроке - пять главных: **procd**, **ubus**, **UCI**, **netifd** и **LuCI**. Источники - документация OpenWrt (openwrt.org/docs) и опыт на OpenWrt 25.12.

## procd: первый процесс

**procd** - процесс с номером 1 (init): ядро запускает `/sbin/init` из пакета procd, тот готовит систему и передаёт работу procd, а procd запускает всё остальное. procd не только стартует службы при загрузке, но и **присматривает** за ними: служба, запущенная через procd, описывается в своём скрипте в `/etc/init.d/` (с `USE_PROCD=1` и функциями `procd_open_instance`, `procd_set_param command ...`, `procd_close_instance`), и procd знает её процесс. Если указан параметр `respawn`, упавший процесс procd перезапустит через 5 секунд (`timeout 5`); падение засчитывается, если процесс прожил меньше часа (`threshold 3600`), и после 5 таких перезапусков подряд (`retry 5`) procd сдаётся. Управляют службами командами `service <имя> start|stop|restart|reload` или `/etc/init.d/<имя> ...`.

## ubus: общая шина

**ubus** - шина сообщений OpenWrt (демон `ubusd`). Программы регистрируют на ней **объекты** с **методами** - например, `system` с методом `board` или `network.interface.lan` с методами `up`, `down`, `status`. Другие программы вызывают эти методы и получают ответ в JSON. Из командной строки: `ubus list` (объекты), `ubus -v list <объект>` (методы и их аргументы), `ubus call <объект> <метод> '<JSON>'`. Через ubus procd рассказывает о службах (`ubus call service list`), netifd - о сетевых интерфейсах, а **rpcd** даёт веб-интерфейсу объекты `uci`, `file`, `luci` и `session`, через которые тот меняет настройки.

## UCI: единые настройки

**UCI** (Unified Configuration Interface) - единый формат настроек: файлы в `/etc/config/` (`network`, `firewall`, `dhcp`, `wireless`, `system` и другие), разделённые на **секции** (`config interface 'lan'`) с **опциями** (`option proto 'static'`) и **списками** (`list ipaddr '...'`). Читают и меняют их командой `uci`:

- `uci show network.lan`, `uci get ...` - прочитать;
- `uci set ...`, `uci add_list ...`, `uci delete ...` - изменить; изменения сначала копятся отдельно, в `/tmp/.uci/` (`uci changes` их покажет, `uci revert` отменит); их видят все программы, читающие UCI, но сами службы о них не узнают, пока их не перезагрузят - и тогда применят даже без commit; после перезагрузки роутера такие изменения пропадут;
- `uci commit <файл>` - записать в `/etc/config`, чтобы изменение пережило перезагрузку роутера;
- `reload_config` - сравнить текущий вид настроек (вместе с накопленными изменениями) с прошлым запуском и сообщить procd о файлах, которые изменились; procd перезагружает (reload) службы, которые подписались на этот файл в своём скрипте (`procd_add_reload_trigger`).

Многие программы (dnsmasq, uhttpd, dropbear) не читают UCI напрямую: их скрипты запуска переводят UCI в родной формат программы или в её командную строку при старте. Другие - netifd, firewall4, odhcpd - читают UCI сами. В обоих случаях правка `/etc/config` без перезагрузки службы ничего не меняет.

## netifd: сетевые интерфейсы

**netifd** - демон сетевых интерфейсов. Он читает `/etc/config/network` и сам настраивает устройства (мосты вроде `br-lan`, VLAN), адреса и маршруты по **протоколам** интерфейса. `static` netifd делает сам, а `dhcp`, `dhcpv6`, `pppoe` - через скрипты протоколов в `/lib/netifd/proto/`, которые запускают udhcpc, odhcp6c, pppd и сообщают netifd результат; так же пакетами добавляются WireGuard и другие туннели. Важное различие: **device** - это устройство Linux (`eth0`, `br-lan`), а **interface** - логический интерфейс OpenWrt (`lan`, `wan`) с протоколом и адресами поверх устройства. О состоянии интерфейсов netifd сообщает через ubus (`network.interface.<имя>`), а события подъёма и падения рассылает в hotplug (урок 100).

## LuCI: веб-интерфейс

**LuCI** - веб-интерфейс OpenWrt. В современных версиях страницы LuCI работают в браузере на JavaScript, а действия выполняют в основном через ubus: веб-сервер **uhttpd** принимает по пути `/ubus` запросы JSON-RPC, спрашивает у **rpcd** (через ubus, объект `session`), разрешён ли такой вызов этой **сессии**, и сам вызывает метод на ubus. Сам rpcd - тоже служба на шине: кроме сессий он даёт объекты `uci`, `file`, `luci` и другие, через которые LuCI и меняет настройки. (Сами страницы отдаёт `/cgi-bin/luci`, файлы - `cgi-upload` и `cgi-download`.) Вход - вызов `session login` с именем и паролем пользователя из `/etc/config/rpcd` (у root там указано брать пароль из `/etc/shadow`); в ответ rpcd выдаёт номер сессии и её права (ACL - списки разрешённых объектов, методов, файлов UCI). Без сессии (номер из одних нулей) доступно только то, что разрешено группе `unauthenticated`. Права для каждого раздела LuCI описаны в файлах `/usr/share/rpcd/acl.d/`.

И отдельно о новом в OpenWrt 25.12: менеджер пакетов `opkg` заменён на **apk** (apk-tools из Alpine Linux; пакеты при этом свои, OpenWrt, с пакетами Alpine они несовместимы).

![Как устроена OpenWrt](img/openwrt.png)

## Как это увидеть в Linux

Для опыта не нужен роутер: проект OpenWrt выпускает образы файловой системы для Docker (`openwrt/rootfs`). Скрипт запускает такой контейнер, внутри которого первым процессом работает procd, как на настоящем устройстве, выполняет внутри команды опыта и в конце удаляет контейнер. Внутри мы смотрим на procd и перезапуск службы, меняем адрес LAN через UCI, смотрим на ubus, входим в rpcd тем же вызовом `session login`, что делает LuCI (она вызывает его со своей страницы входа `/cgi-bin/luci`), и вызываем методы через `/ubus`, как LuCI. Нужны Docker (урок 98) и права sudo; скачивается образ `openwrt/rootfs` (около 6 МБ, распакованный - около 25 МБ). К обычному набору прав Docker контейнер получает только право настраивать сеть (`--cap-add NET_ADMIN`; `NET_RAW` есть и так, мы указываем его для ясности) и включённую пересылку IPv6 (`--sysctl net.ipv6.conf.*.forwarding=1` - это настройка только сетевого пространства контейнера: роутер должен пересылать пакеты, иначе `br-lan` сам возьмёт адрес по своим же объявлениям RA). Полный `--privileged` не нужен и вреден: с ним procd при загрузке поменял бы параметры ядра самой машины (например, `kernel.panic`), и удаление контейнера их бы не вернуло. ujail запускает часть служб (dnsmasq, ntpd) в отдельных пространствах имён с урезанными правами и файлами; ему нужно право `CAP_SYS_ADMIN`, поэтому в учебном контейнере он отключён, и эти службы работают без песочницы, а на роутере - в ней. Команды внутри меняют адрес LAN и пароль root и возвращают их, а на всякий случай проверяют, что работают в контейнере (`/.dockerenv`), - на настоящем роутере их запускать не нужно.

Создай файл `openwrt.sh` и запусти `bash openwrt.sh`:
```
set -u
command -v docker >/dev/null || { echo "нужен Docker: sudo apt install docker.io"; exit 1; }
case $(uname -m) in
  x86_64) tag=x86-64-openwrt-25.12 ;;  aarch64|arm64) tag=armsr-armv8-openwrt-25.12 ;;
  *) echo "нет образа OpenWrt для $(uname -m)"; exit 1 ;;
esac
c=hbh-owrt
cleanup() { sudo docker rm -f $c >/dev/null 2>&1; }
trap cleanup EXIT
cleanup
# учебный контейнер с OpenWrt: /sbin/init (из пакета procd) готовит систему и передаёт работу procd, а тот запускает службы
# только права на сеть, без --privileged: иначе procd в контейнере поменял бы параметры ядра самой машины (kernel.panic и др.);
# пересылку IPv6 включаем сразу (это настройка сети только самого контейнера, как на роутере); песочнице ujail этих прав мало, поэтому в учебном контейнере она отключается, а потом exec делает procd процессом 1
sudo docker run -d --cap-add NET_ADMIN --cap-add NET_RAW --sysctl net.ipv6.conf.all.forwarding=1 --sysctl net.ipv6.conf.default.forwarding=1 --name $c openwrt/rootfs:$tag sh -c 'mv /sbin/ujail /sbin/ujail.off; exec /sbin/init' >/dev/null || exit 1
for k in $(seq 30); do sudo docker exec $c ubus call network.interface.lan status >/dev/null 2>&1 && break; sleep 1; done; sleep 3
# дальше команды выполняются ВНУТРИ OpenWrt; они меняют адрес LAN и пароль root и потом возвращают их
sudo docker exec -i $c sh -s <<'OWRT'
[ -f /.dockerenv ] || { echo "это не учебный контейнер: опыт меняет настройки, на настоящем роутере его не запускай"; exit 1; }
. /etc/openwrt_release; echo "$DISTRIB_DESCRIPTION"
rpc() { # rpc сессия объект метод аргументы-JSON: вызов ubus через HTTP, как это делает LuCI
  uclient-fetch -q -O - --post-data "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"call\",\"params\":[\"$1\",\"$2\",\"$3\",$4]}" http://127.0.0.1/ubus; }
Z=00000000000000000000000000000000   # пустая сессия: так обращается тот, кто ещё не вошёл
echo '--- 1. procd: PID 1 and the services it runs'
ps w | awk '$1 == 1 {print "  PID 1: " $5}'
echo "  services known to procd: $(ubus call service list | jsonfilter -e '@[*]' | wc -l)"
pid=$(ubus call service list '{"name":"dropbear"}' | jsonfilter -e '@.dropbear.instances.instance1.pid')
echo "  dropbear: pid $pid, respawn $(ubus call service list '{"name":"dropbear"}' | jsonfilter -e '@.dropbear.instances.instance1.respawn' | tr -d ' \n')"
kill "$pid"; sleep 7
echo "  after kill $pid: dropbear pid $(ubus call service list '{"name":"dropbear"}' | jsonfilter -e '@.dropbear.instances.instance1.pid') (restarted by procd)"
echo '--- 2. UCI: change the LAN address'
echo "  /etc/config/network, interface lan:"; uci show network.lan | sed 's/^/    /'
uci set network.lan.ipaddr='192.168.77.1/24'
echo "  after uci set:    uci changes -> $(uci changes network); br-lan has $(ip -4 -o addr show br-lan | awk '{print $4}')"
uci commit network; reload_config; sleep 3
echo "  after commit and reload_config: br-lan has $(ip -4 -o addr show br-lan | awk '{print $4}')"
echo "  netifd via ubus: $(ubus call network.interface.lan status | jsonfilter -e '@["ipv4-address"][0].address')/$(ubus call network.interface.lan status | jsonfilter -e '@["ipv4-address"][0].mask')"
uci set network.lan.ipaddr='192.168.1.1/24'; uci commit network; reload_config; sleep 3
echo "  back: br-lan has $(ip -4 -o addr show br-lan | awk '{print $4}')"
echo '--- 3. ubus: the message bus'
echo "  objects: $(ubus list | wc -l); methods of network.interface.lan: $(ubus -v list network.interface.lan | awk -F'"' 'NR > 1 {printf "%s ", $2}')"
echo "  ubus call system board -> $(ubus call system board | jsonfilter -e '@.release.description')"
echo '--- 4. LuCI talks to ubus over HTTP (uhttpd /ubus, rpcd checks the session)'
echo "  without a session, system board: $(rpc $Z system board '{}' | jsonfilter -e '@.error.message')"
r=$(rpc $Z session login '{"username":"root","password":""}')
s=$(echo "$r" | jsonfilter -e '@.result[1].ubus_rpc_session')
echo "  root password in /etc/shadow: $(awk -F: '$1 == "root" {print ($2 == "" ? "empty" : "set")}' /etc/shadow)"
echo "  login as root with an EMPTY password: session ${s:+${s%????????????????????????}...}, ACL groups: $(echo "$r" | jsonfilter -e '@.result[1].acls["access-group"]' | grep -o '"[^"]*": \[' | wc -l)"
echo "  with this session, system board: $(rpc "$s" system board '{}' | jsonfilter -e '@.result[1].release.version')"
ubus call luci setPassword '{"username":"root","password":"Lab-pass-7f3a"}' >/dev/null
echo "  after setting a password: empty password -> result $(rpc $Z session login '{"username":"root","password":""}' | jsonfilter -e '@.result[0]') (6 = permission denied)"
echo "                            the right one  -> session $(rpc $Z session login '{"username":"root","password":"Lab-pass-7f3a"}' | jsonfilter -e '@.result[1].ubus_rpc_session' | cut -c1-16)..."
passwd -d root >/dev/null 2>&1; echo "  (password removed again: the container stays as it was)"
OWRT
echo '--- cleanup'
cleanup; trap - EXIT
echo "  left: $(sudo docker ps -aq --filter name=^$c$ | wc -l) containers"
```

Вот что получилось (образ `openwrt/rootfs:armsr-armv8-openwrt-25.12` - снимок ветки 25.12, числа служб и объектов в нём могут меняться, - в Docker на Mac с процессором ARM; на компьютере x86 скрипт возьмёт `x86-64-openwrt-25.12` с той же системой):
```
OpenWrt 25.12-SNAPSHOT r33339-2d44c5ae22
--- 1. procd: PID 1 and the services it runs
  PID 1: /sbin/procd
  services known to procd: 17
  dropbear: pid 742, respawn {"threshold":3600,"timeout":5,"retry":5}
  after kill 742: dropbear pid 1837 (restarted by procd)
--- 2. UCI: change the LAN address
  /etc/config/network, interface lan:
    network.lan=interface
    network.lan.device='br-lan'
    network.lan.proto='static'
    network.lan.ipaddr='192.168.1.1/24'
    network.lan.ip6assign='60'
  after uci set:    uci changes -> network.lan.ipaddr='192.168.77.1/24'; br-lan has 192.168.1.1/24
  after commit and reload_config: br-lan has 192.168.77.1/24
  netifd via ubus: 192.168.77.1/24
  back: br-lan has 192.168.1.1/24
--- 3. ubus: the message bus
  objects: 28; methods of network.interface.lan: up down renew status prepare dump add_device remove_device notify_proto remove set_data 
  ubus call system board -> OpenWrt 25.12-SNAPSHOT r33339-2d44c5ae22
--- 4. LuCI talks to ubus over HTTP (uhttpd /ubus, rpcd checks the session)
  without a session, system board: Access denied
  root password in /etc/shadow: empty
  login as root with an EMPTY password: session 886e4c5c..., ACL groups: 32
  with this session, system board: 25.12-SNAPSHOT
  after setting a password: empty password -> result 6 (6 = permission denied)
                            the right one  -> session 2596df15d1e0f00a...
  (password removed again: the container stays as it was)
--- cleanup
  left: 0 containers
```

Разберём.

**Шаг 1: procd.** PID 1 - `/sbin/procd`, он знает 17 служб; процессы есть не у всех - некоторые, как `firewall`, только подписаны на события. У dropbear (сервер SSH) параметры перезапуска по умолчанию: порог 3600 секунд, пауза 5 секунд, 5 попыток. Мы убили процесс dropbear - через несколько секунд procd запустил новый, с другим номером.

**Шаг 2: UCI.** После `uci set` изменение видно в `uci changes`, но на `br-lan` всё ещё старый адрес: изменение лежит в `/tmp/.uci/`, а netifd никто не просил перечитать настройки. После `uci commit network` (теперь изменение в `/etc/config` и переживёт перезагрузку) и `reload_config` procd получил событие об изменении файла `network`, netifd перечитал настройки и сменил адрес; новый адрес netifd сообщает через ubus. Затем мы вернули прежний адрес тем же путём.

**Шаг 3: ubus.** На шине 28 объектов (число зависит от запущенных служб); у `network.interface.lan` есть методы `up`, `down`, `status` и другие - через них интерфейсом управляют и LuCI, и скрипты. `system board` вернул описание системы.

**Шаг 4: LuCI и rpcd.** Без сессии вызов `system board` через `/ubus` получил `Access denied`. А дальше видно главное для безопасности: в только что установленной OpenWrt **у root нет пароля**, и вход с пустым паролем дал полноценную сессию с 32 группами прав - теми же, что у администратора в LuCI. С ней `system board` уже ответил. Когда мы задали пароль, вход с пустым паролем получил код 6 (отказ в доступе), а с правильным - сессию. В конце мы снова убрали пароль, чтобы контейнер остался таким, каким был.

В конце: контейнер удалён.

## Безопасность: роутер с завода

Принцип: **только что установленная OpenWrt рассчитана на первый вход из своей локальной сети, а не на работу в таком виде**: у root нет пароля, а SSH и LuCI слушают на всех адресах. От интернета их по умолчанию закрывает файервол (входящие с `wan` отклоняются), но любой в локальной сети - и любая программа на подключённом устройстве - может войти без пароля.

Как защищаться:

- **сразу задать пароль root** (LuCI сама предупреждает, что пароля нет); для SSH дополнительно можно разрешить вход только по ключам - но пароль нужен в любом случае, иначе LuCI пустит без него;
- **не открывать LuCI и SSH в сторону WAN**: управлять удалённо - через туннель (WireGuard, урок 87), а не через открытый порт;
- **HTTPS для LuCI**: в этом образе uhttpd уже слушает и 443, но с самоподписанным сертификатом и без перенаправления с HTTP; нужен свой сертификат или проверка отпечатка, и выход из сессии на чужих компьютерах; сессия rpcd - это полный доступ, пока не истечёт;
- **отдельные пользователи и ACL rpcd** для тех, кому нужен не весь доступ;
- **обновления**: OpenWrt выпускает исправления безопасности в новых выпусках поддерживаемых веток; ставят их обновлением прошивки (sysupgrade или Attended Sysupgrade), а не массовым обновлением пакетов через `apk`.

## Итог

- procd - PID 1: запускает службы по скриптам в `/etc/init.d` и перезапускает упавшие (`respawn`).
- ubus - шина сообщений: объекты с методами, ответы в JSON; через неё общаются procd, netifd, rpcd и LuCI.
- UCI - настройки в `/etc/config`: `uci set` копит изменения, `uci commit` записывает их в файл (чтобы пережили перезагрузку), `reload_config` сообщает procd, и тот перезагружает подписанные службы.
- netifd настраивает устройства и логические интерфейсы (`lan`, `wan`) по протоколам и сообщает о них через ubus.
- LuCI работает в браузере и вызывает ubus через uhttpd (`/ubus`), а rpcd проверяет сессию и права; у свежей OpenWrt пароля root нет.

## Что почитать

- Документация OpenWrt (openwrt.org/docs): The UCI system; ubus (OpenWrt micro bus architecture); procd init scripts; netifd (Network interface daemon); LuCI - JSON-RPC и права rpcd (ACL); Docker images (openwrt/rootfs).
