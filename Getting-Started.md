# Первый шаг в разработке

Рабочий репозиторий — [Madd3st/crymp-client](https://github.com/Madd3st/crymp-client). Если он уже есть, сначала проверьте состояние своей копии.

```powershell
git status -sb
git remote -v
git worktree list
git fetch origin
git log -1 --oneline origin/warsbots/dev
```

Сохраните незавершённые правки перед переключением ветки. Убедитесь, что origin указывает на форк. В [статусе](https://github.com/Madd3st/crymp-client/blob/warsbots/dev/Docs/STATUS.md) указаны базовая ревизия и кандидаты. Для воспроизведения теста берите конкретный коммит, поскольку состав dev меняется.

## Первая проверка

На Windows нужны Python 3 и MSVC x64 из Visual Studio 2022 Build Tools. В [кандидате #69](https://github.com/Madd3st/crymp-client/pull/69) из корня проекта доступна команда `./Tools/Test-Shore.ps1`. Она собирает тесты без движка. Для игровой версии используйте парный артефакт из WarsBots CI.

Далее откройте [карту кода](Repository-Map) и [порядок работы](How-We-Work).
