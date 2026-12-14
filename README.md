<p align="center"><img src="./shtab.svg" width="100%" alt="SHTAB HOI4 · Штаб HOI4 · 0.3 Alpha 1"></p>

<p align="center">
  <a href="https://github.com/dimaon13kon-oss/Shtab-HOI4/releases/download/v0.3.0-alpha.1/Shtab-HOI4-0.3-win-x64.zip"><strong>Скачать для Windows x64 · Download ZIP</strong></a>　·　
  <a href="#english">English</a>　·　
  <a href="https://github.com/dimaon13kon-oss/Shtab-HOI4/releases/tag/v0.3.0-alpha.1">Release notes</a>　·　
  <a href="https://github.com/dimaon13kon-oss/Shtab-HOI4/issues">Issues</a>
</p>

# Штаб HOI4

Визуальный редактор модов для **Hearts of Iron IV**. Откройте своё дерево фокусов, выберите фокус на схеме и поменяйте его текст, связи или награду. Перед записью в мод вы увидите список затронутых файлов.

![Демо «Северный курс». Дерево из семи фокусов и карточка выбранного фокуса](./focus-ru.png)

> [!IMPORTANT]
> **Первая публичная альфа.** Для первого запуска сделайте копию мода. Если хотите просто осмотреться, нажмите «Перейти в редактор» и попробуйте встроенное дерево «Северный курс».

### Быстрый старт

1. [Скачайте ZIP для Windows](https://github.com/dimaon13kon-oss/Shtab-HOI4/releases/download/v0.3.0-alpha.1/Shtab-HOI4-0.3-win-x64.zip), распакуйте **всю папку** и запустите `Shtab.exe`. Оставьте DLL и файл конфигурации рядом с ним.
2. Выберите **Открыть мод** → `descriptor.mod` в папке мода. Найдите дерево по тегу страны или имени файла. Язык текстов мода выбирается отдельно от языка интерфейса.
3. Измените фокус и нажмите **Ctrl+S**. Проверьте файлы и подтвердите запись. Для отката откройте **Мод → Копии**. **Ctrl+Shift+S** сохраняет отдельный проект JSON.

### Что попробовать в 0.3

| Задача | Где искать |
| --- | --- |
| Продолжить ветку, изменить награду или добавить условие | **Фокусы** → выберите карточку на схеме |
| Создать событие, решение или национальный дух | Откройте соответствующую вкладку и нажмите **+** |
| Различить провинцию и область с одинаковым номером | **Карта** → введите `47`, затем уточните тип через `state:47` или `province:47` |
| Посчитать ресурсы нескольких областей | **Карта** → добавляйте области через **Ctrl + клик** |
| Узнать, где используется ID | **Каталог** → выберите объект и перейдите по входящим и исходящим ссылкам |
| Сравнить ошибки двух запусков | **Журнал** → выберите два файла `error.log` в полях «До» и «После» |

Карта, каталог и журнал работают в режиме чтения. Карта показывает начальные данные без изменений по датам. Для полной карты укажите папку установленной игры. Редактор поддерживает обычные фокусы в файлах с одним `focus_tree`. Общие фокусы можно изучать в каталоге. Проверяйте сложные скрипты в игре.

### Если нашли ошибку

[Откройте задачу](https://github.com/dimaon13kon-oss/Shtab-HOI4/issues/new). Укажите версию «Штаба» и игры, шаги, ожидаемый и фактический результат. Удалите из примеров личные пути и материалы закрытых модов.

---

## English

**Shtab HOI4** is a visual mod editor for Hearts of Iron IV. Open an existing focus tree, pick a node and edit its text, links, conditions or rewards. Review the affected files before writing changes to your mod.

![Northern Course demo with seven connected focuses and the selected focus panel](./focus-en.png)

> [!IMPORTANT]
> **First public alpha.** Start with a copy of your mod. To explore without opening any files, select **English** on the welcome screen, then **Go to editor** to try the Northern Course demo.

### Quick start

1. [Download the Windows x64 ZIP](https://github.com/dimaon13kon-oss/Shtab-HOI4/releases/download/v0.3.0-alpha.1/Shtab-HOI4-0.3-win-x64.zip). Extract the whole folder and run `Shtab.exe` alongside its DLLs and configuration file.
2. Select **Open mod** and choose `descriptor.mod`. Find a tree by country tag or filename. The interface and mod text languages are independent.
3. Use **Ctrl+S** on a linked tree to review changes and confirm the write. Restore earlier files under **Mod → Backups**. Use **Ctrl+Shift+S** to save a standalone JSON project.

### Explore the tools

- **Editor** — create events, decisions and national spirits. Edit regular focuses in files containing one `focus_tree`.
- **Map** — search for `47` to compare ID types. Use **Ctrl + click** to total resources across states. Select the game folder for full coverage.
- **Catalog** — follow incoming and outgoing references, inspect shared focuses and preview source lines.
- **Logs** — compare two `error.log` files and see which messages appeared or disappeared.

The map, catalog and log viewer are read-only. Map data reflects initial history only. Test complex scripts in the game.

[Report a bug](https://github.com/dimaon13kon-oss/Shtab-HOI4/issues/new) with your app and game versions, steps to reproduce, and the expected and actual results. Remove personal paths and private mod content.

---

**Windows x64** · .NET Framework 4.8 · [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) · **RU / EN**

Приложение работает локально. У EXE пока нет цифровой подписи. Контрольная сумма SHA‑256 доступна в релизе. Игра и моды в архив не входят.

The app runs locally. The executable is unsigned. The release includes a SHA-256 checksum. Game files and mods are not included.

*Independent community project. Unaffiliated with Paradox Interactive.*
