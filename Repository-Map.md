# Где искать код

| Задача | Точка входа |
| --- | --- |
| Создание, удаление, список ботов, готовность уровня | BotManager.cpp |
| Выбор действия и координация исполнителей | BotBrain.cpp и BotBrainControl.cpp |
| Путь, исполнение приказа и восстановление | BotBrainNavigation.cpp, BotBrainPowerStruggle.cpp, BotBrainRecovery.cpp и BotTravelTasks.h |
| Диагностика эпизодов | Tools/OfflineCheck/shore_episodes.py |
| Состав команды, назначение задач и смена владельца точки | BotTeamOrders.h и BotPSCapture.cpp |
| Сетка, стоимость поиска и измерение времени | BotNavMeshCore.cpp и BotNavMesh.cpp |
| Выход из тупика и контроль прогресса | BotUnstick.h и BotTrapWatchdog.h |
| Лестница, переходы и исполнение движения | BotLadder.h, BotJumpLink.h и BotLocomotion.cpp |
| Консольные параметры | BotConfig.cpp и BotConfig.h |

Все перечисленные файлы находятся в [Code/CryGame/Bots](https://github.com/Madd3st/crymp-client/tree/warsbots/dev/Code/CryGame/Bots). Общие участки интеграции — [Player](https://github.com/Madd3st/crymp-client/tree/warsbots/dev/Code/CryGame/Actors/Player) и GameRules. Правки общих классов требуют проверки поведения обычных игроков.

[Тесты](https://github.com/Madd3st/crymp-client/tree/warsbots/dev/Tests) · [Файлы навигации](https://github.com/Madd3st/crymp-client/tree/warsbots/dev/Tools/RecastBake/meshes) · [Сборка CI](https://github.com/Madd3st/crymp-client/blob/warsbots/dev/.github/workflows/warsbots-ci.yml)

Для сверки незавершённых изменений откройте [файлы кандидата #69](https://github.com/Madd3st/crymp-client/pull/69/files). Ноябрьские отчёты и переписка доступны в [истории](https://github.com/Madd3st/crymp-client/tree/4bc9b4ec/Docs/Archive).
