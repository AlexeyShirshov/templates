# dotnet — базовый шаблон настроек .NET-проекта

Копируемый корень общих (не зависящих от конкретного проекта) настроек
для .NET-проектов: `.editorconfig`, `AGENTS.md`, build-конфиги и скиллы
OpenCode. Выделено из репозитория nextorm — только формулировки, одинаково
применимые к любому .NET-проекту. Проектная специфика nextorm (провайдеры,
layout пакетов, пороги покрытия, DocFX-политика, PDCA-регистры) сюда не
вошла; сам nextorm этим изменением не затронут.

## Как использовать

1. Скопируйте содержимое каталога `dotnet/` в корень нового проекта
   (включая скрытые: `.editorconfig`, `.gitattributes`, `.gitignore`,
   `.opencode/`, `opencode.json`). Корень репозитория шаблонов —
   `templates`, этот шаблон живёт в его подкаталоге `dotnet/`;
   целиком репозиторий `templates` в проект не копируется.
2. Замените все плейсхолдеры `{{...}}`:
   `grep -rn '{{' .` — список после замены должен быть пустым,
   кроме явно помеченных опциональных блоков.
3. Прочитайте `AGENTS.md` целиком и удалите/поправьте секции, которые
   вашему проекту не нужны (например, memory gate для WSL-сборок или
   live-БД в тестах). Добавьте секцию «Project specifics» со своими
   правилами — она сознательно не заполнена в шаблоне.
4. Проверьте сборку: `dotnet build` должен проходить на вашем SDK;
   версии в `global.json` и фреймворки в `Directory.Build.props` —
   примеры под текущий SDK, поправьте под свой проект.

## Плейсхолдеры

| Плейсхолдер | Где | Что подставить |
|---|---|---|
| `{{PROJECT_NAME}}` | `AGENTS.md`, скиллы | имя проекта одной фразой/именем репозитория |
| `{{SOLUTION_FILE}}` | `AGENTS.md` | имя файла решения, напр. `MyProject.slnx` |
| `{{SDK_VERSION}}` | `global.json` | версия SDK, напр. `11.0.100` |
| `{{SUPPORTED_TFMS}}` | `Directory.Build.props` | TFM публикуемых библиотек, напр. `net10.0;net11.0` |
| `{{HOST_TFM}}` | `Directory.Build.props` | TFM тестов/примеров, напр. `net11.0` |
| `{{PACKAGE_VERSION}}` | `Directory.Build.props` | начальная версия пакета, напр. `0.1.0` |
| `{{CONNECTION_ENV_PREFIX}}` | скилл `running-integration-tests` | префикс env-переменных подключений, напр. `MYAPP` |
| `{{LOCK_FILE}}` | скилл `running-integration-tests` | путь lock-файла сериализации (по умолчанию `/tmp/opencode/integration/run.lock`) |
| `{{FIXTURE_PATH}}` | скилл `running-integration-tests` | путь к фикстуре, задающей версию/подключение зависимости |
| `{{SKIP_BUDGET_FILE}}` | скилл `running-integration-tests` | путь к бюджету скипов, если он есть в проекте |
| `{{WRAPPER_COMMAND}}` | скилл `running-integration-tests` | команда обёртки контейнерных прогонов, если она есть |
| `{{SPEC_DIR}}` | скилл `project-brainstorming` | каталог спек проекта (по умолчанию `docs/specs/`) |
| `{{TRACKING_POLICY}}` | скилл `project-brainstorming` | политика трекинга задач проекта одним абзацем |

## Состав и происхождение

| Файл шаблона | Источник в nextorm |
|---|---|
| `.editorconfig` | `nextorm/.editorconfig` — без изменений, кроме пометки опционального блока RS0016/RS0017 |
| `AGENTS.md` | `nextorm/AGENTS.md`: Build & toolchain (CPM, warnings-as-errors, per-OS `bin/obj`, memory gate), Roslyn-only, ignore-aware поиск, «.NET skills routing», Git, Conventions — с параметризацией проектных имён |
| `Directory.Build.props` | `nextorm/Directory.Build.props`: per-OS изоляция вывода, `Nullable`/`ImplicitUsings`/`LangVersion`, `TreatWarningsAsErrors`, `NuGetAuditMode=all`, `IsPackable=false` по умолчанию |
| `Directory.Packages.props` | `nextorm/Directory.Packages.props`: только каркас Central Package Management, без конкретных версий |
| `global.json` | `nextorm/global.json`: `rollForward: latestFeature`; блок `test.runner` нужен только при Microsoft.Testing.Platform |
| `.gitattributes` / `.gitignore` | практика nextorm (CRLF в рабочем дереве, байт-точные baseline-файлы), обобщённая до шаблонов путей |
| `opencode.json` | каркас: `$schema`, `instructions: [AGENTS.md]`; привязки моделей и политики — проектные, не включены |
| `.opencode/skills/dotnet-pdca-overlay/` | generic-ядро `nextorm/.opencode/skills/nextorm-pdca/SKILL.md`: «Дизайн-база» (публичный API, SOLID/DRY, дизайн типов). Таблица роутinga скиллов не дублируется — канонична в `AGENTS.md` |
| `.opencode/skills/running-integration-tests/` | скелет по образцу одноимённого скилла nextorm: сериализация прогонов, frozen build, reconciliation по native xUnit ID. Провайдеры/переменные/wrapper — плейсхолдеры |
| `.opencode/skills/project-brainstorming/` | скелет оверлея по образцу `nextorm-brainstorming`: восстановить прежние решения до интервью, не смешивать дизайн/апрув спеки/разрешение реализации. Трекинг задач параметризован |

## Опциональные блоки (удалить, если не применимо)

- `.editorconfig`: блок RS0016/RS0017 — только с Microsoft.CodeAnalysis.PublicApiAnalyzers и `PublicAPI.Shipped.txt` рядом с проектами библиотек.
- `global.json`: блок `test.runner` — только при Microsoft.Testing.Platform.
- `.opencode/skills/running-integration-tests/` — только если есть интеграционные тесты с реальной БД; тесты без БД — unit-тесты в своём проекте.
- секция memory gate в `AGENTS.md` — только для Linux/WSL окружений с тяжёлыми сборками.
