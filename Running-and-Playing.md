# Локальная проверка на Windows

Этот пример проверяет подключение и создание одного бота. Для приёмочного матча нужен полный профиль из [процедуры тестирования](Testing).

## Подготовка

1. Сверьте обе EXE с sha256.txt из соответствующего артефакта WarsBots CI. Укажите пути к каталогу игры и распакованной паре.
2. Запустите отдельное окно PowerShell. Команды ниже задают LOCALAPPDATA только в этом окне и дочерних процессах. Для сервера и клиента используйте разные каталоги. Живые данные WarsBots оставьте на месте.
3. Проверьте, что порт 46170 свободен. Выполняйте команды из корня checkout ветки WarsBots.

```powershell
$game = 'D:\Games\Crysis'
$pair = 'D:\QA\Pair'
$env:LOCALAPPDATA = Join-Path $env:TEMP ('WarsBots-' + [guid]::NewGuid())
$nav = Join-Path $env:LOCALAPPDATA 'WarsBots/Navmesh'
New-Item -ItemType Directory -Path $nav -Force | Out-Null
Copy-Item Tools/RecastBake/meshes/Shore.* $nav
Set-Location $game
& "$pair/CryMP-Server64.exe" -dir $game -headless +sv_bind 127.0.0.1 +sv_lanonly 1 +sv_port 46170 +sv_gamerules PowerStruggle +wb_probe_local_test 1 +wb_ps_capture 1 +map multiplayer/ps/Shore +wb_add 1 normal +wb_status
```

Дождитесь загрузки карты. Найдите в серверном журнале `NAVMESH loaded`, `gate=1`, `levelReady=1` и одного созданного бота. Если чего-то нет, см. [диагностику](Troubleshooting).

## Клиент

В другом окне PowerShell задайте те же $game и $pair и выполните команды ниже.

```powershell
$env:LOCALAPPDATA = Join-Path $env:TEMP ('WarsBots-client-' + [guid]::NewGuid())
New-Item -ItemType Directory -Path $env:LOCALAPPDATA | Out-Null
Set-Location $game
& "$pair/CryMP-Client64.exe" -dir $game +connect 127.0.0.1:46170
```

После проверки закройте клиент и завершите свой сервер. Сохраните логи из каждого временного каталога WarsBots/Logs. Изменения окружения исчезнут при закрытии окон.
