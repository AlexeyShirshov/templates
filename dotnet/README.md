# dotnet — базовый шаблон настроек .NET-проекта

Копируемый корень общих (не зависящих от конкретного проекта) настроек
для .NET-проектов: `.editorconfig`, `AGENTS.md`, build-конфиги и скиллы
OpenCode. Выделено из репозитория nextorm — только формулировки, одинаково
применимые к любому .NET-проекту. Проектная специфика nextorm (провайдеры,
layout пакетов, DocFX-политика, PDCA-регистры) сюда не вошла; сам nextorm
этим изменением не затронут. Конкретные числовые пороги покрытия сюда тоже
не вошли: шаблон включает измерение покрытия и обязывает замерить baseline,
а значение порога задаёт каждый проект индивидуально (см. ниже).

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
   вашему проекту не нужны (например, live-БД в тестах).
   Добавьте секцию «Project specifics» со своими
   правилами — она сознательно не заполнена в шаблоне. Исключение —
   секция Coverage: удалять её или её настройки можно только явным
   решением с причиной в «Project specifics» (см. `AGENTS.md` §Coverage).
4. Примите явное решение по покрытию — молча остаться без измерения
   нельзя: замерьте baseline полным unit-прогоном без threshold
   (команда в `AGENTS.md` §Coverage), запишите в «Project specifics»
   проценты, знаменатель (измеряемые сборки), конфигурацию и выборку,
   затем замените `{{COVERAGE_THRESHOLD}}` в `Directory.Build.props`
   на значение не выше baseline и проверьте, что один gate-прогон на
   неизменённом дереве проходит. Альтернатива — явный opt-out с
   причиной там же и сознательное отключение настроек гейта.
5. Проверьте сборку: `dotnet build` должен проходить на вашем SDK;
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
| `{{COVERAGE_THRESHOLD}}` | `Directory.Build.props` | порог покрытия 0–100 из замера baseline (см. `AGENTS.md` §Coverage), напр. `60` |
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
| `AGENTS.md` | `nextorm/AGENTS.md`: Build & toolchain (CPM, warnings-as-errors, per-OS `bin/obj`), ignore-aware поиск, Tests/Coverage (обязательный стек xUnit 4.0/MTP, замер baseline и явное решение по порогу), «.NET skills routing», Git, Conventions — с параметризацией проектных имён |
| `Directory.Build.props` | `nextorm/Directory.Build.props`: per-OS изоляция вывода, `Nullable`/`ImplicitUsings`/`LangVersion`, `TreatWarningsAsErrors`, `NuGetAuditMode=all`, `IsPackable=false` по умолчанию, настройки гейта покрытия (`coverlet.MTP` по `-p:CoverageGate=true`; порог — плейсхолдер проекта) |
| `Directory.Packages.props` | `nextorm/Directory.Packages.props`: каркас Central Package Management; активные пины обязательного тестового стека (xUnit 4.0/MTP/coverlet.MTP), остальные версии — примеры |
| `global.json` | `nextorm/global.json`: `rollForward: latestFeature`; блок `test.runner` (Microsoft.Testing.Platform) обязателен — это тестовый стек шаблона |
| `.gitattributes` / `.gitignore` | практика nextorm (CRLF в рабочем дереве, байт-точные baseline-файлы), обобщённая до шаблонов путей |
| `opencode.json` | каркас: `$schema`, `instructions: [AGENTS.md]`; привязки моделей и политики — проектные, не включены |
| `.opencode/skills/dotnet-pdca-overlay/` | generic-ядро `nextorm/.opencode/skills/nextorm-pdca/SKILL.md`: «Дизайн-база» (публичный API, SOLID/DRY, дизайн типов). Таблица роутinga скиллов не дублируется — канонична в `AGENTS.md` |
| `.opencode/skills/running-integration-tests/` | скелет по образцу одноимённого скилла nextorm: сериализация прогонов, frozen build, reconciliation по native xUnit ID. Провайдеры/переменные/wrapper — плейсхолдеры |
| `.opencode/skills/project-brainstorming/` | скелет оверлея по образцу `nextorm-brainstorming`: восстановить прежние решения до интервью, не смешивать дизайн/апрув спеки/разрешение реализации. Трекинг задач параметризован |

## Опциональные блоки (удалить, если не применимо)

- `.editorconfig`: блок RS0016/RS0017 — только с Microsoft.CodeAnalysis.PublicApiAnalyzers и `PublicAPI.Shipped.txt` рядом с проектами библиотек.
- `.opencode/skills/running-integration-tests/` — только если есть интеграционные тесты с реальной БД; тесты без БД — unit-тесты в своём проекте.
- гейт покрытия в `Directory.Build.props` и `AGENTS.md` §Coverage — отключается только явным решением с причиной в «Project specifics» при усыновлении, а не молчаливым удалением.
