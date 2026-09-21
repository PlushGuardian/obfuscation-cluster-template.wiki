# Links to original instruction
https://youtu.be/ggSyF1SVFr4?si=eA8OtTmSwnEjEEZ9

https://github.com/ServerTechnologies/proxy-via-russian-cdn

# Prerequisites

## VPS 
VPS на операционной системе Linux Ubuntu 24

VPS можно арендовать на сайте
https://fornex.com/c/ftsg5x/

Или здесь
https://secure.veesp.com/

Или поискать VPS здесь
https://hostinghub.ru/vps-search

### VPS OS

Ваш VPS должен быть на ОС Ubuntu 24 (подойдет любая версия Ubuntu, начинающаяся с числа 24, например, 24.04)

Указать ОС вашего VPS можно либо на этапе оформления заказа VPS, либо на экране управления вашим VPS в аккаунте сервиса, у которого вы приобрели VPS, например,
https://secure.veesp.com/

## Домен

[Что такое DNS](https://boicetech.com/what-is-dns-explained/)

[Как изменить DNS-записи](https://boicetech.com/change-dns-records/)

Можно зарегистрировать у любого регистратора, главное — проверьте, что есть возможность редактировать DNS-записи

Подходящий вариант, где можно зарегистрировать домен
https://www.reg.ru/domain/new/

При оформлении заказа будьте внимательны: закрывайте рекламные баннеры, отключайте ненужные и лишние услуги перед тем, как перейти к экрану оплаты - сайт очень навязчиво продает дополнительные услуги!

Важно! При регистрации домена .ru, .рф и .su сайт регистратора потребует идентифицироваться через ваш аккаунт на гослуслугах. Если вы не хотите этого делать, выбирайте любой другой домен

Также имейте в виду, что при регистрации домена у вас попросят заполнить личную информацию. На сайте www.reg.ru это включает: 
- Фамилия
- Имя
- Страна проживания
- Город и район
- Почтовый индекс
- Адрес проживания

Важно! После регистрации домена ваши данные (указанные номер телефона и адрес электронной почты) будут публично видны на сервисе Whois, если туда ввести ваш домен

## CDN-сервис

Можно использовать практически любой CDN-сервис, но не все сервисы работают стабильно.

### Yandex Cloud

Создайте аккаунт в Yandex Cloud
https://console.yandex.cloud/

## HTML-файл для сайта

Можно создать с помощью нейросетей.

# Connect to your VPS from Ubuntu terminal

Open the terminal application on your Linux desktop.
Type the following command:

**ssh username@VPS_IP_address**

The default username is usually root, which is the administrator account.

Example

**ssh root@192.168.1.5**
