# Урок 83. Практика: openssl s_client, curl -v, рукопожатие в Wireshark

Блок про TLS почти пройден: мы разобрали рукопожатия TLS 1.2 и 1.3, расширения, возобновление сессий и то, как посредник пытается встать в соединение. Этот урок - практический. Соберём набор приёмов, которыми администратор отвечает на вопрос "почему не работает HTTPS": что согласовали стороны, какую цепочку прислал сервер, когда истекает сертификат, почему клиент не доверяет серверу, почему не сошлись версии. И посмотрим на рукопожатие TLS 1.3 в анализаторе трафика сначала глазами постороннего наблюдателя, а потом с ключами.

## Инструменты

**openssl s_client** - клиент TLS из OpenSSL. Ристич (гл. 13) сравнивает его с telnet или nc: он берёт на себя шифрование, а дальше можно вручную говорить с сервером на любом протоколе. Главное для диагностики:

- `-connect хост:порт` - куда устанавливать TCP-соединение, а `-servername имя` - какое имя отправить в SNI (урок 80). OpenSSL с версии 1.1.1 подставляет SNI сам из `-connect`, но при подключении по IP-адресу или к другому имени его нужно указать явно;
- список присланных сервером сертификатов (строки `s:` и `i:`) s_client печатает по умолчанию (без `-brief`), в том порядке, в каком сервер их прислал; `-showcerts` добавляет каждый сертификат целиком в формате PEM, и его можно сохранить в файл. Ристич подчёркивает, что это не то же самое, что показывает браузер: браузер показывает цепочку, которую **сам построил**, иногда совсем другую;
- `-brief` - короткая сводка: версия, набор шифров, сертификат, результат проверки;
- `-CAfile файл` - какому корню доверять; без него s_client берёт системное хранилище;
- `-verify_hostname имя` - сверить имя в сертификате. **Без этой опции s_client проверяет цепочку (подписи, сроки, ограничения), но не имя**, и `Verification: OK` не значит, что сертификат подходит к сайту (Ристич, гл. 13);
- `-tls1_2`, `-tls1_3` - ограничить версию; `-alpn` - предложить протоколы ALPN; `-trace` и `-msg` - показать сообщения рукопожатия (уроки 77-80);
- важная особенность из урока 82: при ошибке проверки сертификата s_client по умолчанию **продолжает** соединение и только пишет `Verify return code`. Чтобы он обрывал соединение, нужен `-verify_return_error`.

**openssl x509** читает сам сертификат: `-subject`, `-issuer`, `-enddate`, `-ext subjectAltName`, а `-checkend секунды` отвечает кодом завершения, истечёт ли сертификат за указанное время. Это удобно для мониторинга.

**curl -v** - обычный клиент HTTP, который по умолчанию проверяет и цепочку, и имя (в отличие от s_client), а в подробном режиме рассказывает о рукопожатии: какие сообщения пришли, что согласовано, на кого выдан сертификат и совпало ли имя. Коды завершения curl полезно помнить: `0` - всё хорошо, `35` - рукопожатие не удалось, `60` - сертификат не прошёл проверку, `90` - не совпал закреплённый ключ (урок 82).

**tshark** (урок 47) показывает рукопожатие со стороны сети. В TLS 1.3 почти всё после ServerHello зашифровано, и без ключей анализатор видит только `Application Data`. Расшифровать можно, если клиент (или сервер) записывает **журнал ключей**: OpenSSL пишет его опцией `-keylogfile` и в s_client, и в s_server, а curl, Firefox и Chrome - в файл из переменной окружения `SSLKEYLOGFILE` (урок 78). Wireshark и tshark читают этот файл через настройку `tls.keylog_file`.

![Что видит анализатор без ключей и с ключами](img/keylog.png)

## Как это увидеть в Linux

