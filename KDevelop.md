В этой статье описан опыт использования KDevelop 5.5.0 в Linux Mint 20.3 Cinnamon.

## Устанавливаем KDevelop

На [сайте](https://www.kdevelop.org/download) есть версия 5.6.1, но она багует (по крайней мере в Linux Cinnamon).
Во-первых, она крэшится при нажатии пункта меню `Project` > `Open/Import Project…`.
Во-вторых, при отладке она не видит таргеты CMake, и приходится вручную указывать пути к скомпилированным экзешникам.

Более старая версия 5.5.0 из репозитория ОС работает нормально.

## Сброс настроек KDevelop

Удалить:
* `~/.config/kdeveloprc` (настройки)
* `~/.local/share/kdevelop` (данные сессии)

Источник: <https://forum.kde.org/viewtopic.php?f=218&t=140451>.

## Компиляция движка

1. Качаем репозиторий движка в папку repo:
```
git clone https://github.com/dviglo/dviglo repo
```
2. В KDevelop выбираем пункт меню `Project` > `Open/Import Project…` и указываем папку `repo`. Если всё сделано правильно, то KDevelop увидит файл `CMakeLists.txt`, который находится в папке `repo` и в поле `Project manager:` будет написано `CMakeLists.txt (CMake Project Manager)`:

![kdevelop_project_info](https://user-images.githubusercontent.com/13021826/215966508-f7b5dc02-ce7b-4969-b455-0814c14688e3.png)

Жмём `✓Готово`

3. Генерировать проекты в папке с исходниками - плохая идея, поэтому в следующем окне меняем путь `xxx/repo/build` на `xxx/build`:

![kdevelop_config_build_dir](https://user-images.githubusercontent.com/13021826/215966572-5d56783d-cb3d-46d6-a604-fc84b4852210.png)

Жмём `ОК`

4. Ждём, как CMake сгенерирует проекты, и убеждаемся, что при этом не возникло ошибок: 

![kdevelop_generated_projects](https://user-images.githubusercontent.com/13021826/215966612-cc6ce8f5-f5de-4cc1-bf79-12d8b495127e.png)

Во вкладке `🔲 Projects` должны появиться файлы из папки `repo`

5. Жмём пункт меню `Project` > `Build All Projects`. Результат компиляции будет помещён в папку `build/bin`
