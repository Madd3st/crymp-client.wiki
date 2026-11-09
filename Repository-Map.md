# Карта репозитория

Всё ниже — про ветку `warsbots/dev`; файлы из PR на ревью помечены номером PR.

## Папки

| Путь | Что там |
| --- | --- |
| `Code/CryGame/Bots/` | Весь код ботов (~105 файлов) |
| `Code/CryGame/Actors/Player/`, `ScriptBind_GameRules.cpp` | Точечные хуки ботов в игровом коде. Сюда пишет только один автор за раз |
| `Tests/` | Engine-free тесты: `Bot*Tests.cpp` (unit) и `test_*.py` (проверки вызовов реальных методов) |
| `.github/workflows/warsbots-ci.yml` | CI ботов: unit-тесты и сборка клиента/сервера |
| `Tools/` | Скрипты: запекание навмеша (`RecastBake/`), разбор логов (`SteelmillTriage/`, `wb_*.py`), офлайн-проверки, пробы |
| `Tools/Presets/Shore-15-mixed.cfg` | Пресет Shore: 15 ботов (6 normal / 6 veteran / 3 elite) и флаги приёмки |
| `Docs/PROCESS.md`, `STATUS.md`, `FLAGS.md`, `DECISIONS.md` | Процесс, текущее состояние, флаги, решения |
| `Docs/specs/`, `scenarios/`, `reports/`, `templates/` | Спеки, каталог сценариев, отчёты, шаблоны |
| `Docs/Archive/` | История до 01.11.2026. Не читать без причины |
| `.claude/skills/` | Скиллы агентов |

## Код ботов по слоям

| Слой | Файлы | За что отвечает |
| --- | --- | --- |
| Жизненный цикл | `BotManager`, `BotInstance`, `BotMatch`, `BotRemovalPolicy`, `BotReviveGuard` | Создание/удаление ботов, консольные команды, общий тик, возрождение |
| Мозг | `BotBrain` (~2000 строк), `BotGoalArbiter`, `BotDecisionCommit`, `BotIntent`, `BotBlackboard` | Выбор того, что делать сейчас, и удержание решения без дёрганья |
| Профиль | `BotProfile`, `BotTraits`, `BotDifficulty` | Стиль (роль), уровень мастерства, черты характера |
| Восприятие | `BotPerception`, `BotThreatScan`, `BotTargeting`, `BotHotspot` | Что бот видит и слышит, выбор цели |
| Бой | `BotCombat`, `BotFireControl`, `BotAimModel`, `BotAimControl`, `BotAimInterp`, `BotTactics`, `BotVehicleTarget.h` | Стрельба, прицеливание, тактика в перестрелке, враг в технике |
| Оружие | `BotWeapons`, `BotWeaponRank`, `BotWeaponGoal`, `BotWeaponHandling`, `BotSniperReach`, `BotUpgradeGate` | Что подобрать, чем стрелять, зум/лазер |
| Костюм | `BotSuit`, `BotSuitPolicy` | Armor/Speed/Strength/Cloak и энергия |
| Взгляд | `BotLookPolicy`, `BotCorners`, `BotKneePolicy` | Куда смотреть на ходу |
| Навигация | `BotNavMesh`, `BotNavMeshCore`, `BotNav`, `BotReachability`, `BotGoalProjection`, `BotGeometry*` | Recast/Detour: сетка, пути, достижимость |
| Движение | `BotMovement`, `BotLocomotion`, `BotPace`, `BotPacePolicy`, `BotProgress`, `BotTrapWatchdog`, `BotRoamFallback` | Исполнение пути, темп, выход из застреваний |
| Переходы | `BotJumpLink`, `BotLadder`, `BotWaterPolicy`; нырок подлодки (#41, ещё не в dev) — `BotBrain` (`SubSwimRescue`) и `BotNavMeshCore` (`SolidAbove`, `NearestOpenWater`), тесты `Tests/BotSubSwimTests.cpp` | Прыжки, Strength-прыжки, лестницы и очередь к ним, вода, выход из-под корпуса |
| Позиции | `BotVantage` | Снайперские точки и удержание высоты |
| Режимы | `BotGameMode`, `BotModePlan`, `BotTeamPlan`, `BotTeamOrders.h`, `BotPsHold.h` (#44, ещё не в dev), `BotPSBuy`, `BotPSCapture*`, `BotCaptureArea`, `BotBoatDriver` | IA/PS, командный план, командир (пары, бункеры, прототип, защитник), удержание из укрытий (#44), покупка, захват, лодки |
| Настройки | `BotConfig` | Все флаги `wb_bot_*` с описаниями |
| Наблюдение и отладка | `BotSpectator`, `BotReplicaSmooth`, `BotLog`, `BotMoveTrace*`, `BotDemoRecorder`, `BotDemoCodec`, `BotProbeRunner`, `BotPhysicsProbe` | Камера зрителя, сглаживание, логи, демо, пробы |
| Связь с движком | `CryMPEngineAdapter`, `BotNetCompat`, `PortIncludes`, `BotDataPath` | Граница между логикой бота и CryMP |

## Быстрый поиск по симптому

| Симптом | Начни с |
| --- | --- |
| Бот дёргается между целями | `BotGoalArbiter.h`, `BotDecisionCommit.h`, `BotBrain.cpp` |
| Не замечает врага / мажет | `BotPerception.h`, `BotTargeting.cpp`, `BotAimModel.h` |
| Не берёт оружие | `BotWeaponGoal.h`, `BotWeaponRank.h`, `BotSniperReach.h` |
| Стоит у стены / не доходит | `BotMovement.cpp`, `BotNavMesh.cpp`, `BotTrapWatchdog.h` |
| Застревает на прыжке или лестнице | `BotJumpLink.h`, `BotLadder.h` |
| Не выходит из воды | `BotWaterPolicy.*` |
| PS: не покупает / не захватывает | `BotPSBuy.h`, `BotPSCapture*` |
| PS: не идёт на бункер, прототип, не держит точку | `BotTeamOrders.h`, `BotPsHold.h`, `BotPSCapture.cpp` |
| Не стреляет по игроку в технике | `BotVehicleTarget.h` |
| США не выходят из подлодки | `BotLadder.h` (очередь), `BotBrain.cpp` (`SubSwim*`, #41) |
| Значение флага | `BotConfig.cpp`, `Docs/FLAGS.md` |

## Данные вне Git

Навмеши, логи, демо и память ботов лежат в `%LOCALAPPDATA%\WarsBots\` (`Navmesh`, `Logs`, `Demos`, `Memory`, `Geometry`). Большие файлы и бинарники в Git не кладём — в отчёте указываются путь и хеш.