Построим в пространстве имён `hbh-tls83` настоящую трёхзвенную цепочку, как у публичных сайтов: корневой центр `Lab Root CA` подписывает промежуточный `Lab Issuing CA`, а тот - сертификат сайта `www.lab.test` (имена в зоне `.test` зарезервированы для испытаний, RFC 2606). Запустим три сервера `openssl s_server`: правильный, который отдаёт сертификат сайта вместе с промежуточным (`-cert_chain`), сервер, где промежуточный забыли, и сервер только с TLS 1.3. Клиенту указан только корень лаборатории. Затем запишем одно соединение curl через tcpdump и разберём его в tshark. Нужны Linux (подойдёт WSL2), права sudo, openssl, curl, tcpdump и tshark; всё создаётся в пространстве имён и во временном каталоге и удаляется в конце.

Создай файл `tlsdebug.sh` и запусти `bash tlsdebug.sh`:
```
set -u
for c in openssl curl tcpdump tshark; do
  command -v "$c" >/dev/null || { echo "нужны openssl, curl, tcpdump и tshark: sudo apt install openssl curl tcpdump tshark"; exit 1; }
done
ns=hbh-tls83
sudo ip netns pids $ns 2>/dev/null | xargs -r sudo kill
sudo ip netns del $ns 2>/dev/null
d=$(mktemp -d); chmod 711 "$d"; mkdir -m 777 "$d/cap"   # tcpdump пишет запись от своего пользователя - только в cap/
sudo ip netns add $ns
N="sudo ip netns exec $ns"
$N ip link set lo up
# корневой центр -> промежуточный центр -> сертификат сайта www.lab.test
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -days 30 -subj "/CN=Lab Root CA" \
  -addext "basicConstraints=critical,CA:TRUE" -addext "keyUsage=critical,keyCertSign" \
  -keyout "$d/root.key" -out "$d/root.crt" 2>/dev/null
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -subj "/CN=Lab Issuing CA" \
  -keyout "$d/int.key" -out "$d/int.csr" 2>/dev/null
printf 'basicConstraints=critical,CA:TRUE,pathlen:0\nkeyUsage=critical,keyCertSign\n' > "$d/int.cnf"
openssl x509 -req -in "$d/int.csr" -CA "$d/root.crt" -CAkey "$d/root.key" -CAcreateserial -days 20 \
  -extfile "$d/int.cnf" -out "$d/int.crt" 2>/dev/null
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -subj "/CN=www.lab.test" \
  -keyout "$d/site.key" -out "$d/site.csr" 2>/dev/null
printf 'subjectAltName=DNS:www.lab.test,DNS:lab.test\nextendedKeyUsage=serverAuth\n' > "$d/site.cnf"
openssl x509 -req -in "$d/site.csr" -CA "$d/int.crt" -CAkey "$d/int.key" -CAcreateserial -days 10 \
  -extfile "$d/site.cnf" -out "$d/site.crt" 2>/dev/null
# 4433 - отдаёт цепочку целиком, 4434 - забыли промежуточный, 4435 - только TLS 1.3
$N openssl s_server -quiet -accept 4433 -cert "$d/site.crt" -key "$d/site.key" -cert_chain "$d/int.crt" -www >/dev/null 2>&1 &
$N openssl s_server -quiet -accept 4434 -cert "$d/site.crt" -key "$d/site.key" -www >/dev/null 2>&1 &
$N openssl s_server -quiet -accept 4435 -cert "$d/site.crt" -key "$d/site.key" -cert_chain "$d/int.crt" -tls1_3 -www >/dev/null 2>&1 &
sleep 1
sc() { echo | $N openssl s_client -connect 127.0.0.1:$1 -servername www.lab.test -verify_hostname www.lab.test -CAfile "$d/root.crt" "${@:2}" 2>&1; }
echo '--- 1. s_client -brief: what was negotiated'
sc 4433 -brief | grep -vE '^(CONNECTION ESTABLISHED|DONE)'
echo '--- 2. the chain the server sent'
sc 4433 -showcerts | grep -E '^ *[0-9] s:|^ *  *i:|^ *  *v:'
echo '--- 3. reading one certificate'
openssl x509 -in "$d/site.crt" -noout -subject -issuer -enddate -ext subjectAltName,extendedKeyUsage
openssl x509 -in "$d/site.crt" -noout -checkend $((5 * 86400)) >/dev/null && echo "valid for 5 more days: yes"
openssl x509 -in "$d/site.crt" -noout -checkend $((30 * 86400)) >/dev/null || echo "valid for 30 more days: no"
echo '--- 4. the server forgot the intermediate certificate'
sc 4434 -showcerts | grep -cE '^ *[0-9] s:' | sed 's/^/  certificates sent: /'
sc 4434 | grep -m1 -E '^Verify return code'
$N curl -s -o /dev/null --cacert "$d/root.crt" --resolve www.lab.test:4434:127.0.0.1 \
  -w '  curl: %{exitcode} %{errormsg}\n' https://www.lab.test:4434/
echo '--- 5. versions do not overlap'
sc 4435 -tls1_2 | grep -m1 -oE 'alert [a-z ]+' | head -1 | sed 's/^/  client with TLS 1.2 only: /'
echo '--- 6. curl -v: the same story in one command'
$N curl -sv -o /dev/null --cacert "$d/root.crt" --resolve www.lab.test:4433:127.0.0.1 https://www.lab.test:4433/ 2>&1 \
  | grep -E '^\* (ALPN|SSL connection|Server certificate)|^\*  ?(subject|start date|expire date|issuer|SSL certificate verify)|TLS handshake|^> GET|^< HTTP' \
  | sed 's/^/  /'
echo '--- 7. tshark: the handshake without and with the key log'
$N tcpdump -i lo -U --immediate-mode -w "$d/cap/tls.pcap" tcp port 4433 >/dev/null 2>&1 &
sleep 1
$N env SSLKEYLOGFILE="$d/keys.log" curl -s -o /dev/null --cacert "$d/root.crt" \
  --resolve www.lab.test:4433:127.0.0.1 https://www.lab.test:4433/
sleep 1
sudo pkill -f "tcpdump -i lo -U --immediate-mode -w $d/cap/tls.pcap"
sleep 0.5
echo "  key log lines: $(cut -d' ' -f1 "$d/keys.log" | sort | uniq -c | awk '{printf "%s %s  ", $1, $2}')"
echo '  without keys:'
tshark -r "$d/cap/tls.pcap" -Y tls -T fields -e frame.number -e tcp.srcport -e _ws.col.Info 2>/dev/null | sed 's/^/    /'
echo '  with keys:'
tshark -r "$d/cap/tls.pcap" -o "tls.keylog_file:$d/keys.log" -o http.desegment_body:FALSE -Y 'tls or http' -T fields \
  -e frame.number -e tcp.srcport -e _ws.col.Info 2>/dev/null | sed 's/^/    /'
tshark -r "$d/cap/tls.pcap" -o "tls.keylog_file:$d/keys.log" -Y 'tls.handshake.type == 11' -T fields \
  -e x509ce.dNSName 2>/dev/null | head -1 | sed 's/^/  DNS names in the decrypted Certificate: /'
echo '--- cleanup'
sudo ip netns pids $ns 2>/dev/null | xargs -r sudo kill
sleep 0.3
sudo ip netns del $ns
sudo rm -rf "$d"
ip netns list | grep -c "^$ns"
```

