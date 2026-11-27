# Урок 104. Модель угроз своей инфраструктуры и hardening сервера

В уроке 8 мы ввели слова уязвимость, угроза, атака, риск, модель нарушителя и коротко - принципы защиты по Олиферу. С тех пор в каждом уроке был раздел о безопасности: что может пойти не так с ARP, DNS, TLS, прокси, Docker, роутером. Теперь соберём это в метод для собственной инфраструктуры - сервера, домашнего роутера, нескольких служб: как понять, что защищать и от кого (**модель угроз**), и как сделать типичный сервер Linux менее уязвимым (**hardening** - "укрепление"). Источники - Олифер (гл. 26, с. 816-821: уровни средств защиты и принципы построения защиты), документация OpenSSH и опыт.

## Модель угроз: пять вопросов

Модель угроз - это не документ ради документа, а ответы на несколько вопросов; второй из них - модель нарушителя из урока 8:

1. **Что защищаем?** Активы: данные (пароли, ключи, базы, личные данные), доступность служб, сам сервер как ресурс (его могут превратить в открытый прокси или узел атаки, урок 84), репутация адреса.
2. **От кого и чего?** Нарушители: случайные сканеры интернета; целенаправленный злоумышленник; соседи по сети; провайдер или хостер; люди с доступом. И угрозы - что они могут сделать: перебрать пароли, воспользоваться известной уязвимостью, перехватить трафик. Отдельно - свои ошибки: их часто больше всего.
3. **Где можно войти?** Поверхность атаки: открытые порты и службы (урок 46), панели управления, SSH, веб-приложения, зависимости и образы, люди с доступом, резервные копии.
4. **Что будет, если?** Риск - ущерб с учётом его вероятности (урок 8): что случится при утечке ключа, взломе панели, падении сервера.
5. **Что делаем?** Меры защиты для самых больших рисков, и проверка, что они работают.

Модель пересматривают при каждом заметном изменении - новая служба, новый пользователь, новый способ доступа.

## Принципы построения защиты

Олифер (с. 816-821) делит средства защиты на четыре уровня - **законодательный, административный, процедурный и технический**: успех даёт только системный подход, когда средства всех уровней применяются вместе. И формулирует принципы, которые подходят и для одного сервера:

- **сверху вниз**: у Олифера это движение от общего к частному - руководство решает, что и зачем защищать, исполнители конкретизируют; для одного сервера - сначала решить, что важно защищать, потом выбирать средства; иначе силы уходят на защиту того, что не нужно;
- **защита как процесс**: непрерывный и циклический - анализ угроз и уязвимостей, оценка рисков, политика безопасности, меры - и проактивный: готовиться заранее, а не после инцидента;
- **эшелонированная защита**: несколько рубежей подряд - у Олифера это организационные меры, физическая защита, а затем технические рубежи: внешняя сеть, периметр с файерволом, внутренняя сеть, хост, данные; смысл не столько в резерве, сколько в том, чтобы замедлить атаку и успеть её заметить;
- **сбалансированная защита**: защищённость определяется самым слабым звеном - шифрование бесполезно, если ключ лежит рядом в открытом виде;
- **компромисс**: защита стоит денег, ресурсов и удобства; она оправдана, когда снижение ущерба больше этих затрат и потерь.

## Hardening сервера Linux

Типичный список для сервера с SSH и несколькими службами:

