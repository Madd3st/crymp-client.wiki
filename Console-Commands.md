# Консоль WarsBots

Команды управления выполняются **на сервере**. Используйте номер из `wb_list`, который отличается от внутреннего EntityId.

| Команда | Действие |
| --- | --- |
| `wb_status` | Проверить разрешение запуска, готовность уровня, состав и стоимость обновления |
| `wb_list` | Посмотреть номера, профили и состояния |
| `wb_rules_info` | Сведения о режиме и командах |
| `wb_add 2 normal` | Добавить двух ботов |
| `wb_add 1 veteran defender` | Добавить ветерана с профилем защитника |
| `wb_remove 2` | Удалить бота №2 |
| `wb_remove_all` | Удалить всех ботов текущего сервера |
| `wb_mark pier` | Поставить метку в логе клиента или сервера |

Уровни сложности — beginner, normal, veteran, elite. Стили — universal, assault, marksman, flanker, defender, hunter. Стиль и текущий приказ командира — разные характеристики.

По умолчанию wb_maxbots равен 6. Для состава из 15 ботов сначала задайте `wb_maxbots 15`. Состав контрольного теста — 6 normal, 6 veteran, 3 elite.

[Регистрация команд](https://github.com/Madd3st/crymp-client/blob/warsbots/dev/Code/CryGame/Bots/BotManager.cpp) · [Настройки](https://github.com/Madd3st/crymp-client/blob/warsbots/dev/Docs/FLAGS.md)