Вот что получилось на нашем сервере (OpenSSL 3.0.13, curl 8.5.0, tshark 4.2.2):
```
--- 1. s_client -brief: what was negotiated
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Peer certificate: CN = www.lab.test
Hash used: SHA256
Signature type: ECDSA
Verification: OK
Verified peername: www.lab.test
Server Temp Key: X25519, 253 bits
--- 2. the chain the server sent
 0 s:CN = www.lab.test
   i:CN = Lab Issuing CA
   v:NotBefore: Nov 27 18:43:41 2026 GMT; NotAfter: Dec  7 18:43:41 2026 GMT
 1 s:CN = Lab Issuing CA
   i:CN = Lab Root CA
   v:NotBefore: Nov 27 18:43:41 2026 GMT; NotAfter: Dec 17 18:43:41 2026 GMT
--- 3. reading one certificate
subject=CN = www.lab.test
issuer=CN = Lab Issuing CA
notAfter=Dec  7 18:43:41 2026 GMT
X509v3 Subject Alternative Name: 
    DNS:www.lab.test, DNS:lab.test
X509v3 Extended Key Usage: 
    TLS Web Server Authentication
valid for 5 more days: yes
valid for 30 more days: no
--- 4. the server forgot the intermediate certificate
  certificates sent: 1
Verify return code: 21 (unable to verify the first certificate)
  curl: 60 SSL certificate problem: unable to get local issuer certificate
--- 5. versions do not overlap
  client with TLS 1.2 only: alert protocol version
--- 6. curl -v: the same story in one command
  * ALPN: curl offers h2,http/1.1
  * TLSv1.3 (OUT), TLS handshake, Client hello (1):
  * TLSv1.3 (IN), TLS handshake, Server hello (2):
  * TLSv1.3 (IN), TLS handshake, Encrypted Extensions (8):
  * TLSv1.3 (IN), TLS handshake, Certificate (11):
  * TLSv1.3 (IN), TLS handshake, CERT verify (15):
  * TLSv1.3 (IN), TLS handshake, Finished (20):
  * TLSv1.3 (OUT), TLS handshake, Finished (20):
  * SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / X25519 / id-ecPublicKey
  * ALPN: server did not agree on a protocol. Uses default.
  * Server certificate:
  *  subject: CN=www.lab.test
  *  start date: Nov 27 18:43:41 2026 GMT
  *  expire date: Dec  7 18:43:41 2026 GMT
  *  subjectAltName: host "www.lab.test" matched cert's "www.lab.test"
  *  issuer: CN=Lab Issuing CA
  *  SSL certificate verify ok.
  > GET / HTTP/1.1
  * TLSv1.3 (IN), TLS handshake, Newsession Ticket (4):
  * TLSv1.3 (IN), TLS handshake, Newsession Ticket (4):
  < HTTP/1.0 200 ok
--- 7. tshark: the handshake without and with the key log
  key log lines: 1 CLIENT_HANDSHAKE_TRAFFIC_SECRET  1 CLIENT_TRAFFIC_SECRET_0  1 EXPORTER_SECRET  1 SERVER_HANDSHAKE_TRAFFIC_SECRET  1 SERVER_TRAFFIC_SECRET_0  
  without keys:
    4	37982	Client Hello (SNI=www.lab.test)
    6	4433	Server Hello, Change Cipher Spec, Application Data, Application Data, Application Data, Application Data
    8	37982	Change Cipher Spec, Application Data
    9	37982	Application Data
    10	4433	Application Data
    11	4433	Application Data
    13	4433	Application Data
    14	4433	Application Data
    16	37982	Application Data
  with keys:
    4	37982	Client Hello (SNI=www.lab.test)
    6	4433	Server Hello, Change Cipher Spec, Encrypted Extensions, Certificate, Certificate Verify, Finished
    8	37982	Change Cipher Spec, Finished
    9	37982	GET / HTTP/1.1 
    10	4433	New Session Ticket
    11	4433	New Session Ticket
    13	4433	HTTP/1.0 200 ok  (text/html)
    14	4433	Alert (Level: Warning, Description: Close Notify)
    16	37982	Alert (Level: Warning, Description: Close Notify)
  DNS names in the decrypted Certificate: www.lab.test,lab.test
--- cleanup
0
```