- **SSH**: вход только по ключам (`PasswordAuthentication no` и `KbdInteractiveAuthentication no` - иначе пароль может спросить PAM через keyboard-interactive; в Ubuntu второе уже так), без входа root по паролю (`PermitRootLogin no` или `prohibit-password`), только нужные пользователи (`AllowUsers`), меньше попыток (`MaxAuthTries`; каждый отвергнутый ключ из агента - тоже попытка, поэтому клиенту лучше указать нужный ключ: `IdentitiesOnly yes` и `IdentityFile`). Настройки удобно класть отдельным файлом в `/etc/ssh/sshd_config.d/`, но для sshd действует **первое** найденное значение (кроме списков вроде `AllowUsers` - они складываются), а эти файлы читаются в начале `sshd_config` по алфавиту - поэтому имя вроде `00-hardening.conf`, чтобы его не перебил, например, `50-cloud-init.conf` с `PasswordAuthentication yes`. Перед перезапуском - `sudo sshd -t` (ошибки), потом `sudo sshd -T` (что действует на самом деле; если есть блоки `Match` - с ключом `-C`, например `-C user=admin,addr=адрес`); текущую сессию не закрывать, пока вход по ключу не проверен из новой;
- **минимум служб**: посмотреть, что слушает (`sudo ss -tulnp` - TCP и UDP, урок 46), и выключить лишнее; служебное - только на `127.0.0.1` (уроки 92, 96);
- **файервол по умолчанию "запретить"** для входящих (уроки 51, 53-54): разрешены только нужные порты, учтены особенности Docker (урок 98) и IPv6;
- **обновления**: автоматические обновления безопасности (`unattended-upgrades` в Ubuntu) и перезагрузка, когда её просит система (`/var/run/reboot-required`; сама unattended-upgrades по умолчанию не перезагружает);
- **наименьшие права**: службы - от своих пользователей, в контейнерах - без лишних прав, например без `--privileged` (уроки 99-101), секреты - с правами только для владельца, не в репозиториях;
- **журналы и наблюдение**: знать, где журналы, следить за входами и необычной активностью; ограничение частоты подключений к SSH по адресу отправителя или fail2ban снижают шум от перебора паролей;
- **резервные копии**: регулярные, проверенные восстановлением, и хранящиеся отдельно от сервера;
- **время**: синхронизация часов (NTP) - для журналов, сертификатов и протоколов вроде VMess (урок 90).

![Модель угроз и рубежи защиты](img/hardening.png)

## Как это увидеть в Linux

Проверим два пункта на учебном сервере в пространстве имён: SSH и файервол. Сервер `hbh-hs` (`10.20.0.1`) запускает свой sshd - с настройками, как основные строки `/etc/ssh/sshd_config` в Ubuntu, и со своим временным ключом хоста (системный sshd опыт не трогает). Клиент `hbh-hc` (`10.20.0.10`) пробует подключиться и смотрит, какие способы входа предлагает сервер. Потом мы укрепляем настройки и проверяем снова. На сервере ещё работает "забытая" служба на порту 8080, и мы закрываем всё лишнее файерволом с политикой "запретить". Нужны Linux (подойдёт WSL2), права sudo, openssh-server и openssh-client, netcat, python3 и nftables (если ставишь openssh-server только для опыта, его служба запустится сама; выключить - `sudo systemctl disable --now ssh.socket ssh.service`: в Ubuntu 24.04 порт 22 слушает ещё и `ssh.socket`); всё создаётся в пространствах имён и удаляется в конце.

