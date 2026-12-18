**Русский** · [English](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# UvpnC 0.8b для MikroTik

С помощью Universal VPN Core можно направить через VPN всю сеть, отдельное устройство или только запросы к сайтам из списка. Это руководство для **RouterOS 7.25.x на ARMv7 и ARM64**.

**[Обновить с 0.77b](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Обновление) · [Установить с нуля](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Подготовка-MikroTik) · [Пройти мастер](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Быстрая-настройка) · [Сменить язык](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Смена-языка)**

> **Пользователям 0.77b.** Штатную сборку можно обновить без удаления контейнера. Начните с [обновления через «Компоненты»](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Обновление). При этом на Главной панель покажет 0.8b, а образ сохранит номер 0.77b. Для новой установки и прежних версий см. [выбор способа перехода](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Отключение-и-удаление#migration).

![Главная панель UvpnC с выбором маршрута и сценария в правой колонке](images/overview.png)

*В блоке «Текущий сценарий» выбран маршрут «Дом · Хельсинки». Ниже в карточке «Система» указаны версии панели и образа. На новой установке без подписок трафик идёт напрямую.*

## Что нового в 0.8b

- [Персональные сценарии](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Персональные-сценарии) позволяют назначить ноутбуку, телефону или подсети свои правила и DNS. Один процесс Mihomo обслуживает все группы.
- В [Диагностике](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Диагностика-маршрутов) можно рассчитать маршрут по домену или порту, а затем открыть путь реального соединения и перейти к сработавшему правилу.
- В [Клиентах](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Клиенты-и-DNS) добавляйте устройства из DHCP. Верхняя кнопка **Обновить** сверяет сети LAN и пробросы панели с RouterOS и сразу применяет изменения через очередь.
- В [состоянии ядра](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Состояние-ядра) счётчики TCP и UDP учитывают и завершённые соединения с момента запуска.

## С чего начать

| Задача | Инструкция |
|---|---|
| Сохранить настройки при переходе с 0.77b | [Обновление и откат](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Обновление) |
| Узнать, подходит ли MikroTik, выбрать обычный образ или UPX | [Подготовка MikroTik](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Подготовка-MikroTik) |
| Скачать образ прямо на роутер | [Автоматическая установка одной командой](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка) |
| Выбрать диск, проверить SHA-256 или перенести TAR с компьютера | [Ручная установка](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Ручная-установка) |
| Пройти мастер от проверки RouterOS до первого запроса | [Быстрая настройка за семь шагов](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Быстрая-настройка) |
| Подключить подписку, ссылку или файл VPN | [Подписки и соединения](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Подписки-и-соединения) |
| Направить ноутбук через VPN и оставить телевизор на общих правилах | [Клиенты и DNS](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Клиенты-и-DNS) · [Персональные сценарии](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Персональные-сценарии) |
| Изменить IP-адрес, маску или шлюз контейнера | [Настройка сети VETH](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Сеть-VETH) |
| Проверить память и активные соединения, изменить ограничения | [Состояние ядра и лимиты ОЗУ](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Состояние-ядра) |
| Проверить, через какой сервер открылся сайт | [Трассировщик и активные соединения](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Диагностика-маршрутов) · [Правила и журнал](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Проверка-маршрута) |
| Сохранить настройки перед переустановкой | [Резервная копия и восстановление](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Резервная-копия) |
| Устранить ошибку установки, вернуть интернет или удалить контейнер | [Диагностика](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Диагностика) · [Отключение и удаление](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Отключение-и-удаление) |

## Как выбрать сценарий

**Основной маршрут** отвечает на вопрос «через какой сервер?». **Сценарий** отвечает на вопрос «для каких запросов?». Если основным маршрутом оставить `DIRECT`, выбор сценария сам по себе не подключит VPN.

![Четыре встроенных сценария и результат проверки условий для каждого](images/choice.png)

[Всё через VPN](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Сценарии#all) · [Выборочно по спискам](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Сценарии#blocked) · [Всё кроме России](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Сценарии#outside-ru) · [Работа с белыми списками](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Сценарии#whitelist)

## О примерах и версии

Основное руководство относится к [выпуску 0.8b](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/tag/v0.8b). Скриншоты сняты на учебных данных. Используйте адрес своего роутера и данные своего провайдера.

[Список изменений](https://github.com/golddragon1986-cyber/universal-vpn-core/blob/v0.8b/version/0.8b/universal-vpn/CHANGELOG.md) · Инструкции для прежних образов [0.77b](https://github.com/golddragon1986-cyber/universal-vpn-core/blob/v0.8b/version/0.77b/universal-vpn/README.md) и [0.76b](https://github.com/golddragon1986-cyber/universal-vpn-core/blob/v0.8b/version/0.76b/universal-vpn/README.md)

[Файлы релиза](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/tag/v0.8b) · [Контрольные суммы](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.8b/SHA256SUMS) · [Инструкция из комплекта](https://github.com/golddragon1986-cyber/universal-vpn-core/blob/v0.8b/version/0.8b/universal-vpn/README.md)
