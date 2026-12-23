[English](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik) · **Русский**　|　[Оглавление](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Русский)

# Проверка MikroTik перед установкой

**[Откройте пошаговую установку](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка)** для настройки с нуля. Эту памятку можно использовать для проверки уже настроенной RouterOS.

Подключитесь через WinBox из доверенной локальной сети. Для подтверждения настроек может понадобиться физический доступ к роутеру.

## 1. Сохраните рабочие настройки

1. В WinBox откройте **Files → Backup**. Задайте имя и пароль шифрования, скачайте файл `.backup` на компьютер. Сохраните сведения о роутере вместе с копией. [Инструкция MikroTik](https://manual.mikrotik.com/docs/getting-started/configuration-management/backup/).
2. Если контейнер уже установлен, скачайте [переносимую копию UvpnC](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Резервная-копия) с паролем. Сохраните отдельно пароли, данные подписок, прежний TAR и скрипты. Проверьте, что копии открываются.
3. Если нужна чистая установка, удалите старую установку только после проверок ниже. Используйте скрипт [установленного образа](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Отключение-и-удаление#migration). Не подключайте к новому образу старый том `/etc/mihomo`.

## 2. Проверьте пакет и разрешения

Вставьте блок целиком в **WinBox → New Terminal**. Он только читает настройки и выводит пять строк. [Пример и расшифровка каждого показателя](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка#preflight).

```routeros
{
  :local yn do={ :if ($1 = true) do={ :return "yes" } else={ :return "no" } }
  :local pkgOK ([:len [/system package find where name="container" and disabled=no]] > 0)
  :local ctOK [/system device-mode get container]
  :local ftOK [/system device-mode get fetch]
  :put ("architecture-name: " . [/system resource get architecture-name])
  :put ("free-hdd-space: " . ([/system resource get free-hdd-space] / 1048576) . " MiB")
  :put ("free-memory: " . ([/system resource get free-memory] / 1048576) . " MiB / total-memory: " . ([/system resource get total-memory] / 1048576) . " MiB")
  :put ("package.container: " . [$yn $pkgOK])
  :put ("device-mode: container=" . [$yn $ctOK] . " fetch=" . [$yn $ftOK])
}
```

- Если `package.container: no`, [установите или включите пакет](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка#package).
- Если в последней строке есть `container=no` или `fetch=no`, [разрешите нужные функции](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка#mode). Повторите проверку после перезагрузки.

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
| Порты и службы | Свободны TCP 19091 и 8443. Служба `www-ssl` должна быть выключена, порт — 443, сертификат — `none`. Список `available-from` можно оставить. Установщик сохранит его и разрешит HTTPS REST на порту 8443 только с IP контейнера. При удалении используйте сохранённый установщиком `04-uninstall.rsc`, чтобы вернуть исходный список. Если служба уже используется, сохраните действующий способ управления и остановитесь до устранения конфликта. |

Панель доступна по **HTTP** из `LAN`. Исключите гостевые и недоверенные интерфейсы из зоны доступа к панели. Не пробрасывайте порт 19091 в интернет. Для управления RouterOS установщик создаст отдельного пользователя и настроит HTTPS на порту 8443 с доступом от IPv4 контейнера (по умолчанию `172.31.41.2/32`).

**Если сеть `172.31.41.0/24` занята**, [задайте другую подсеть VETH](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Сеть-VETH#install) перед запуском загрузчика или скрипта 01. Планировщик RouterOS необязателен. При его отсутствии для последующей смены сети понадобится подтверждение в терминале.

## 4. Проверьте свободные ресурсы

Используйте первые три строки [короткой проверки](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка#preflight). Только для внешнего накопителя дополнительно посмотрите поле `free` в выводе `/disk/print detail`.

Сравните свободную ОЗУ (`free-memory`) с [замерами чистой установки](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка#ram) и [оценкой по сценарию и числу активных устройств](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка#ram-load).

На обеих архитектурах установщик проверяет **100 МиБ для полного образа** или **50 МиБ для UPX** на диске. Перед загрузкой полного образа нужно 48 МиБ свободной ОЗУ на ARMv7 и 60 МиБ на ARM64. Для UPX нужно 100 и 120 МиБ соответственно. [Таблица требований](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка#choose) · [Дополнительные клиенты](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка#extra-clients).

> **При установке на внешний накопитель** используйте ext4 и стабильное питание. После переподключения может измениться путь к тому. Перед запуском сверьте идентификатор (`fs-uuid`) и исходный каталог. [Проверка диска](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка#storage).

[Установить через меню](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка#command) · [Ручная установка](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Ручная-установка)

---

[Все инструкции](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Русский)　·　[Установка из GitHub →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка#command)
