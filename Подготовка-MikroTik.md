[English](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik) · **Русский**　|　[Оглавление](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Русский)

# Проверка MikroTik перед установкой

**[Откройте пошаговую установку](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка)** для настройки с нуля. Эту памятку можно использовать для проверки уже настроенной RouterOS.

Подключитесь через WinBox из доверенной локальной сети. Для подтверждения настроек может понадобиться физический доступ к роутеру.

## 1. Сохраните рабочие настройки

1. В WinBox откройте **Files → Backup**. Задайте имя и пароль шифрования, скачайте файл `.backup` на компьютер. Сохраните сведения о роутере вместе с копией. [Инструкция MikroTik](https://manual.mikrotik.com/docs/getting-started/configuration-management/backup/).
2. Если контейнер уже установлен, скачайте [переносимую копию UvpnC](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Резервная-копия) с паролем. Сохраните отдельно пароли, данные подписок, прежний TAR и скрипты. Проверьте, что копии открываются.
3. Если нужна чистая установка, удалите старую установку только после проверок ниже. Используйте скрипт [установленного образа](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Отключение-и-удаление#migration). Не подключайте к новому образу старый том `/etc/mihomo`.

## 2. Проверьте пакет и разрешения

Выполните команды в **WinBox → New Terminal**.

```routeros
/system/package/print where name="container"
/system/device-mode/print
```

- Пакет `container` должен быть установлен и включён. Если его нет или стоит флаг `X`, [установите или включите пакет](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка#package).
- В режиме устройства нужны `container: yes` и `fetch: yes`. Если они отключены, [включите функции и подтвердите изменение на роутере](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка#mode). После перезагрузки проверьте настройки повторно.

<a name="access"></a>

## 3. Проверьте сеть и доступ

```routeros
/system/clock/print
/interface/list/member/print
/ip/address/print
/ip/dns/print
/ip/service/print detail where name=www-ssl
/ip/route/print where dst-address="172.31.41.0/24" or dst-address="198.18.0.0/16"
```

| Что проверить | Что должно быть до установки |
|---|---|
| `LAN` | В списке есть активный клиентский интерфейс с IPv4-адресом роутера. Например, если адрес назначен мосту, в `LAN` должен быть сам мост. |
| `WAN` | В списке есть интерфейс выхода в интернет. |
| DNS и время | В `servers` или `dynamic-servers` есть работающий IPv4-сервер DNS вне роутера и контейнера. Время выставлено верно. Для автоматической установки роутеру нужен доступ к GitHub по HTTPS. |
| Сети | Подберите свободную служебную подсеть VETH. По умолчанию это `172.31.41.0/24`. Для FakeIP освободите `198.18.0.0/16`. Учитывайте также пересечения с локальными сетями и VPN. |
| Порты и службы | Свободны TCP 19091 и 8443. Служба `www-ssl` выключена, порт 443, сертификат `none`, ограничений по адресам нет. Если служба уже используется, сохраните действующий способ управления и остановитесь до устранения конфликта. |

Панель доступна по **HTTP** из `LAN`. Исключите гостевые и недоверенные интерфейсы из зоны доступа к панели. Не пробрасывайте порт 19091 в интернет. Для управления RouterOS установщик создаст отдельного пользователя и настроит HTTPS на порту 8443 с доступом от IPv4 контейнера (по умолчанию `172.31.41.2/32`).

**Если сеть `172.31.41.0/24` занята**, [задайте другую подсеть VETH](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Сеть-VETH#install) перед запуском загрузчика или скрипта 01. Планировщик RouterOS необязателен. При его отсутствии для последующей смены сети понадобится подтверждение в терминале.

## 4. Проверьте свободные ресурсы

```routeros
/system/resource/print
/disk/print detail
```

Сверьте `architecture-name`, `free-hdd-space` и `free-memory` с [таблицей выбора образа](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка#choose). Если внутри свободно больше 80 МиБ и свободной ОЗУ больше 200 МиБ, можно выбрать UPX. Для ARM64 на диске нужно минимум 81 МиБ. Если подходящий образ не помещается внутри, нужен внешний носитель ext4 с доступом на запись.

> **При установке на внешний накопитель** используйте ext4 и стабильное питание. После переподключения может измениться путь к тому. Перед запуском сверьте идентификатор (`fs-uuid`) и исходный каталог. [Проверка диска](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка#storage).

[Перейти к установке](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка#command) · [Установить из последнего релиза](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest)

---

[Все инструкции](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Русский)　·　[Установка из GitHub →](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest)
