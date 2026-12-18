**Русский** · [English](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik)　|　[Оглавление](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Home)

# Подготовка MikroTik к установке UvpnC 0.8b

[Главная](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Home) · [Автоматическая установка](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка) · [Ручная установка](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Ручная-установка)

Скрипты 0.8b рассчитаны на **RouterOS 7.25.x** и архитектуры `arm` и `arm64`. Работайте через WinBox из доверенной локальной сети. Заранее предусмотрите перерыв связи и физический доступ к роутеру.

> **Перед установкой**
>
> Эта страница для новой установки. Если работает штатная 0.77b, сначала выберите [обновление без переустановки](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Обновление). Для более ранних и нестандартных версий подготовьте чистую установку. Сначала пройдите проверки в разделах 2–4.

## 1. Сохраните рабочие настройки

1. В WinBox откройте **Files → Backup**, задайте имя, например `before-uvpnc-08`, и пароль шифрования. Скачайте файл `.backup` на компьютер. Запишите версию RouterOS и сохраните пароль отдельно. [Инструкция MikroTik по резервному копированию](https://manual.mikrotik.com/docs/getting-started/configuration-management/backup/).
2. Если UvpnC уже установлен, отдельно сохраните [копию панели](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Резервная-копия), прежний TAR и скрипты. В панели Rust выберите **Переносимая, с паролем**. Копия для текущего тома зависит от ключа на этом томе. Запишите адреса подписок, сценарии, правила, DNS и назначения клиентов. Храните эти сведения в защищённом месте.
3. Только если выбрали чистую установку взамен существующей, удалите старую версию **её собственным скриптом**. Сверьтесь с инструкциями для [0.77b](https://github.com/golddragon1986-cyber/universal-vpn-core/blob/v0.8b/version/0.77b/universal-vpn/README.md) и [0.76b](https://github.com/golddragon1986-cyber/universal-vpn-core/blob/v0.8b/version/0.76b/universal-vpn/README.md). Подключать старый том `/etc/mihomo` при чистой установке нельзя.

## 2. Проверьте устройство

Откройте **WinBox → New Terminal**. Следующие команды только показывают состояние роутера.

```routeros
/system/resource/print
/system/package/print where name=container
/system/device-mode/print
/disk/print detail
```

В первой выдаче найдите `version`, `architecture-name`, `free-memory` и `free-hdd-space`. Последнее значение показывает свободное место во внутренней памяти. Для внешнего диска проверьте `free`, `fs=ext4` и точку монтирования в выводе `/disk/print detail`. Диск должен разрешать запись и отображаться в **Files**. [Справка MikroTik о дисках](https://manual.mikrotik.com/docs/hardware/disks/).

| Значение `architecture-name` | Вариант UvpnC | Свободно до автоматической загрузки обычного образа | Свободно до автоматической загрузки UPX |
|---|---|---:|---:|
| `arm` | ARMv7, 32 бита | 256 МиБ на диске | 48 МиБ на диске и 96 МиБ ОЗУ |
| `arm64` | ARM64, 64 бита | 320 МиБ на диске | 81 МиБ на диске и 192 МиБ ОЗУ |

**Для обоих образов ARM64 размер страницы памяти ядра должен быть 4 КиБ.** Варианты с 16 или 64 КиБ не поддерживаются. Если размер страницы неизвестен, уточните его для своей модели и версии ядра. Значение `arm64` само по себе этого не показывает.

При достаточном месте выбирайте обычный образ. UPX экономит место на диске, но может потребовать больше ОЗУ во время работы. Для [ручной установки](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Ручная-установка) указаны отдельные пороги после копирования файлов.

## 3. Включите поддержку контейнеров

1. Если пакет `container` отсутствует или выключен, откройте **System → Packages → Check For Updates**. Выберите `container` для установленной версии RouterOS, нажмите **Enable → Apply Changes** и подтвердите перезагрузку. После загрузки у пакета должна появиться версия без флага `X`. [Установка пакетов MikroTik](https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/packages/).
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

**Дальше** · [Установить одной командой](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка) или [выбрать диск и загрузить файлы вручную](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Ручная-установка).