Создай файл `hardening.sh` и запусти `bash hardening.sh`:
```
set -u
for c in ssh nc python3 nft; do
  command -v "$c" >/dev/null || [ -x "/usr/sbin/$c" ] || { echo "нужны openssh-client, netcat, python3 и nftables: sudo apt install openssh-client netcat-openbsd python3 nftables"; exit 1; }
done
[ -x /usr/sbin/sshd ] || { echo "нужен openssh-server (sudo apt install openssh-server; служба запустится сама - если не нужна: sudo systemctl disable --now ssh.socket ssh.service)"; exit 1; }
s=hbh-hs; c=hbh-hc; all="$s $c"
d=$(mktemp -d); chmod 755 "$d"
cleanup() { for n in $all; do sudo ip netns pids $n 2>/dev/null | xargs -r sudo kill; done; sleep 0.5
  for n in $all; do sudo ip netns del $n 2>/dev/null; done; sudo rm -rf "$d"; }
trap cleanup EXIT
for n in $all; do sudo ip netns del $n 2>/dev/null; sudo ip netns add $n; sudo ip -n $n link set lo up; done
sudo ip link add e0 netns $c type veth peer name e0 netns $s
sudo ip -n $s addr add 10.20.0.1/24 dev e0; sudo ip -n $c addr add 10.20.0.10/24 dev e0
for n in $all; do sudo ip -n $n link set e0 up; done
# учебный сервер: свой sshd (настройки как основные строки /etc/ssh/sshd_config в Ubuntu) со своим файлом настроек и временным ключом хоста (системный sshd не трогаем)
sudo install -d -m 755 /run/sshd   # каталог, без которого sshd не стартует (его создаёт служба ssh, а она может быть выключена; исчезнет после перезагрузки)
ssh-keygen -q -t ed25519 -N '' -f "$d/hostkey"
cat > "$d/sshd_default" <<EOF
Port 22
HostKey $d/hostkey
PidFile $d/sshd.pid
UsePAM yes
KbdInteractiveAuthentication no
X11Forwarding yes
EOF
grep -v X11Forwarding "$d/sshd_default" > "$d/sshd_hardened"
cat >> "$d/sshd_hardened" <<'EOF'
PasswordAuthentication no
PermitRootLogin no
MaxAuthTries 3
LoginGraceTime 20
X11Forwarding no
AllowUsers admin
EOF
show() { sudo /usr/sbin/sshd -T -f "$1" -C user=root,host=x,addr=10.20.0.10 | grep -E '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication|maxauthtries|logingracetime|x11forwarding|allowusers) ' | paste -sd' ' | sed 's/^/  /'; }
offer() { sudo ip netns exec $c ssh -o BatchMode=yes -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o ConnectTimeout=3 ${1:-test}@10.20.0.1 true 2>&1 | grep -oE 'Permission denied \([^)]*\)|timed out|refused' | head -1; }
start() { sudo ip netns exec $s /usr/sbin/sshd -f "$1"; sleep 1; }
stopd() { sudo kill "$(sudo cat "$d/sshd.pid")" 2>/dev/null; sleep 1; }
echo '--- 1. sshd with settings like the Ubuntu defaults (the main lines of /etc/ssh/sshd_config)'
show "$d/sshd_default"
start "$d/sshd_default"
echo "  a client asks: ssh test@10.20.0.1 -> $(offer)"
stopd
echo '--- 2. the same sshd after hardening'
show "$d/sshd_hardened"
start "$d/sshd_hardened"
echo "  a client asks: ssh test@10.20.0.1 -> $(offer)"
echo '--- 3. a forgotten service and a default-deny firewall'
mkdir -m 755 "$d/www"   # пустой каталог: "забытая" служба не должна раздавать ключ хоста из $d
(cd "$d/www"; sudo ip netns exec $s python3 -m http.server 8080 --bind 0.0.0.0 >/dev/null 2>&1 &)
sleep 1
echo "  listening on the server:"; sudo ip netns exec $s ss -Htlnp | awk '{split($6, p, "\""); printf "    %-18s %s\n", $4, p[2]}'
port() { sudo ip netns exec $c nc -z -w 2 10.20.0.1 $1 2>/dev/null && echo open || echo "closed or filtered"; }
echo "  from the client before the firewall: 22 $(port 22), 8080 $(port 8080)"
sudo ip netns exec $s nft -f - <<'EOF'
table inet host {
  chain input {
    type filter hook input priority 0; policy drop;
    iif lo accept
    ct state established,related accept
    ct state invalid drop
    icmp type echo-request limit rate 5/second accept
    icmpv6 type echo-request limit rate 5/second accept
    icmpv6 type { nd-neighbor-solicit, nd-neighbor-advert, nd-router-advert, mld-listener-query } accept
    tcp dport 22 accept
  }
}
EOF
echo "  from the client after the firewall:  22 $(port 22), 8080 $(port 8080)"
echo "  the firewall policy: $(sudo ip netns exec $s nft list chain inet host input | grep -oE 'policy [a-z]+')"
echo '--- cleanup'
stopd
cleanup; trap - EXIT
ip netns list | grep -cE "^hbh-h[sc]( |$)" || true
```

Вот что получилось на нашем сервере (Ubuntu 24.04, OpenSSH 9.6):
```
--- 1. sshd with settings like the Ubuntu defaults (the main lines of /etc/ssh/sshd_config)
  logingracetime 120 maxauthtries 6 permitrootlogin without-password pubkeyauthentication yes passwordauthentication yes kbdinteractiveauthentication no x11forwarding yes
  a client asks: ssh test@10.20.0.1 -> Permission denied (publickey,password)
--- 2. the same sshd after hardening
  logingracetime 20 maxauthtries 3 permitrootlogin no pubkeyauthentication yes passwordauthentication no kbdinteractiveauthentication no x11forwarding no allowusers admin
  a client asks: ssh test@10.20.0.1 -> Permission denied (publickey)
--- 3. a forgotten service and a default-deny firewall
  listening on the server:
    0.0.0.0:8080       python3
    0.0.0.0:22         sshd
    [::]:22            sshd
  from the client before the firewall: 22 open, 8080 open
  from the client after the firewall:  22 open, 8080 closed or filtered
  the firewall policy: policy drop
--- cleanup
0
```

