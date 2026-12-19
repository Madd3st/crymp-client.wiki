![WarsBots · траектория бота на Shore](https://raw.githubusercontent.com/Madd3st/crymp-client/master/.github/warsbots.svg)

# WarsBots

Серверные боты для **Crysis (2007)** на базе [CryMP](https://crymp.org). В режиме Power Struggle две команды захватывают объекты и оставляют защитников на важных точках. Проект объединяет игровой ИИ на C++, навигацию Recast/Detour и анализ матчей на Python.

[**Engineering case study · EN**](Engineering-Case-Study) · [Исходный код](https://github.com/Madd3st/crymp-client/tree/013918872bfe250c9b1f3616e5ddd5286753a6d1/Code/CryGame/Bots) · [Результаты испытаний](Status-and-Roadmap)

### С чего начать

| Задача | Страницы |
| --- | --- |
| Оценить проект за пару минут | [Разбор инженерной задачи](Engineering-Case-Study) · [Состояние и план](Status-and-Roadmap) |
| Разобраться в поведении | [Архитектура](Bot-Architecture) · [Навигация](Navigation) · [Карта кода](Repository-Map) |
| Подготовить локальную проверку | [Первый шаг](Getting-Started) · [Тестирование](Testing) · [Запуск](Running-and-Playing) |
| Узнать, можно ли уже играть | [Для игроков](Play-With-Bots-Now) · [Проблемы](Troubleshooting) |

**19 декабря 2026.** Проведены три контрольных матча по 600 секунд с 15 ботами. Устранена выдача старой цели после возрождения в проверенных сценариях. На Shore остаются длинные эпизоды движения в пределах одного участка. Публичный релиз пока не готов.

Ветка [warsbots/dev](https://github.com/Madd3st/crymp-client/tree/warsbots/dev) содержит основную разработку. Свежие изменения Shore доступны в [черновике #69](https://github.com/Madd3st/crymp-client/pull/69). В master сохранена исходная игровая база CryMP. Старый проект для Crysis Wars использовал другую версию игры.
