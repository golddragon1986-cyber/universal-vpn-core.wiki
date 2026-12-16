# UvpnC 0.76b для MikroTik

С помощью Universal VPN Core можно направить через VPN всю сеть, отдельное устройство или только запросы к сайтам из списка. Это руководство для **RouterOS 7.25.x на ARMv7 и ARM64**.

**[Подготовить роутер](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Подготовка-MikroTik) → [Установить UvpnC](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка) → [Подключить VPN](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Быстрая-настройка) → [Выбрать сценарий](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Сценарии)**

> **Уже есть UvpnC?** Для перехода на 0.76b нужна [чистая установка](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Отключение-и-удаление#migration), в том числе после 0.75b. Сначала сохраните копии RouterOS и панели на компьютере. Подключать старый том `/etc/mihomo` к новому образу нельзя.

![Главная панель UvpnC с выбором маршрута и сценария в правой колонке](images/overview.png)

*Пример настроенной панели. Справа выбран сервер «Хельсинки» и включён выборочный VPN. У новой установки список серверов пуст, трафик идёт напрямую.*

## С чего начать

| Задача | Инструкция |
|---|---|
| Узнать, подходит ли MikroTik, выбрать обычный образ или UPX | [Подготовка, свободное место и резервные копии](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Подготовка-MikroTik) |
| Скачать образ прямо на роутер | [Автоматическая установка одной командой](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка) |
| Выбрать диск, проверить SHA-256 или перенести TAR с компьютера | [Ручная установка](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Ручная-установка) |
| Пройти мастер от проверки RouterOS до первого запроса | [Быстрая настройка за семь шагов](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Быстрая-настройка) |
| Подключить подписку, ссылку или файл VPN | [Подписки и соединения](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Подписки-и-соединения) |
| Отправить через VPN только ноутбук или оставить телевизор на обычном интернете | [Клиенты и DNS](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Клиенты-и-DNS) |
| Изменить IP-адрес, маску или шлюз контейнера | [Сеть VETH](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Сеть-VETH) · тестовая сборка `0.76b-veth1` |
| Понять, почему конкретный сайт открылся через этот сервер | [Правила, журнал и собственные исключения](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Проверка-маршрута) |
| Сохранить настройки перед переустановкой | [Резервная копия и восстановление](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Резервная-копия) |
| Устранить ошибку установки, вернуть интернет или удалить контейнер | [Диагностика](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Диагностика) · [Отключение и удаление](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Отключение-и-удаление) |

## Как выбрать сценарий

**Основной маршрут** отвечает на вопрос «через какой сервер?». **Сценарий** отвечает на вопрос «для каких запросов?». Если основным маршрутом оставить `DIRECT`, выбор сценария сам по себе не подключит VPN.

![Четыре встроенных сценария и результат проверки условий для каждого](images/choice.png)

[Всё через VPN](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Сценарии#all) · [Выборочно по спискам](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Сценарии#blocked) · [Всё кроме России](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Сценарии#outside-ru) · [Работа с белыми списками](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Сценарии#whitelist)

## О примерах и версии

Основное руководство и скриншоты относятся к [0.76b](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/tag/v0.76b). [Изменение сети VETH](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Сеть-VETH) показано отдельно на тестовой сборке `0.76b-veth1`. На снимках экрана использованы учебные данные. Подставляйте адрес своего роутера и данные своего провайдера.

[Файлы релиза](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/tag/v0.76b) · [Контрольные суммы](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.76b/SHA256SUMS) · [Инструкция из комплекта](https://github.com/golddragon1986-cyber/universal-vpn-core/blob/v0.76b/version/0.76b/universal-vpn/README.md)
