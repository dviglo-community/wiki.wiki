В этой статье описан опыт использования KDevelop 5.6.1 в Linux Mint 20.3 Cinnamon.

## Качаем KDevelop

В репозиториях ОС устаревшая версия KDevelop, поэтому качаем IDE с [сайта](https://www.kdevelop.org/download).
Установка не требуется, просто качаем AppImage-файл, кидаем его в какую-нибудь папку вроде `~/programs`, разрешаем запуск файла и запускаем.

## Сброс настроек

Удалить:
* `~/.config/kdeveloprc` (настройки)
* `~/.local/share/kdevelop` (данные сессии)

Источник: <https://forum.kde.org/viewtopic.php?f=218&t=140451>.

## Если крэшится

В какой-то момент у меня программа начала вылетать при нажатии пункта меню `Project` > `Open/Import Project...` и удаление файлов настроек не помогало. Обошёл проблему так:

1) Запустил программу в терминале, чтобы увидеть сообщение об ошибке:
```
(AppRun.wrapped:20408): Pango-ERROR **: 20:33:36.695: Harfbuzz version too old (1.7.5)
```
2) Нагуглил суть проблемы: <https://bugs.kde.org/show_bug.cgi?id=430982>
3) Распаковал пакет командой `./KDevelop-5.6.1-x86_64.AppImage --appimage-extract`
4) Удалил файлы `libharfbuzz.so` и `libharfbuzz.so.0` в папке `squashfs-root/usr/lib`
5) Установил `sudo apt-get install -y libharfbuzz-dev`
6) Теперь вместо пакета `KDevelop-5.6.1-x86_64.AppImage` нужно запускать `squashfs-root/AppRun`, а сам пакет можно удалить

## Компиляция движка

1. Качаем репозиторий движка в папку repo:
```
git clone https://github.com/dviglo/dviglo repo
```
2. В KDevelop выбираем пункт меню `Project` > `Open/Import Project...` и указываем папку `repo`. Если всё сделано правильно, то KDevelop увидит файл `CMakeLists.txt`, который находится в папке `repo` и в поле `Project manager:` будет написано `CMakeLists.txt (CMake Project Manager)`:

![kdevelop_project_information](https://user-images.githubusercontent.com/13021826/215850231-a3f970a6-7a01-4a53-b4c8-2c30a3a1318e.png)

Жмём `✓Finish`

3. Генерировать проекты в папке с исходниками - плохая идея, поэтому в следующем окне меняем путь `xxx/repo/build` на `xxx/build`:

![kdevelop_config_build_dir](https://user-images.githubusercontent.com/13021826/215851291-c0b41b6d-dc74-4001-80ce-444e9f510b20.png)

Жмём `✓ОК`

4. Ждём, как CMake сгенерирует проекты и убеждаемся, что в процессе генерации проектов не возникло ошибок: 

![kdevelop_generated_projects](https://user-images.githubusercontent.com/13021826/215852423-2dce817c-98cd-4a3f-9a98-f14aea6936c1.png)

Во вкладке `Projects` должны быть видны файлы из папки `repo`

5. Жмём пункт меню `Project` > `Build All Projects`. Результат компиляции будет помещён в папку `build/bin`