Разберём.

**Шаг 1: настройки по умолчанию.** `sshd -T` показывает действующие значения (у нас - без файлов из `sshd_config.d`; в облачных образах там часто свои настройки, поэтому на своём сервере смотри `sshd -T`): вход по паролю разрешён, root может войти по ключу (`without-password` - старое имя `prohibit-password`), 6 попыток на соединение, 120 секунд на вход, пересылка X11 включена. Клиент без ключа получил отказ, и в нём перечислены способы, которые сервер принимает: `publickey,password`. Это видит любой сканер: сервер готов принимать пароли - значит, их можно перебирать.

**Шаг 2: после укрепления.** Пароли выключены, root не входит вовсе, 3 попытки и 20 секунд на вход, без X11, вход только для пользователя `admin`. Клиенту сервер теперь предлагает только `publickey`: перебирать нечего.

**Шаг 3: забытая служба и файервол.** На сервере слушают sshd и "забытый" python на `0.0.0.0:8080` - такое бывает после отладки (наш раздаёт пустой каталог; настоящий раздал бы всё, что лежит там, где его запустили). Снаружи оба порта открыты. После файервола с политикой `drop` порт 8080 снаружи недоступен, хотя служба по-прежнему работает. Разрешены только SSH, ответы на свои соединения, ping с ограничением частоты и служебные сообщения ICMPv6 для поиска соседей (без них IPv6 в сети не работает, урок 31). Ограничивать частоту подключений к SSH одним общим правилом вроде `limit rate 10/minute` нельзя: в интернете сканеры легко превышают такой предел, и тогда отбрасываются и твои подключения - любой может отрезать тебя от сервера. Ограничивают по адресу отправителя: динамическими наборами nftables (`flags dynamic`, урок 54; старое название - meter) или fail2ban (урок 8). Это эшелонированная защита в малом: лучше и выключить забытую службу, и закрыть её файерволом.

В конце `0`: все пространства имён удалены.

## Безопасность: hardening - не разовая настройка

Принцип: **защита - непрерывный и циклический процесс** (Олифер, с. 818): сервер, укреплённый год назад и не обновлявшийся, уже уязвим.

Что делать регулярно:

- **проверять, что слушает и что открыто снаружи** - после каждой установки и обновления (уроки 46, 98);
- **ставить обновления безопасности** и перезагружаться, когда нужно;
- **пересматривать доступы**: кто может войти, какие ключи лежат в `authorized_keys`, какие секреты устарели;
- **проверять резервные копии** восстановлением, а не только их наличием;
- **записывать изменения**: что, когда и зачем поменяли - это и документация, и помощь при разборе инцидента;
- **держать баланс**: самое слабое звено - не обязательно техническое; утечка пароля из заметок обесценивает самый строгий sshd.

## Итог

- Модель угроз: что защищаем, от кого и каких угроз, где можно войти, что будет при атаке, какие меры - и пересмотр при изменениях.
- Принципы (Олифер): уровни средств защиты, сверху вниз, защита как процесс, эшелонированная и сбалансированная защита, компромисс между затратами и снижением ущерба.
- Hardening сервера: SSH только по ключам (выключены и password, и keyboard-interactive, через который пароль спросил бы PAM) и без пароля root, минимум служб, файервол по умолчанию "запретить", обновления, наименьшие права, журналы, резервные копии, время.
- В опыте после укрепления sshd перестал предлагать вход по паролю, а забытую службу закрыл файервол с политикой `drop`.

## Что почитать

- Олифер, гл. 26: "Иерархия средств защиты" и "Принципы защиты информационной системы" (с. 816-821).
- `man sshd_config` (PasswordAuthentication, PermitRootLogin, AllowUsers, MaxAuthTries, LoginGraceTime), `man sshd` (ключ `-T`).
- Документация Ubuntu о unattended-upgrades.
