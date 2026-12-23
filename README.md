# <img src="compass.png" width="40" height="40" align="absmiddle" alt=""> Atlas для Orca

![Atlas в Orca. Три задачи с разными статусами ревью и CI](https://raw.githubusercontent.com/denizztret/orca-atlas/catalog/images/v1/social.png)

В правой панели Orca видно, какая задача ждёт ревью, где ещё идёт CI и что уже можно архивировать. Открой карточку, чтобы перейти к рабочей копии, проверить связанные MR или прочитать документы задачи.

**macOS · Orca 1.4.311+** · [Установка](#установка-с-автообновлениями) · [Что нового](CHANGELOG.md) · [Выпуски](https://github.com/denizztret/orca-atlas/releases)

## Установка с автообновлениями

1. Открой в Orca **Settings → Plugins** и выбери добавление каталога.
2. Вставь адрес и имя ветки из таблицы. Проверь источник и подтверди добавление.
3. Найди **Atlas** от `denizztret`, нажми **Install** и проверь [разрешения](#данные-и-разрешения).
4. Чтобы получать новые версии в фоне, оставь включённым **Update plugins automatically** в меню Plugins.

| Поле | Значение |
| --- | --- |
| Git URL | `https://github.com/denizztret/orca-atlas.git` |
| Git ref | `catalog` |

Для установки не нужны аккаунт GitHub, форк, Node.js или npm. При расширении прав Orca попросит подтверждение.

<details>
<summary>Установка через Orca CLI и ручное обновление</summary>

Выполни команды по очереди. После каждой проверь запрашиваемые права и повтори команду с параметром `--approve`, который покажет Orca.

```sh
orca plugin catalog add https://github.com/denizztret/orca-atlas.git --ref catalog
orca plugin install denizztret.atlas --catalog https://github.com/denizztret/orca-atlas.git
```

Проверить наличие обновления и установить его сразу можно командой `orca plugin update denizztret.atlas`.

</details>

<details>
<summary>Установка из ZIP без автообновлений</summary>

Скачай архив `atlas-<версия>.zip` из [последнего выпуска](https://github.com/denizztret/orca-atlas/releases/latest). Распакуй его и в Orca выбери **From a folder**. Укажи папку с файлом `orca-plugin.json`. Это отдельная установка `local.atlas` со своими настройками. Каталог её не обновляет.

</details>

## Первый запуск

Выбери проект в Orca и открой Atlas в правой панели. Чтобы осмотреться, выбери "Без трекера" и личную папку документов. Нажми "Проверить", затем "Открыть Atlas".

| Что подключить | Как настроить |
| --- | --- |
| Задачи | Выбери "Jira из Orca", прямое подключение Jira или локальный Backlog.md. |
| Merge request и CI | Настрой доступ GitLab CLI (`glab`) к репозиторию и проверь проект в настройках Atlas. |
| Документы | Оставь личную папку или укажи существующую базу. Папка может быть общей для нескольких проектов. |
| Архивирование | Для этого действия нужны Claude Code, DNZ, прямое подключение Jira, GitLab и папка документов. Для просмотра задач агент не нужен. |

### Проверка подключения на Windows

В 0.6.1 на Windows проверяем первое подключение локального Git-проекта и чтение Jira из Orca. Для MR понадобится ещё GitLab CLI (`glab`). Архивирование и открытие документов в Finder рассчитаны на macOS.

В терминале Orca из папки проекта проверь `git remote` и `orca jira connection`. В списке Git должен быть `origin`, а в списке Jira – нужное подключение. Если только что установил Git, перезапусти Orca. В Atlas нажми "Обновить подключения", затем "Проверить". Не отправляй в публичные обсуждения вывод команд с данными проекта.

## Как выглядит Atlas

[Текущие задачи](https://raw.githubusercontent.com/denizztret/orca-atlas/catalog/images/v1/current.png) и остальные экраны показаны на вымышленных данных проекта Northwind. Нажми на снимок, чтобы рассмотреть детали.

| Карточка задачи | Трекер |
| --- | --- |
| ![Два MR и связанные задачи](https://raw.githubusercontent.com/denizztret/orca-atlas/catalog/images/v1/task.png) | ![Задачи спринта по статусам](https://raw.githubusercontent.com/denizztret/orca-atlas/catalog/images/v1/tracker.png) |
| **Папка задачи** | **Настройки проекта** |
| ![Дерево документов и результаты проверок](https://raw.githubusercontent.com/denizztret/orca-atlas/catalog/images/v1/folder.png) | ![Источники данных проекта](https://raw.githubusercontent.com/denizztret/orca-atlas/catalog/images/v1/settings.png) |

## Данные и разрешения

Atlas запускает процесс `trusted-worker` на компьютере с Orca с правами твоего пользователя. Он может читать и открывать рабочие копии, работать с файлами и запускать локальные команды. При открытии настроек в редакторе в проекте может появиться служебная папка `.atlas-local` со своим `.gitignore`.

Настройки, заметки и кэш задач хранятся локально. Для токена прямого подключения Jira используется хранилище секретов Orca. Atlas запрашивает данные у подключённых сервисов. При запуске агента ему передаётся контекст задачи. Перед включением действий проверь выбранные подключения, модель и разрешения. Архивирование может изменить задачу в Jira и файлы проекта.

## Обратная связь

[Сообщить о проблеме](https://github.com/denizztret/orca-atlas/issues). Укажи версии Atlas и Orca, шаги, ожидаемый и фактический результат. Обсуждения публичны. Удали из примеров и снимков рабочие данные, пути, адреса внутренних сервисов и токены.

## Условия использования

Atlas можно бесплатно использовать в личных и коммерческих проектах. Для изменения и распространения действуют [условия Atlas](LICENSE). Сторонние компоненты сохраняют свои лицензии – [Preact](LICENSE-preact.txt) и [Lucide](LICENSE-lucide.txt).
