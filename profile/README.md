# stit-core-app

Единое веб-приложение для карт и разборов четырёх методов, применяемых в стандарте `stit-core`: Карты
процесса-опыта и Карты реализации историй (методы Андрея Шапиро), Карты гипотез и Связанного
SWOT-анализа, LinkedSWOT (методы Александра Бындю). Метод переключается в шапке кабинета: вместе с ним
меняются холст или доска, управление ими, правая панель и словарь метода, а тёмная десктопная оболочка,
проекты и общий контекст остаются едиными. Карты редактируют вручную в браузере и вместе с ИИ-агентами
(`Claude Code, Codex, Antigravity`) через обычный REST API, в приложении готовятся к рабочей встрече и
ведут её вживую.

> `stit-core-app` is a single desktop workspace for four business and product mapping methods —
> Experience-Process Mapping and Story Implementation Mapping by Andrey Shapiro, Hypothesis Mapping and
> LinkedSWOT by Alexander Byndyu — built on the [stit-core](https://github.com/stit-core) open templates
> under Apache-2.0. Source files live in the project's `strategy/` repository with deterministic code
> sync (no LLM tokens spent on import/export), while humans edit maps in the browser and AI agents
> (`Claude Code, Codex, Antigravity`) work alongside through a plain REST API. The first method —
> Experience-Process Mapping (`xpm`) — is released and runs locally in Docker with one command
> (`make up`); the remaining three methods are being connected next on the same shell. These
> repositories are a read-only mirror of our private Gitea, and the documentation is in Russian.

## Статус

Выпущена и работает вживую первая версия приложения — общая оболочка кабинета и первый метод, **Карта
процесса-опыта** (`strategy app-v0.9.0`, `frontend v0.1.7`, `backend v0.1.2`, `infra v0.1.9`), со
встроенными проектами-примерами («Как работать со stit-core» и учебная карта клиники). Приложение
ставится на компьютер в Docker из готовых публичных образов GHCR одной командой `make up` из
репозитория [stit-core-app/infra](https://github.com/stit-core-app/infra) и тем же стеком
разворачивается на VPS.

Остальные три метода подключаются в то же приложение по образцу Карты процесса-опыта из наработок в
`strategy/`: следующей идёт **Карта гипотез**, затем параллельно **Карта реализации историй** и
**LinkedSWOT**. В версиях `0.x` API и схемы хранения развиваются по мере подключения методов.

## Как устроено

- **Один десктопный кабинет на четыре метода.** Кабинет рассчитан на ноутбук и широкий монитор
  (`1280`–`2560`, мобильной версии нет) в единой лаконичной тёмной оболочке (светлый рендер используется
  только при экспорте для печати). У всех методов общие проекты, комментарии, журнал правок с
  подтверждением допущений агента, метки и находки аудита.
- **Авторская точность каждого метода.** Нотация, визуальный строй карты и порядок работы строго следуют
  материалам автора метода — общая оболочка карту не перекрашивает и не упрощает. Приложение помогает
  подготовиться к встрече, а саму встречу ведут вживую, правя карту по ходу разговора.
- **Приложение без состояния (stateless) и обмен без траты токенов.** Во время работы карты живут в
  Postgres бэкенда, но источником истины остаётся git-репозиторий `strategy/` проекта заказчика. Код
  бэкенда сам за секунды проверяет, загружает и атомарно выгружает YAML-файлы карт и общего контекста без
  участия LLM; из этих файлов база полностью пересобирается одной командой (`make rebuild`) на любом
  компьютере.
- **ИИ-агенты — снаружи через обычный REST API.** Встроенного ИИ и MCP-прослоек в кабинете нет: человек
  работает с картой на холсте, а внешние агенты (`Claude Code, Codex, Antigravity`) после разового входа
  владельца (`make agent-login`) читают и обновляют карты через штатный REST API (`make api`).
- **Смысловые связи между методами.** Сущности разных слоёв адресуются по устойчивым авторским ID
  (`SWOT → Карта гипотез → Карта процесса-опыта → Карта реализации историй → продукт и код`); каждая
  связь хранит явный род отношения и пояснение смысла.
- **Инженерная дотошность и ресурсная гигиена.** Контракты проверяются сквозь все слои — от `strategy/`
  и `openapi.json` до живых контейнеров, браузера и чистоты логов без тихих `WARN`/`ERROR`. Локально стек
  слушает только `127.0.0.1` (`localhost`) и монтирует исключительно подключённые владельцем форки
  стратегий, а на VPS со сжатым разделом `zram` (`zstd`) контейнеры работают под явным `mem_limit` и
  выкатываются только через хаб `infra/` без ручных правок мимо Git.

## Быстрый старт

Локальная установка на Linux (Docker Engine 28+ и Compose 2.24.4+) скачивает готовые образы из GHCR и не
требует сборки фронтенда или Go:

```bash
git clone https://github.com/stit-core-app/infra ~/stit-app
cd ~/stit-app
make up
```

Первый запуск спросит логин и пароль локальной учётной записи и откроет кабинет на
`http://localhost:8800`. Подключение рабочих форков стратегий (`connect-strategies`), вход агента
(`make agent-login`), обновление (`make update`) и выкатка на свой VPS описаны в `README.md` репозитория
[infra](https://github.com/stit-core-app/infra).

## Репозитории

| Репозиторий | Назначение |
|---|---|
| [harness](https://github.com/stit-core-app/harness) | Корень проекта: карта `CLAUDE.md` (`AGENTS.md`), общие запреты сессии, обвязка `.claude/` и `.agents/`, скиллы `/init-root`, `/root-status`, `/plan-fact` |
| [strategy](https://github.com/stit-core-app/strategy) | Design-time источник истины (`docs/projects/app/`): продукт, дизайн-система, Карта реализации историй, экраны, макет, FSD-карта, домены, сервисы и ИТ-периметр |
| [frontend](https://github.com/stit-core-app/frontend) | Десктопный кабинет на React SPA: единая тёмная оболочка, проекты, холст и панели Карты процесса-опыта, подготовка к встрече |
| [backend](https://github.com/stit-core-app/backend) | Go HTTP-бэкенд: общий контекст проектов и карт, домен Карты процесса-опыта, атомарный обмен файлами со `strategy/`, REST API для кабинета и агентов |
| [infra](https://github.com/stit-core-app/infra) | Инфраструктурный хаб на Docker Compose: установка одной командой (`make up`), подключение стратегий, вход агента (`make api`), программы задач и выкатка на VPS (`make bump`) |

Для разработки проект собирается в одной папке: склонируйте `harness` в `~/git/stit-core-app/`,
остальные репозитории — вложенными папками внутрь неё, и запускайте сессию агента (`Claude Code, Codex,
Antigravity`) из корня.

## Рядом

- **Первоисточники методов:** Карта процесса-опыта — [ashapiro.ru/xpm](https://ashapiro.ru/xpm), Карта
  реализации историй — [ashapiro.ru/articles/sim](https://ashapiro.ru/articles/sim) (Андрей Шапиро);
  Карта гипотез — [картагипотез.рф](https://xn--80aajikek0bigwf.xn--p1ai), LinkedSWOT —
  [linkedswot.com](https://linkedswot.com) (Александр Бындю). `stit-core-app` — независимая инженерная
  реализация под лицензией **Apache-2.0**: товарные знаки, авторские тексты и логотипы не копируются.
- **Стандарт и шаблоны, на которых построено приложение:** [stit-core](https://github.com/stit-core). Об
  уязвимостях сообщайте приватно в Telegram [@gommgo](https://t.me/gommgo), а не в публичные Issues.