Разберём.

**Шаг 1: сводка.** `-brief` в нескольких строках отвечает на главный вопрос "что согласовали": TLS 1.3, набор `TLS_AES_256_GCM_SHA384`, обмен ключами на X25519 (`Server Temp Key`, урок 72), подпись сервера ECDSA с SHA-256, `Verification: OK` - цепочка проверена до корня из `-CAfile`, и `Verified peername: www.lab.test` - имя совпало, потому что мы попросили его сверить опцией `-verify_hostname`. Без неё строки `Verified peername` не было бы, а `Verification: OK` относился бы только к цепочке.

**Шаг 2: что прислал сервер.** `-showcerts` показывает присланную цепочку: под номером 0 сертификат сайта (`s:` - subject, кому выдан), его издатель (`i:`) - `Lab Issuing CA`; под номером 1 сам промежуточный центр, выданный корнем. Корня в списке нет, и это правильно: корень клиент берёт из своего хранилища, присылать его бессмысленно. Цепочку читают сверху вниз: издатель каждого сертификата должен совпадать с субъектом следующего (Ристич, гл. 13). Строка `v:` показывает сроки действия; сертификат сайта истекает раньше промежуточного.

**Шаг 3: один сертификат.** `openssl x509` показывает имена из subjectAltName (`www.lab.test` и `lab.test` - именно по ним клиент сверяет адрес), назначение `TLS Web Server Authentication` (extendedKeyUsage serverAuth) и дату окончания. `-checkend` отвечает кодом завершения: на 5 дней вперёд сертификат ещё действует, на 30 - уже нет. Так проверку сроков встраивают в скрипты мониторинга, чтобы продлевать сертификаты заранее, а не по жалобам пользователей.

