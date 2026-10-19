# 1. Вступление

Данная инструкция детально описывает процесс создания VPN на собственном виртуальном сервере через сервис CDN.

Инструкция подойдет в том числе тем, кто не разбирается в технических темах и никогда не работал в командной строке.

## 1.1. Ссылки на оригинальную инструкцию

Большое спасибо авторам оригинальной инструкции! Я захотела более детально описать тот способ, о котором они рассказали, и использовала их инструкцию как основу.

Ссылки на оригинал:

- [Видео-инструкция на Youtube](https://www.youtube.com/watch?v=CMccuV5Q7AE)
- [Текстовая инструкция на GitHub](https://github.com/ServerTechnologies/proxy-via-russian-cdn)

## 1.2. Как работает этот метод обхода блокировок

Изначально XHTTP для передачи данных использовал HTTP-метод POST, но этот метод заблокирован практически у всех CDN-сервисов. [31 января 2026 года в ядро Xray](https://github.com/XTLS/Xray-core/releases/tag/v26.1.31) была добавлена функция, благодаря которой XHTTP [смог использовать другие HTTP-методы для передачи данных](https://github.com/XTLS/Xray-core/pull/5414). За выбор метода теперь отвечает функция «uplinkHTTPMethod».

## 1.3. Апдейты

Здесь будут появляться все апдейты к данному методу обхода блокировок, которые будут появляться после релиза этой инструкции. Если у вас появились проблемы с инструкцией или что-то не работает после того, как вы все сделали, вы можете написать мне на [почту](ВСТАВИТЬССЫЛКУ). Помощь не гарантирую, но обратная связь поможет мне улучшить инструкцию и искать улучшения этого метода, если он перестанет работать.

# 2. Предварительные условия

Чтобы воспользоваться этим методом обхода блокировок, вам необходимо следующее:

- Иметь доступ к командной строке (см. раздел 2.1)
- Арендовать VPS на операционной системе Ubuntu 24 (см. раздел 2.2)
- Зарегистрировать домен и добавить поддомен (см. раздел 2.3)
- Создать HTML файл для сайта (см. раздел 2.4)
- Зарегистрировать Аккаунт в CDN-сервисе (см. раздел 2.5)

## 2.1. Командная строка

Чтобы воспользоваться данной инструкцией, понадобится командная строка, чтобы вводить в нее указанные команды.

На данный момент в инструкции включены команды для следующих операционных систем:
- Ubuntu (команды проверялись на Ubuntu 26.04 и Ubuntu 24.04)

Если ваше устройство (персональный компьютер или ноутбук) использует ОС Windows, вы можете установить WSL (подсистема Windows для Linux). Это позволит вам скачивать и использовать любой дистрибутив Linux.

## 2.1.1. Установка WSL и Ubuntu

В разработке

## Аренда VPS 
VPS на операционной системе Linux Ubuntu 24

VPS можно арендовать на следующих веб-сервисах: [Fornex](https://fornex.com/c/ftsg5x/), [Landvps](https://landvps.ru/pricing/virtual-servers/), [Veesp](https://secure.veesp.com/) и тд

Или поискать VPS здесь
https://hostinghub.ru/vps-search

### Выбор операционной системы VPS

Ваш VPS должен быть на ОС Ubuntu 24 (подойдет любая версия Ubuntu, начинающаяся с числа 24, например, 24.04)

Указать ОС вашего VPS можно либо на этапе оформления заказа VPS, либо на экране управления вашим VPS в аккаунте сервиса, у которого вы приобрели VPS, например,
https://secure.veesp.com/

### Настройка подключения к VPS

Я тут описала подключение с устройства на VPS. А ssh-server на VPS мы устанавливаем с сайта арендующего сервиса?

Устанавливаем SSH, с помощью которого мы будем подключаться к нашему VPS.

Заходим в терминал Ubuntu на вашем устройстве и выполняем следующие команды (здесь и далее команды для Linux ОС (например, Ubuntu) будут начинаться с символа $):

1. Проверяем, установлен ли SSH

    ``` bash
    ssh -V
    ```

    Если видите аналогичный вывод в терминале, значит, установка не требуется, и нужно перейти к следующему разделу.

    ``` console
    OpenSSH_10.2p1 Ubuntu-2ubuntu3.6, OpenSSL 3.5.5 27 Jan 2026
    ```

    Если в консоль не вывелась версия ssh, переходим к шагу 2.

2. Устанавливаем SSH клиент

    Клиент будет отправлять запросы нашему серверу.

    ``` bash
    sudo apt update
    sudo apt install openssh-client
    ```

    Возвращаемся к шагу 1, чтобы проверить, успешно ли был установлен ssh.

### Настройка безопасности VPS

Добавить инфу из этой статьи https://xtls.github.io/en/document/level-0/ch04-security.html

Для обеспечения безопасности вашего VPS рекомендуется отключить возможность подключаться по SSH к root пользователю сервера.

1. Открываем Ubuntu на вашем устройстве и вводим команду, чтобы подключиться к root пользователю VPS по SSH

    ``` bash
    ssh root@vps_ip_address
    ```
   
    Первоначально единственным пользователем сервера будет root - аккаунт администратора вашего сервера. После знака @ необходимо указать IP адрес вашего VPS сервера (можно посмотреть на сайте, где вы арендуете VPS). 

    **Пример:**

    ``` bash
    ssh root@192.168.1.5
    ```

    После успешного подключения строка консоли будет начинаться с `root@hostname:~$`
   
2. Создаем нового пользователя

    Теперь команды вводятся на сервере. Все дальнейшие действия будут выполняться из-под этого пользователя. Можете назвать его как хотите. В дальнейших командах этой инструкции будет использовано имя vpsadmin

    ``` bash
    adduser username
    ```
   
    **Пример:**

    ``` bash
    adduser vpsadmin
    ```
   
    Консоль запросит ввести пароль. Запишите его куда-то, чтобы не забыть. Вводим пароль два раза.

    Далее консоль попросит заполнить данные о вас (имя, номер комнаты, рабочий телефон, домашний телефон, другое). Все пункты можно пропустить и оставить пустыми, нажимая `enter`. Консоль спросит у вас, верно ли вы заполнили информацию (`Is the information correct? [Y/n]`). Значение по умолчанию - Y, так что можно просто кликнуть `enter`. 

3. Выдаем созданному пользователю root-права, чтобы он мог выполнять любые необходимые нам команды на сервере (команды, которым требуются административные права, будут начинаться со слова `sudo`)

    ``` bash
    usermod -aG sudo vpsadmin
    ```
   
4. Переключаемся на созданного пользователя. Команды на сервере мы будем писать из-под него.

    ``` bash
    sudo su - vpsadmin
    ```

    Если все правильно, теперь строка консоли будет начинаться с `vpsadmin@hostname:~$`
   
5. Проверяем, что все работает правильно, и созданный пользователь имеет root-права

    ``` bash
    sudo ls -la /root
    ```

    Если видите схожий текст, значит, что-то пошло не так. 

    ``` console
    vpsadmin is not in the sudoers file
    ```

6. Создаем файл дополнительного конфига sshd, в который мы запишем настройки, которые сделают наш сервер более защищенным

    ``` bash
    sudo touch /etc/ssh/sshd_config.d/config_name.conf
    ```

    **Пример:**

    Мы будем использовать имя secure, но вы можете выбрать любое.

    ``` bash
    sudo touch /etc/ssh/sshd_config.d/secure.conf
    ```

7. Заполняем файл конфига указанными строками

    ``` bash
    sudo nano /etc/ssh/sshd_config.d/secure.conf
    ```

    Чем случайнее будет порт, тем лучше. Значения от до 

    ``` yaml
    Port 7521
    PermitRootLogin no
    ```

    Иногда после нажатия `ctrl o` nano просит подтвердить название файла. Просто нажимаем `enter`.

    Перезапускаем sshd, чтобы новый конфиг вошел в силу.

    ``` bash
    sudo systemctl daemon-reload
    sudo systemctl restart ssh.socket
    ```

    Проверяем, что sshd работает и использует настройки из нового конфига.

    ``` bash
    sudo systemctl status sshd
    ```

    Внизу консольного вывода вы должны увидеть строчки, где указан написанный нами в конфиге порт 7521.

    ``` console
    Oct 13 10:12:01 vps-wg-juvl systemd[1]: Starting ssh.service - OpenBSD Secure Shell server...
    Oct 13 10:12:01 vps-wg-juvl sshd[141864]: Server listening on 0.0.0.0 port 9145.
    Oct 13 10:12:01 vps-wg-juvl systemd[1]: Started ssh.service - OpenBSD Secure Shell server.
    Oct 13 10:12:01 vps-wg-juvl sshd[141864]: Server listening on :: port 9145.
    ```

8. Устанавливаем firewall

    ``` bash
    ufw version
    ```

    Если ufw установлен, вы увидите примерно такой вывод в консоли:

    ``` console
    ufw 0.36.2
    Copyright 2008-2023 Canonical Ltd.
    ```

    Если ufw не установлен, делаем это следующей командой:

    ``` bash
    sudo apt update
    sudo apt install ufw
    ```

    Проверяем, что ufw поддерживает IPv6

    ``` bash
    sudo nano /etc/default/ufw
    ```

    - Если есть строка `IPV6=yes`, закрываем файл нажатием `ctrl x`. 
    - Если есть строка `IPV6=no`, меняем ее на `IPV6=yes`, сохраняем файл нажатием `ctrl o` и закрываем файл нажатием `ctrl x`.

    Устанавливаем политику ufw по умолчанию

    ``` bash
    sudo ufw default deny incoming
    sudo ufw default allow outgoing
    ```

    // Разрешаем подключения к порту, к которому мы подключаемся с клиента к серверу через ssh, который мы указали в конфиге sshd на сервере.

    Разрешаем подключения по ssh.

    ``` bash
    sudo ufw limit 7521/tcp
    ```

    Проверяем, какие правила добавлены на сервер

    ``` bash
    sudo ufw show added
    ```

    Активируем ufw

    ``` bash
    sudo ufw enable
    ```

    Проверяем работу и правила ufw

    ``` bash
    sudo ufw status verbose
    ```

## Регистрация домена

[Что такое DNS](https://boicetech.com/what-is-dns-explained/)

[Как изменить DNS-записи](https://boicetech.com/change-dns-records/)

Можно зарегистрировать у любого регистратора, главное — проверьте, что есть возможность редактировать DNS-записи

Подходящий вариант, где можно зарегистрировать домен
https://www.reg.ru/domain/new/

При оформлении заказа будьте внимательны: закрывайте рекламные баннеры, отключайте ненужные и лишние услуги перед тем, как перейти к экрану оплаты - сайт очень навязчиво продает дополнительные услуги!

‼️<ins>**ВАЖНО**</ins>‼️ При регистрации домена .ru, .рф и .su сайт регистратора потребует идентифицироваться через ваш аккаунт на гослуслугах. Если вы не хотите этого делать, выбирайте любой другой домен

Также имейте в виду, что при регистрации домена у вас попросят заполнить личную информацию. На сайте www.reg.ru это включает: 
- Фамилия
- Имя
- Страна проживания
- Город и район
- Почтовый индекс
- Адрес проживания

‼️<ins>**ВАЖНО**</ins>‼️ После регистрации домена ваши данные (а конкретно, номер телефона и адрес электронной почты, которые вы указали) будут публично видны на сервисе Whois (например, [здесь](https://www.whois.com/) или [здесь](https://who.is/whois), таких сайтов много), если туда ввести ваш домен. Некоторые регистраторы позволяют бесплатно скрыть эти данные, некоторые предлагают эту услугу за небольшую плату (например, на сервисе reg.ru это стоило 243 рубля в год на момент написания этого текста. При этом, reg.ru скрывает ваши данные от внешних whois, но у себя в [сервисе whois](https://www.reg.ru/whois) публично отображает ваши данные, только если вы ему не заплатите, чтобы их скрыть)

### Добавление поддомена

## Создание HTML-файла для сайта

Можно создать с помощью нейросетей.

Пример html-файла

``` html
<!DOCTYPE html>
<html lang="">
  <!-- Text between angle brackets is an HTML tag and is not displayed.
        Most tags, such as the HTML and /HTML tags that surround the contents of
        a page, come in pairs; some tags, like HR, for a horizontal rule, stand
        alone. Comments, such as the text you're reading, are not displayed when
        the Web page is shown. The information between the HEAD and /HEAD tags is
        not displayed. The information between the BODY and /BODY tags is displayed.-->
  <head>
    <title>Enter a title, displayed at the top of the window.</title>
  </head>
  <!-- The information between the BODY and /BODY tags is displayed.-->
  <body>
    <h1>Enter the main heading, usually the same as the title.</h1>
    <p>
      Be <b>bold</b> in stating your key points. Put them in a list:
    </p>
    <ul>
      <li>The first item in your list</li>
      <li>The second item; <i>italicize</i> key words</li>
    </ul>
    <p>Improve your image by including an image.</p>
    <p>
      <img
        src="https://i.imgur.com/SEBww.jpg"
        alt="A Great HTML Resource"
      />
    </p>
    <p>
      Add a link to your favorite
      <a href="https://www.dummies.com/">Web site</a>. Break up your
      page with a horizontal rule or two.
    </p>
    <hr />
    <p>
      Finally, link to <a href="page2.html">another page</a> in your own
      Web site.
    </p>
    <!-- And add a copyright notice.-->
    <p>&#169; Wiley Publishing, 2011</p>
  </body>
</html>
```

## Регистрация аккаунта в CDN-сервисе

Можно использовать практически любой CDN-сервис, но не все сервисы работают стабильно.

### Yandex Cloud

Создайте аккаунт в Yandex Cloud
https://console.yandex.cloud/

## Установка/обновление Xray-core

Официальный сайт проекта - документация по установке
https://xtls.github.io/en/document/install.html 

Officially maintained Linux installation script
https://github.com/XTLS/Xray-install 

Latest Release
https://github.com/XTLS/Xray-core/releases/tag/v26.3.27 

### Установка xray-core
https://xtls.github.io/en/document/level-0/ch07-xray-server.html

Скачали скрипт для установки xray 

`$ wget https://github.com/XTLS/Xray-install/raw/main/install-release.sh`

Установили xray

`$ sudo bash install-release.sh`

Удалили сккрипт

`$ rm install-release.sh`

Проверили версию xray 

`$ xray version`

Удостоверились, что установлена версия позже необходимой версии для того, чтобы этот метод работал

# Инструкция

## Подключение к VPS

Для установки необходимых утилит, настройки их конфигурации и создания файлов на сервере необходимо подключиться к VPS.

### Через SSH

1. Заходим в терминал Ubuntu на вашем устройстве.

2. Подключаемся по SSH к конкретному порту VPS, который указали на шаге ДОПОЛНИТЬ этой инструкции.

    `ssh -p port_number username@vps_ip_address`

    Пример:

    `ssh -p 555 james@192.168.1.5`

###  На сервисе аренды VPS

Если у вас не получается подключиться к VPS по SSH, на некоторых сервисах аренды (например, [Veesp](https://secure.veesp.com/)) есть возможность прямо с сайта открыть консоль, в которой будет установлено подключение к вашему виртуальному серверу. 

При попытке подключиться спрашивает login - введите root, и пароль - введите root-пароль, указанный в информации о вашем VPS на сервисе, где вы его арендовали.

## Nginx

Официальная документация https://nginx.org/en/docs/

Nginx Web Server / Directory Structure https://wiki.debian.org/Nginx/DirectoryStructure?pow_referer=


### Установка Nginx

1. Обновляем пакеты Ubuntu перед установкой nginx (можете пропустить этот шаг, если уже запускали эту команду сегодня)

    `$ sudo apt update && sudo apt upgrade`

2. Устанавливаем nginx

    `$ sudo apt install nginx`

3. Разрешаем портам, которые используются nginx (по умолчанию это порты 80 и 443), проходить через firewall

    `$ sudo ufw allow 'Nginx Full'`

4. Открываем ссылку с ip вашего сервера в браузере, чтобы проверить, корректно ли работает nginx

    `http://your_vps_ip:80`

    Если вы видите подобную страницу, значит, все работает правильно.

    <img width="533" height="222" alt="image" src="https://github.com/user-attachments/assets/2705974b-bfe5-4e5c-91e2-116eeb0791ac" />

### Создание веб-сайта

Создаем бэкап файлов 

``` 
$ sudo cp /var/www/html/index.nginx-debian.html /var/www/html/index.nginx-debian.html.bak
$ sudo cp /var/www/html/index.html /var/www/html/index.html.bak
```

Переименовываем файл стандартной заглушки Nginx в index.html

`$ sudo mv /var/www/html/index.nginx-debian.html /var/www/html/index.html`

Меняем содержимое файла index.html на html код своего сайта (пункт ДОПОЛНИТЬ этой инструкции)

`$ sudo vim /var/www/html/index.html`

Проверяем конфигурацию и перезагружаем nginx (тут это обязательно?)

```
$ sudo nginx -t
$ sudo systemctl restart nginx
```

Grant read permissions to other users for this file: 

`$ sudo chmod -R a+r /var/www/html/index.html`

Проверила, что у файла есть нужные разрешения 

`$ ls -l`

#### Old ver

Создаем директорию, в которой будут находиться файлы для нашего веб-сайта

Например, выбираем путь /var/www/our-webpage

<ins>**ВАЖНО!**</ins> Чтобы nginx видел файлы вашего сайта, не используйте директорию /home/user_name. Nginx располагает правами читать файлы в корне (путь /), но не способен получить доступ к файлам в директории вашего пользователя. Вы можете выбрать другой путь для вашего сайта, главное, чтобы он не использовал директорию /home/user_name (или /root для root пользователя).

Создаем в директории нашего сайта файл index.html

`/var/www/our-webpage$ touch index.html`

Содержимое файла вы можете сделать каким угодно под себя (например, сгенерировать с помощью генеративного ИИ).

ПОменять vim на nano
Управление nano
save (ctrl+o) and exit (ctrl+x)

`/var/www/your-webpage$ vim index.html`

Вставляем html код из созданного в пункте ДОПОЛНИТЬ файла your-webpage.html (Как вставить?)

Grant read permissions to other users for this file:
$ chmod -R a+r index.html

Проверила, что у файла есть нужные разрешения
$ ls -l

### Изменение конфига Nginx

Делаем бэкап конфига

`$ sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.bak`

Меняем содержимое конфига на указанный текст

`$ sudo vim /etc/nginx/sites-available/default`

Нам необходимо поменять 
- $fullchainpath
- $privkeypath
- $secretpath - доп путь нашего сайта, например https://our_domain.com/secret/path 
- Порт 8080 на любой другой, который не занят

```
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;

    location /.well-known/acme-challenge/ {
        root /var/www/html;
    }

    location / {
        return 301 https://\$host\$request_uri;
    }
}

server {
    listen 443 ssl http2 default_server;
    listen [::]:443 ssl http2 default_server;
    server_name _;
    ssl_certificate  $fullchainpath;
    ssl_certificate_key  $privkeypath;

    location = /health {
        default_type application/json;
        return 200 '{"status":"ok","service":"media-gateway","version":"4.2.1"}';
    }

    location $secretpath {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host \$host;
        proxy_set_header Connection "";
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_buffering off;
        proxy_request_buffering off;
        proxy_cache off;
        proxy_read_timeout 600s;
        proxy_send_timeout 600s;
        proxy_buffer_size 32k;
        proxy_buffers 8 32k;
        client_max_body_size 0;
        add_header X-Accel-Buffering no always;
        add_header Cache-Control "no-store, no-transform" always;
        access_log /var/log/nginx/xhttp_access.log;
    }

    location / {
        root /var/www/html;
        index index.html;
        try_files $uri $uri/ =404;
    }
}
```

Проверяем конфигурацию и перезагружаем nginx

```
$ sudo nginx -t
$ sudo systemctl restart nginx
```

#### Old ver

Сделала бэкап конфига
`$ sudo cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak`

Поменяла конфиг

`$ sudo vim /etc/nginx/nginx.conf`

Внутрь http {} добавила 

```
      server {
              listen 80;
              server_name your_domain;
              root /var/www/your_webpage;
              index index.html;
      }
```

Проверила, что конфиг корректен
`$ sudo nginx -t`

Перезагрузила nginx
`$ sudo systemctl reload nginx`

Зашла в браузере на домен проверить, что изменения работают правильно

`http://your-domain:80`

### Регистрируем SSL сертификат для сайта, чтобы на него можно было заходить по https

Installing acme.sh

Run the installation script

`$ wget -O - https://get.acme.sh | sh`

Make the acme.sh command effective

`$ . .bashrc`

Enable auto-upgrade for acme.sh

`$ acme.sh --upgrade --auto-upgrade`

Testing Certificate Issuance

The command to test certificate issuance is as follows (This article uses ECC certificates as an example, because nowadays, there is really no reason not to use them)

Здесь нам надо поменять
- subdomain.yourdomain.com на ваш домен
- /home/vpsadmin/www/webpage на root вашего сайта (директория где лежат файлы сайта на сервере)

`$ acme.sh --issue --server letsencrypt_test -d subdomain.yourdomain.com -w /home/vpsadmin/www/webpage --keylength ec-256`

Если результат проверки успешен, продолжаем (будет зеленая надпись Cert success) (внимательно обращайте внимание на надписи красного цвета, если они есть! Значит, проверка не прошла)

Если проверка не успешна, можем использовать ту же команду, добавив в конец --debug, чтобы подробнее прочитать о возникшей проблеме

`$ acme.sh --issue --server letsencrypt_test -d subdomain.yourdomain.com -w /home/vpsadmin/www/webpage --keylength ec-256 --debug`

apply for the official certificate. The --force parameter means to manually (forcefully) update the certificate before the existing certificate expires. Although the certificate we applied for from the "Test Server" in the previous step cannot be used directly, it has not yet expired, so this parameter is needed.

```
$ acme.sh --set-default-ca --server letsencrypt
$ acme.sh --issue -d subdomain.yourdomain.com -w /home/vpsadmin/www/webpage --keylength ec-256 --force
```

After the certificate application is complete, it needs to be installed. Install it to the specified location and reference it in the configuration file:

`$ acme.sh --installcert -d subdomain.yourdomain.com --cert-file /path/to/installation/cert.crt --key-file /path/to/installation/cert.key --fullchain-file /path/to/installation/fullchain.crt --ecc`

Например, мы хотим хранить файлы сертификата в папке /etc/xray/cert/your_domain, где your-domain - домен, на который вы получили сертификат


```
$ sudo mkdir /etc/xray/cert/your_domain
$ acme.sh --installcert -d your_domain --cert-file /etc/xray/cert/your_domain/cert.crt --key-file /etc/xray/cert/your_domain/cert.key --fullchain-file /etc/xray/cert/your_domain/fullchain.crt --ecc

```

Как посмотреть пути к сертификатам?

Указываем пути в конфиге nginx

`$ vim /etc/nginx/sites-available/default` 

Добавляем в конфиг 2 строчки

<pre>
      server {
              listen 443 ssl http2 default_server;
              listen [::]:443 ssl http2 default_server;

              server_name _;

              <b>ssl_certificate /etc/xray/cert/your_domain/fullchain.crt;</b>
              <b>ssl_certificate_key /etc/xray/cert/your_domain/cert.key;</b>
      }
</pre>

Проверила, что конфиг корректен
`$ sudo nginx -t`

Перезагрузила nginx
`$ sudo systemctl reload nginx`

Зашла в браузере на домен проверить, что изменения работают правильно. Важно! Тестируйте сайт в режиме инкогнито (например, режим инкогнито в Google Chrome)

`https://your-domain`

#### Old ver

certbot

Устанавливаем certbot

apt install snapd -y
snap install --classic certbot
ln -s /snap/bin/certbot /usr/local/bin/certbot
certbot certonly --nginx

Регистрируем SSL сертификат для домена

Настраиваем автоматическое продление сертификата для этого домена

После создания сертификата в терминале будут написаны два пути. Их нужно будет добавить в конфиг nginx. Также их можно посмотреть по команде

`$ sudo certbot certificates`

Редактируем конфиг nginx

`$ sudo vim /etc/nginx/nginx.conf`

Добавляем три строчки

<pre>
      server {
              listen 80;
              <b>listen 443;</b>
              server_name your_domain;
              root /var/www/your_webpage;
              index index.html;
              <b>ssl_certificate /etc/letsencrypt/live/your_domain/fullchain.pem;</b>
              <b>ssl_certificate_key /etc/letsencrypt/live/your_domain/privkey.pem;</b>
      }
</pre>

Проверила, что конфиг корректен

`$ sudo nginx -t`

Перезагрузила nginx

`$ sudo systemctl reload nginx`

Разрешила порт 443 на ufw (нужно ли?)

Зашла в браузере на домен проверить, что изменения работают правильно

Сначала проверяем специальную страницу

`https://your-domain/health`

Если видим такой вывод на странице, значит, сервер работает

`{"status":"ok","service:"media-gateway","version":"4.2.1"}`

Теперь мы можем попробовать зайти на

`https://your-domain`
