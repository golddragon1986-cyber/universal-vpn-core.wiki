[English](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik) · **Русский**　|　[Оглавление](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Русский)

# Проверка MikroTik перед установкой

Перед установкой проверьте архитектуру, свободное место и сеть. Сверьте требования к RouterOS с [последним релизом](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest). Если контейнер уже работает, проверьте [возможность обновления](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Обновление).

Подключитесь через WinBox из доверенной локальной сети. Для подтверждения настроек может понадобиться физический доступ к роутеру.

## 1. Сохраните рабочие настройки

1. В WinBox откройте **Files → Backup**. Задайте имя и пароль шифрования, скачайте файл `.backup` на компьютер. Сохраните сведения о роутере вместе с копией. [Инструкция MikroTik](https://manual.mikrotik.com/docs/getting-started/configuration-management/backup/).
2. Если контейнер уже установлен, скачайте [переносимую копию UvpnC](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Резервная-копия) с паролем. Сохраните отдельно пароли, данные подписок, прежний TAR и скрипты. Проверьте, что копии открываются.
3. Если нужна чистая установка, удалите старую установку только после проверок ниже. Используйте скрипт [установленного образа](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Отключение-и-удаление#migration). Не подключайте к новому образу старый том `/etc/mihomo`.

## 2. Проверьте устройство

Откройте **WinBox → New Terminal**. Следующие команды только показывают состояние роутера.

```routeros
/system/resource/print
/system/package/print where name=container
/system/device-mode/print
/disk/print detail
```

Проверьте `architecture-name` и `free-memory`. Значение `free-hdd-space` относится к внутренней памяти. Для внешнего диска проверьте свободное место, формат ext4 и доступность в **Files**. [Справка о дисках](https://manual.mikrotik.com/docs/hardware/disks/).

| Архитектура | Обычный образ | UPX |
|---|---|---|
| `arm` (ARMv7) | 256 МиБ на диске | 48 МиБ на диске и 96 МиБ ОЗУ |
| `arm64` | 320 МиБ на диске | 81 МиБ на диске и 192 МиБ ОЗУ |

**Для ARM64 нужны страницы памяти ядра 4 КиБ.** По одному названию архитектуры размер страницы определить нельзя.

В таблице приведены требования до автоматической загрузки. Если хватает места, берите обычный образ. UPX экономит место на диске, но может потребовать больше памяти во время работы.

## 3. Включите поддержку контейнеров

1. Если пакет `container` отсутствует или выключен, откройте **System → Packages → Check For Updates**. Выберите `container` для вашей RouterOS, нажмите **Enable → Apply Changes** и подтвердите перезагрузку. После загрузки у пакета не должно быть флага `X`. [Установка пакетов MikroTik](https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/packages/).
2. Если в `/system/device-mode/print` уже есть `container: yes` и `fetch: yes`, переходите к проверке сети. Иначе выполните команду ниже.

```routeros
/system/device-mode/update container=yes fetch=yes
```

Физически подтвердите изменение в отведённое время по подсказке RouterOS. Обычная программная перезагрузка отменит запрос. После перезапуска снова проверьте оба значения. [Как подтвердить изменение device mode](https://manual.mikrotik.com/docs/system-information-and-utilities/device-mode/).

## 4. Проверьте сеть и доступ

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

**Дальше** · [Установить одной командой](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest) или [выбрать диск и загрузить файлы вручную](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Ручная-установка).

---

[Все инструкции](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Русский)　·　[Установка из GitHub →](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest)