**Шаг 4: забытый промежуточный сертификат** - одна из самых частых ошибок настройки. Сервер прислал только один сертификат, и клиент не может связать его с корнем: s_client пишет `unable to verify the first certificate`, curl - `unable to get local issuer certificate` (код 60). Это одна и та же проблема: s_client продолжает работу и выводит последнюю из встреченных ошибок (21), а curl обрывает соединение на первой (20). Коварство в том, что браузер на компьютере администратора часто такой сайт открывает: многие браузеры кешируют промежуточные сертификаты с других сайтов, догружают недостающие по адресу из сертификата (AIA) или держат встроенный список промежуточных сертификатов публичных центров. А curl с OpenSSL (как в Linux и WSL), Python, многие приложения (особенно на Android) и другие серверы так не делают и ломаются. Осторожно с `curl.exe` в Windows: он собран с системной библиотекой Schannel, проверяет цепочку средствами Windows и, как браузер, может скрыть ошибку. Проверяй из Linux или WSL либо через `openssl s_client`. Лечение - всегда настраивать на сервере полную цепочку без корня.

**Шаг 5: версии не пересеклись.** Сервер умеет только TLS 1.3, клиент - не выше TLS 1.2. Рукопожатие обрывается оповещением `protocol_version` (урок 77). Тот же вид ошибки получится и в обратном случае, когда новый клиент разрешает себе только новые версии, а сервер старый (тогда `protocol_version` отправит уже клиент). Если же нет общего набора шифров, придёт оповещение - обычно `handshake_failure`, допустимо и `insufficient_security` (RFC 8446, разд. 4.1.1).

**Шаг 6: curl -v.** Одна команда показывает почти всё сразу:

- `ALPN: curl offers h2,http/1.1` и затем `server did not agree on a protocol`: мы не передали s_server список протоколов опцией `-alpn`, поэтому он ALPN не выбирает, и curl перешёл на HTTP/1.1 (урок 80);
- строки `TLSv1.3 (OUT)` и `(IN)` - сообщения рукопожатия в обе стороны: ClientHello, ServerHello, EncryptedExtensions, Certificate, CertificateVerify (`CERT verify`), Finished - ровно как в уроке 79;
- `SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / X25519 / id-ecPublicKey` - версия, набор шифров, группа обмена ключами и тип подписи сервера (здесь подпись ключом EC; у сервера с ключом RSA там будет `RSASSA-PSS`);
- блок `Server certificate`: кому выдан, сроки, `subjectAltName: host "www.lab.test" matched` - имя совпало, издатель и `SSL certificate verify ok`;
- после запроса `GET` в журнале видны два NewSessionTicket (урок 81): в TLS 1.3 сервер отправляет билеты сразу после рукопожатия, а curl показывает их, когда читает ответ.

**Шаг 7: рукопожатие в tshark.** Мы записали одно соединение curl, а curl по переменной `SSLKEYLOGFILE` записал журнал ключей. В нём пять строк: секреты рукопожатия и трафика для каждой стороны и секрет экспорта (урок 79). Во втором столбце вывода tshark - порт отправителя: `4433` - сервер, другой номер - клиент.

- **Без ключей** анализатор видит открытыми только ClientHello (со SNI `www.lab.test`, если не используется ECH, урок 82) и ServerHello. Всё остальное, включая сертификат сервера, - `Application Data`: в TLS 1.3 сертификат зашифрован, в отличие от TLS 1.2 (урок 79). `Change Cipher Spec` - сообщения совместимости, они не шифруются.
- **С ключами** tshark раскрывает EncryptedExtensions, Certificate, CertificateVerify и Finished сервера, Finished клиента, запрос `GET / HTTP/1.1` и два NewSessionTicket (сервер шлёт их сразу после рукопожатия, поэтому в записи они оказываются рядом с запросом - от прогона к прогону то раньше, то позже него), ответ `HTTP/1.0 200 ok` и закрывающие оповещения `close_notify` с обеих сторон. Опция `-o http.desegment_body:FALSE` нужна из-за s_server: он отвечает по HTTP/1.0 без заголовка Content-Length, и без неё анализатор ждал бы конца соединения, чтобы собрать тело ответа, и не показал бы ни ответ, ни close_notify сервера. Из расшифрованного сертификата можно даже вытащить имена: `www.lab.test,lab.test`.

Так выглядит отладка TLS в собственной системе: журнал ключей с клиента плюс запись трафика. С чужим трафиком так не выйдет: ключей у наблюдателя нет.

В конце `0`: пространство имён удалено.

## Безопасность: инструменты отладки - тоже риск

Принцип: **отладочные средства TLS снимают защиту, которую TLS даёт**, поэтому обращаться с ними нужно как с секретами.

Как защищаться:

- **журнал ключей - это ключ ко всему записанному трафику**: включать `SSLKEYLOGFILE` только на время отладки, на своей машине, и удалять файл сразу после; не оставлять переменную в профиле оболочки или в настройках службы;
- **не выкладывать** записи трафика и подробный вывод `curl -v` или s_client в открытый доступ, не вычистив их: там могут быть cookies, токены, заголовки `Authorization` и внутренние имена, а в полном выводе s_client - ещё и секреты сессии: в TLS 1.2 строка `Master-Key`, с которой запись этого соединения расшифровывается, в TLS 1.3 - `Resumption PSK` для возобновления сессии;
- **не "лечить" ошибки проверки** опцией `-k` (`--insecure`): правильное лечение - найти причину (цепочка, имя, срок, часы на машине) по выводу s_client и curl;
- **проверять цепочку сервера не браузером**, а s_client или curl с OpenSSL: браузер (и curl в Windows) может скрыть забытый промежуточный сертификат;
- **следить за сроками** автоматически (`openssl x509 -checkend` или мониторинг), чтобы сертификат не истёк внезапно: истёкший сертификат сразу ломает приложения и API, а с HSTS (урок 82) - и браузер, без возможности продолжить.

## Итог

- `openssl s_client -brief` показывает, что согласовано; `-showcerts` - какую цепочку прислал сервер; `-verify_return_error` заставляет обрывать соединение при ошибке проверки.
- `openssl x509` читает имена, назначение и сроки сертификата; `-checkend` удобен для мониторинга.
- Забытый промежуточный сертификат ломает curl с OpenSSL и приложения, хотя браузер может его не заметить; на сервер ставят полную цепочку без корня.
- Несовпадение версий даёт оповещение `protocol_version`, ошибки сертификата - код 60 у curl.
- `curl -v` показывает сообщения рукопожатия, согласованные параметры и проверку сертификата в одной команде.
- В TLS 1.3 без ключей анализатор видит только ClientHello и ServerHello; журнал ключей `SSLKEYLOGFILE` позволяет tshark расшифровать остальное. Журнал - секрет.

## Что почитать

- Ристич, "Bulletproof TLS and PKI": гл. 12, с. 417-421 (Examining Certificates, Examining Public Certificates); гл. 13, с. 452-459 (Connecting to TLS Services, Certificate Verification, Extracting Remote Certificates, Testing Protocol Support).
- `man 1 openssl-s_client`, `man 1 openssl-x509`, `man 1 openssl-verify`; `man 1 curl` (опции `-v`, `--cacert`, `--resolve`, переменная `SSLKEYLOGFILE`); `man 1 tshark`; документация Wireshark о расшифровке TLS (раздел TLS в Wireshark Wiki).
- RFC 5280, разд. 4.2.2.1 (Authority Information Access); RFC 9850 (формат журнала ключей SSLKEYLOGFILE, июль 2026).
