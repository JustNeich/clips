# Shorts / Reels MP4 Downloader (Next.js)

Production video flow по умолчанию local-first: API, durable queue и worker
работают на одной активной машине, а handoff переносит state на вторую.
Операционные команды и границы состояния: [LOCAL_FIRST.md](./LOCAL_FIRST.md).
Render — только optional public/diagnostic service.

Простое приложение на Next.js:
- поле для ссылки (`YouTube Shorts`, `Instagram Reels`, `Facebook Reels`, `public Reddit posts`);
- история чатов: каждая ссылка = отдельный чат;
- скачивание видео в `mp4`;
- загрузка комментариев;
- загрузка до 300 самых залайканных комментариев;
- экспорт всех комментариев в `json`;
- Stage 2 пайплайн генерации контента через owner-managed workspace AI integrations:
  - скачивание видео + комментариев;
  - prompt-first `native_caption_v3` path:
    - `classicOneShot -> captionHighlighting? -> captionTranslation -> seo -> assemble` для Top/Bottom;
    - `storyOneShot -> captionHighlighting? -> captionTranslation -> seo -> assemble` для Lead/Main Caption;
  - product default для `classicOneShot` использует V6 visually anchored prompt, адаптированный под `classicOptions`;
  - быстрый `regenerate` использует тот же video-first baseline и переписывает только visible shortlist;
  - Shared Codex остаётся baseline runtime, а owner может отдельно перевести `classicOneShot`, `storyOneShot` и `regenerate` на Anthropic API или OpenRouter API.
- Channel onboarding теперь проходит через простой identity flow:
  - name;
  - username;
  - avatar optional;
  - Stage 2 дальше автоматически наследует workspace baseline.
- В Channel Manager -> Stage 2:
  - workspace defaults редактируют hard constraints, caption provider, one-shot model, prompt source и examples source;
  - workspace defaults редактируют default SEO prompt, который используется для description, hashtags и tags;
  - prompt/examples имеют понятные режимы default presets (`Base`, `Animals`) или custom;
  - на уровне канала можно оставить workspace default или включить отдельный prompt/examples override, включая SEO prompt для description/hashtags/tags;
  - channel examples override показывает `Default presets` отдельно от `Custom`, чтобы preset-кнопки не выглядели как ещё один слой одинаковых mode buttons;
  - на уровне канала выбирается active template type: `Top / Bottom` или `Lead / Main Caption`;
  - после выбора Stage 2 показывает только активный prompt-first contract: `classicOneShot` для `Top / Bottom` или `storyOneShot` для `Lead / Main Caption`.
- В Stage 3 publication planner удаление ролика из очереди не сбрасывает пользователя со страницы рендера:
  - карточка исчезает после локальной синхронизации очереди;
  - UI показывает success toast об удалении.
- Publication planner теперь работает как publishing workspace:
  - слева очередь по дням и слотам с фильтрами и быстрыми действиями;
  - справа sticky inspector выбранной публикации для времени, title/description/tags и delivery-настроек;
  - на мобильных inspector открывается drawer-ом, а не ломает основной список;
  - save/action/shift обновляют очередь локально и затем делают background revalidate без полного blocking refresh;
  - exact-time toggle больше не сбрасывается сам при клике, `Опубликовать сейчас` требует явного подтверждения вторым нажатием, а desktop inspector скроллится независимо от страницы;
  - фоновые refresh-и и same-chat live hydration после render/save/publication actions больше не перетягивают пользователя на Step 1/2 поверх его ручного выбора;
  - publication routes возвращают typed mutation errors (`code` + `field`), поэтому form-level и field-level ошибки показываются в правильном месте.
- Offline montage learning export описан в [`docs/montage-learning.md`](/Users/neich/Documents/Macedonian Imperium/clips automations/docs/montage-learning.md): v2 собирает `source_raw -> template_naive -> final_edited` и причинные `causal_edits`, а не просто копирует crop/focus/zoom параметры.

## 1. Установка зависимостей проекта

Требуется `Node.js 22`.

```bash
npm ci
```

## 2. Установка системных инструментов

Нужны:
- `yt-dlp` в `PATH`;
- `ffmpeg` и `ffprobe` в `PATH`;
- `codex` CLI;
- `@remotion/renderer` и `@remotion/bundler` для Stage 3 (выполните `npm install` после обновления `package.json`).
- `@remotion/cli` для подготовки headless-browser под рендер.

Пример для macOS (Homebrew):

```bash
brew install yt-dlp ffmpeg
```

Проверка:

```bash
yt-dlp --version
ffmpeg -version
ffprobe -version
codex --version
npx remotion --version
npx remotion browser ensure
```

## 3. Запуск

Production active-machine mode:

```bash
npm run build
npm run local:first:preflight
npm run local:first:start
```

Обычный dev server без production ownership supervisor:

```bash
npm run dev
```

Откройте:
`http://localhost:3000`

## Команда и роли

- Публичная регистрация закрыта: аккаунт редактора больше нельзя создать без owner/manager-issued invite.
- Для внешнего участника, который только подключает YouTube, owner/manager создаёт готовый аккаунт `channel_connector` на `/team`; система один раз показывает логин, сгенерированный пароль, ссылку `/connect/login` и готовую пересылаемую инструкцию. Каналы заранее не назначаются: участник создаёт их самостоятельно в `/connect`. Регистрация и accept-invite не нужны.
- Google OAuth для подключения YouTube всегда запрашивает явный выбор Google/Brand Account (`select_account` + `consent`). Участник должен выбрать отдельную строку нужного YouTube-канала/бизнес-аккаунта; если Google её не показывает, Clips не может получить этот канал через `channels.list(mine=true)` и подключение не следует продолжать.
- Тот же `POST /api/workspace/connectors` доступен локальному доверенному оператору с bearer scope `control:write`; `flow:read` и connector credentials provisioning не разрешают.
- `channel_connector` использует отдельную connector-session и портал `/connect`; обычная Clips session для этой роли не создаётся. Портал показывает только активные каналы, у которых `creator_user_id` равен текущему connector user. Старые explicit `connect` grants не дают видимость или доступ.
- В интерфейсе команды приглашение создаётся на конкретную почту; по умолчанию оно выдаёт полного редактора (`redactor`).
- Участника можно удалить из команды: активные сессии закрываются, channel grants отзываются, а исторические артефакты не каскадно удаляются.
- `redactor_limited` остаётся отдельной явной ролью для случаев, когда нужно оставить доступ к работе с каналом без права менять полный setup.
- `redactor_limited` с выданным channel access может открыть Channel Manager только в ограниченном режиме `Рендер`/`Ассеты`: загрузить фон/музыку, импортировать backup шаблона в настройки рендера канала, выбрать дефолтный фон/музыку и хронометраж. Бренд, Stage 2, Publishing setup, YouTube/OAuth, удаление ассетов, доступы и создание/удаление каналов остаются закрыты.
- В Step 3 `redactor_limited` с выданным channel access также может загружать фон/музыку, импортировать backup шаблона в текущий draft и менять время публикации.
- `owner` управляет workspace-wide AI integrations: Shared Codex как baseline executor и Anthropic/OpenRouter caption provider overlays.

## Как это работает

- UI хранит историю в backend-файле `.data/chat-history.json`.
- Каждый URL создает отдельный чат (или открывает уже существующий).
- UI отправляет ссылку на `POST /api/download`.
- API выбирает provider-specific source path, получает видео и возвращает клиенту `mp4` как attachment.
  - для hosted source download использует `Visolix` и один автоматический retry на transient/неполный provider response;
  - если hosted provider path не смог получить Instagram source, а paired local Stage 3 worker доступен, Step 1 ставит локальный `source-download` job и сохраняет возвращённый mp4 в обычный source cache;
  - hosted `YouTube` source download не уходит в `yt-dlp` fallback;
  - local/dev path по-прежнему может использовать `yt-dlp`, если это допустимо для конкретного runtime.
- UI может отправить ссылку на `POST /api/comments`.
- API получает комментарии провайдерно:
  - для `YouTube` сначала использует `YouTube Data API v3`;
  - если API временно недоступен или не настроен, может сделать fallback через `yt-dlp`;
  - для `Reddit` использует официальный `Reddit OAuth API`, а затем работает с media URL из `v.redd.it` / Reddit CDN;
  - для `Instagram / Facebook` сохраняется текущий `yt-dlp`-path;
  - если комментарии недоступны, source flow продолжает работу без них.
- После этого backend сортирует комментарии по лайкам и возвращает:
  - до 300 самых популярных комментариев,
  - `topComments` для preview,
  - `allComments` для локального inspect/export в пределах cap.
- UI может запустить Stage 2 через `POST /api/pipeline/stage2`.
- Stage 2:
  - скачивает видео и комментарии;
  - для `YouTube` использует тот же API-first comments path, а `yt-dlp` оставляет fallback-ом;
  - для `Reddit` не использует `Visolix`, а получает metadata/comments через OAuth и скачивает actual media URL напрямую;
  - если комментарии недоступны, продолжает пайплайн с доступными видео-метаданными;
  - извлекает адаптивно сэмплированный набор кадров из видео, а не фиксированные 3 stills;
  - ставит durable background run в очередь и продолжает его независимо от открытой вкладки;
  - использует format-specific prompt-first pipeline:
    - `classicOneShot` возвращает `formatPipeline: "classic_top_bottom"` и `classicOptions[]` с `top` / `bottom`;
    - `storyOneShot` возвращает `formatPipeline: "story_lead_main_caption"` и `storyOptions[]` с `lead` / `mainCaption`;
  - использует raw-block prompt contract:
    - `source_video_json`;
    - `examples_json` со всеми active examples из channel custom или workspace default source;
    - `format_contract_json`;
    - `hard_constraints_json`;
    - `user_instruction`;
  - не строит hidden prompt pool, не ранжирует, не скорит, не ограничивает per-source и не передаёт selected example ids для новых full runs;
  - если полный input превышает preflight/context limit, run fail-visible с examples count, prompt chars, stage и model вместо silent truncation;
  - quick regenerate переписывает только видимый shortlist без writer/critic/review loops;
  - clip trace export is forensic-oriented:
    - canonical causal inputs live in `stage2.causalInputs`;
    - per-stage prompt manifests live in `stage2.stageManifests`;
    - resolved worker mode / build / feature-flag truth lives in `stage2.execution`;
    - final outcome truth lives in `stage2.outcome`;
    - native caption sections live in `stage2.nativeCaptionV3`;
    - legacy / historical vNext audit sections remain in `stage2.vnext`;
    - export truncation is reported explicitly instead of being silently hidden;
  - owner observability is workspace-level:
    - `/admin/flows` shows a read-only operational journal across channels, source jobs, Stage 2 runs, Stage 3 jobs, render exports, publications, and compact deletion events;
    - the journal uses human-readable flow cards with clamped URL-like titles, clickable source links, quick trace download, MCP copy hints, and a sticky detail inspector;
    - flow timestamps distinguish chat creation from last activity, so created-today counters are not inflated by old videos that were rendered, edited, or repolled today;
    - Stage 3 preview/render/proxy attempts are exposed as a per-chat job ledger with typed errors such as `template_snapshot_drift`, worker target, attempts, payload, result, and job events;
    - `/api/admin/flows`, `/api/admin/audit-events`, and `/api/admin/mcp-tokens` are owner-only for browser sessions;
    - owner-created MCP tokens can read the same redacted flow data through `npm run mcp:flows` with `CLIPS_APP_URL` and `CLIPS_MCP_TOKEN`;
    - MCP write operations live on a separate control server, `npm run mcp:control`, and require an explicit `control:write` token scope; existing `flow:read` tokens remain read-only and are not upgraded automatically;
    - approved MacBook/Mac mini agent owner access uses `npm run mcp:owner` plus a full-scope machine credential from `/api/admin/mcp-machines`; this avoids recurring short-lived token creation while keeping revoke/audit/rotation visibility;
    - machine health checks live in `npm run macmini:healthcheck`; persistent Clips MCP plus Git/Render deployment setup is documented in [`docs/macmini-owner-mcp.md`](/Users/neich/Documents/Macedonian Imperium/clips automations/docs/macmini-owner-mcp.md);
    - redaction keeps prompts/model/provider/input/output diagnostics visible while removing API keys, cookies, OAuth/session/lease tokens, token hashes, encrypted credential blobs, passwords, and client secrets;
    - deleted videos are retained as compact audit facts: channel/publication/title/actor/time/remote-delete result, not a full generation trace;
  - worker rollout is fail-closed:
    - Stage 2 run aborts if `native_caption_v3` metadata is missing for new runs;
    - historical `vnext` payloads stay readable in trace/export and UI;
  - использует workspace-level AI integrations:
    - Shared Codex остаётся baseline executor и проходит owner-managed device auth через текущий UI control `Connect Codex`;
    - при `provider = codex` все Stage 2 stages идут через Shared Codex;
    - при `provider = anthropic` только `classicOneShot`, `storyOneShot` и `regenerate` идут через Anthropic API, а остальная orchestration остаётся на Shared Codex;
    - при `provider = openrouter` только `classicOneShot`, `storyOneShot` и `regenerate` идут через OpenRouter API, а остальная orchestration остаётся на Shared Codex;
  - workspace owner может переключить eligible caption-only stages на Anthropic API или OpenRouter API:
    - `classicOneShot`, `storyOneShot`, `regenerate`;
    - `captionTranslation`, `seo` и Stage 3 planner остаются на Shared Codex;
    - `seo` читает effective Stage 2 prompt config, поэтому канал может переопределить только свои правила description/hashtags/tags без смены caption provider;
    - ни Anthropic, ни OpenRouter не заменяют baseline Shared Codex integration целиком;
    - legacy `captionOptions.top/bottom` остаются compatibility adapter-ом для старых consumers, но новые story runs также сохраняют истинные `storyOptions.lead/mainCaption`;
    - length-only hard-constraint misses больше не обнуляют Stage 3 handoff: оператор всё равно получает выбранный caption в Step 3 и может дочистить длину уже там;
  - отдает live progress snapshot по шагам pipeline (`GET /api/pipeline/stage2?runId=...`);
  - возвращает структурированный JSON:
    - `finalists` (1-3)
    - `winner`
    - `titleOptions` (5 for the winner)
    - compatibility mirrors `captionOptions/finalPick` for downstream consumers
    - `progress`

### Stage 2 runtime state

- Durable run state хранится в основной app DB и переживает refresh/navigation:
  - queued/running/completed/failed status;
  - per-stage progress snapshot;
  - result payload и error payload.
- Workspace integration state для Stage 2 живёт отдельно от run-ов:
  - Shared Codex integration хранит workspace-scoped device-auth session и `CODEX_HOME`;
  - Anthropic/OpenRouter integrations хранят owner-managed API key + model и включаются только для eligible caption stages;
  - Stage 2 runtime fail-closed не делает silent fallback с Anthropic/OpenRouter обратно на Codex, если внешний provider выбран, но не готов.
- Старый Stage 2 refresh CLI оставлен только как compatibility stub и больше не обновляет examples corpus:

```bash
npm run stage2-worker
```

## Stage 3 рендер

- Финальный рендер и live preview для Stage 3 больше не должны нагружать production web service напрямую.
- В production тяжелые задачи Stage 3 выполняет локальный worker workspace:
  - `preview`
  - `render`
  - `source-download`
  - `agent-media-step`
- В local-first production локальный Next server на active machine является control plane:
  - auth
  - queue/jobs
  - artifacts
  - Codex orchestration
- Render-hosted server может дать тот же API как optional always-on/public
  surface, но не является зависимостью preview/render/recovery/handoff.
- `template-road` теперь считает card geometry и межстрочный интервал частью настоящего render contract:
  - правки `width / height / x / y` карточки влияют и на preview, и на render;
  - `line-height` верхнего и нижнего текста сохраняется без отката после autosave/reload;
  - custom font upload для `TOP/Lead` и `BOTTOM/Main` сохраняет файл как workspace asset и применяет его в editor preview, snapshot и final render;
  - `TOP/Lead` и `BOTTOM/Main` поддерживают template-level `text-shadow`, поэтому glow-заголовки из story-шаблонов собираются в Template Road и доходят до final render;
  - текст внутри окна исходного видео имеет отдельный template-level выбор font stack, а его обводка рисуется нижним слоем, чтобы stroke не перекрывал заливку букв;
  - режим цветного бейджа использует twitter-style векторную галочку, а не круглый fallback;
  - template defaults теперь могут задавать video adjustments (`brightness / exposure / contrast / saturation`), а Step 3 позволяет переопределить их отдельно для конкретного ролика без изменения самого шаблона.
  - Step 3 позволяет отдельно менять вертикальный масштаб исходного видео, чтобы сплющивать или растягивать только source slot без изменения текста, карточки или фона.
  - Step 3 позволяет менять длину готового ролика для конкретного draft, не меняя дефолт канала.
  - Step 3 позволяет отдельно регулировать громкость звука исходника и вручную добавлять highlight-spans к выбранным словам финального текста через палитру активных цветов шаблона.
- Добавлен агент монтажер:
  - `POST /api/stage3/optimize` и `POST /api/stage3/agent/run` используют local media subjobs для тяжелого анализа.
  - `POST /api/video/meta` возвращает длительность источника для UI-слайдера.

### Stage 3 template layout contract (обязательные правила)

- Высоты секций карточки фиксированы и одинаково интерпретируются в editor preview, template-lab и final render.
- Текст в `top` и `bottom` секциях обязан автоматически подстраиваться под доступный слот, чтобы визуально заполнять секцию и не оставлять крупных пустых зон.
- Любые изменения typography/padding допустимы только если не нарушают предыдущее правило на коротком, среднем и длинном тексте.
- Пользовательские шрифты считаются частью typography contract: файл должен применяться одинаково в editor preview, snapshot-backed preview и final render, а при недоступности asset-а текст обязан fallback-иться на обычный font stack без блокировки рендера.
- Запрещено менять поведение так, чтобы текст “выпадал” за границы секции или появлялись несоразмерные вертикальные gaps.

Подробный guide по интеграции и калибровке новых Stage 3 шаблонов:
- [docs/stage3-template-integration.md](/Users/neich/Documents/Macedonian Imperium/clips automations/docs/stage3-template-integration.md)

Подробный rollout-гайд: [docs/stage3-local-worker.md](/Users/neich/Documents/Macedonian Imperium/clips automations/docs/stage3-local-worker.md)

## Stage 3 local worker

- Поддерживаемые платформы v1:
  - `macOS arm64/x64`
  - `Windows x64`
- Web остаётся основным интерфейсом; в production local-first control plane
  запускается локально вместе с worker.
- Тяжёлые Stage 3 jobs (`preview`, `render`, `source-download`, `agent-media-step`) выполняет отдельное desktop-приложение `Clips Worker` на ПК текущего пользователя.
- Worker pairing доступен прямо из Stage 3 UI через deep link `clips-stage3-worker://pair?...` в блоке `Local Executor`.
- Worker после pairing считается персональным executor-ом: он claim-ит только jobs своего `userId` внутри workspace. Онлайн-worker другого редактора больше не делает текущего пользователя `Online` и не забирает его render/preview jobs.
- Локальный worker использует одну durable Stage 3 queue и три ограниченные линии: `render`, подготовка `media` и `source-download`. Редактор ставит job один раз; только worker решает, когда её можно запустить.
- Для Oracle render request может передавать `workItemId` и `revision`. Новая revision отменяет только ожидающую старую revision того же ролика; общий постоянный `chatId` канала больше не используется как ключ отмены.
- Local-first всегда допускает только один render. Legacy remote-worker mode
  может включить второй короткий render отдельной настройкой, но эта настройка
  игнорируется при `CLIPS_LOCAL_FIRST=1`.
- Admission проверяет общую нагрузку, macOS `memory_pressure`, свободный диск и рост swap. Открытые окна AdsPower/Chrome и имена посторонних процессов не считаются render jobs.
- Worker runtime не распаковывает серверный `node_modules` на чужой платформе: если manifest говорит, что `runtime-deps.tar.gz` собран не под текущий OS/CPU, Clips Worker делает локальный `npm install` и чинит native `esbuild`/`@rspack` bindings до claim jobs.
- CLI остаётся совместимым advanced fallback для разработки и поддержки:

```bash
npm run stage3-worker -- pair --server http://localhost:3000 --token <PAIRING_TOKEN>
npm run stage3-worker -- start
```

- Для production основной путь: установить unsigned internal artifact `Clips Worker` (`.dmg` / `.exe`), открыть Step 3 и нажать `Открыть Clips Worker`.
- Installer-файлы собираются в `output/desktop-worker` и не коммитятся.

Требования на машине пользователя:
- `Clips Worker` сам хранит config/logs/cache в совместимой worker home директории.
- `ffmpeg`, `ffprobe`, `yt-dlp` проверяются через managed tool setup и могут докачиваться по pinned manifest с `sha256`; если manifest не настроен, остаётся проверка уже установленных системных tools.
- локальный `Google Chrome` или `Microsoft Edge` желателен для Stage 3 render; если браузера нет, worker попробует подготовить Remotion Headless Shell сам.

## Stage 1 sources

- Поддерживаются ссылки на:
  - `youtube.com/shorts/...`
  - `instagram.com/reel/...`
  - `facebook.com/reel/...`
- Дополнительно редактор может загрузить один или несколько готовых `mp4` прямо в Stage 1.
- Если ролик уже полностью смонтирован, Step 1 даёт отдельное действие `В очередь YouTube`: один готовый `mp4` сохраняется как publishable export и ставится в обычную YouTube publication queue без Stage 2 и Stage 3 монтажа.
- Для Oracle/server-to-server ingestion поддерживается отдельный machine contract [`docs/publishing-api.md`](docs/publishing-api.md): create upload → streaming raw MP4 upload → idempotent commit → status polling. Oracle всегда передаёт точный `publishAt`; Clips не выбирает слот и не принимает browser/connector cookies или Google tokens как machine credential.
- В Step 1 есть чекбокс автозапуска Stage 2:
  - по умолчанию включён
  - если выключить, Step 2 стартует только вручную по кнопке `Генерировать варианты`
- Для загруженного `mp4` комментарии недоступны, но Step 2 и Step 3 продолжают работать по видеоконтексту.
- Если выбрать несколько `mp4`, Step 1 соберет их в один composite `upload://` source, после чего Stage 3 segment editor продолжит работать на единой таймлинии.
- Hosted Step 1 source cache перед сохранением нового внешнего исходника очищает старые не-upload cache entries и при `ENOSPC` делает одну аварийную очистку/повтор. Загруженные вручную `mp4` не удаляются автоматически как обычный cache.
- На Render дополнительно работает безопасная уборка persistent storage: перед сохранением Stage 3 artifacts, render exports и source cache приложение удаляет старые временные файлы, старые неактивные render exports и старые uploaded-source файлы, которые не привязаны к свежему чату, активному job или активной публикации. Если старый uploaded source уже удалён, старый чат попросит загрузить mp4 заново.

## Workspace AI integrations

Короткие термины, которые важно читать одинаково:

- `Shared Codex` = текущее UI имя baseline workspace integration, через которую проходит codex-backed часть Stage 2 и сопутствующие flows.
- `Stage 2 caption provider` = workspace-level routing policy для eligible caption-writing stages: `codex`, `anthropic` или `openrouter`.
- `workspace integrations` = owner-managed credentials/readiness layer для Stage 2 runtime.

### Shared Codex / `Connect Codex`

- В header UI по-прежнему есть статус `Shared Codex` и кнопка `Connect Codex`.
- Это owner-managed workspace integration, а не per-user feature toggle для конкретного редактора.
- При подключении приложение запускает `codex login --device-auth` и создаёт workspace-scoped `CODEX_HOME` внутри `CODEX_SESSIONS_DIR` (по умолчанию `.codex-user-sessions`).
- После статуса `Logged in` Shared Codex становится доступен как baseline executor для Stage 2 и связанных flows.

### Anthropic caption provider

- Owner настраивает его в `Channel Manager -> Общие настройки -> Caption provider`.
- Доступные поля:
  - `Shared Codex` / `Anthropic API`
  - `Anthropic model`
  - `Anthropic API key`
- Отдельный API surface:
  - `GET /api/workspace/integrations/anthropic`
  - `POST /api/workspace/integrations/anthropic` с `save` / `disconnect`
- Даже при включённом Anthropic provider Stage 2 всё ещё зависит от baseline Shared Codex, потому что non-eligible stages остаются на Codex path.

### OpenRouter caption provider

- Owner настраивает его в `Channel Manager -> Общие настройки -> Caption provider`.
- Доступные поля:
  - `Shared Codex` / `OpenRouter API`
  - `OpenRouter model`
  - `OpenRouter API key`
- Отдельный API surface:
  - `GET /api/workspace/integrations/openrouter`
  - `POST /api/workspace/integrations/openrouter` с `save` / `disconnect`
- Default OpenRouter model сейчас: `anthropic/claude-opus-4.7`.
- Даже при включённом OpenRouter provider Stage 2 всё ещё зависит от baseline Shared Codex, потому что non-eligible stages остаются на Codex path.

## Stage 2 спецификация

Этап 2 реализован как line-aware hybrid worker с одним внешним контрактом и несколькими runtime path внутри `native_caption_v3`.

Production line families:

- `classic_top_bottom` -> `classic_one_shot_v1`
  - `classicOneShot -> captionHighlighting? -> captionTranslation -> seo -> assemble`
- `story_lead_main_caption` -> `story_one_shot_v1`
  - `storyOneShot -> captionHighlighting? -> captionTranslation -> seo -> assemble`
- `oneShotReference` остаётся legacy/read/regenerate compatibility route, не active full-run route.

Provider-aware routing overlay:

- workspace хранит `stage2_caption_provider_json` с `provider: codex | anthropic | openrouter`, `anthropicModel` и `openrouterModel`;
- Anthropic или OpenRouter могут принимать только eligible caption-writing stages:
  - `classicOneShot`
  - `storyOneShot`
  - `regenerate`
- остальные stages продолжают идти через Shared Codex;
- если Anthropic/OpenRouter provider выбран, но integration/model/output невалидны, runtime падает fail-closed и не уходит в silent Codex fallback.

Финальный API-ответ содержит:
- `inputAnalysis`: grounding / audience summary / key cues;
- `formatPipeline`: `classic_top_bottom` или `story_lead_main_caption`;
- `classicOptions`: ровно 5 опций с `top` / `bottom` для classic;
- `storyOptions`: ровно 5 опций с `lead` / `mainCaption` для story;
- `captionOptions`: compatibility mirror для legacy consumers;
- `titleOptions`: ровно 5 заголовков;
- `finalPick`: выбор лучшей опции + причина;
- `seo`: description + tags block внутри того же Stage 2 run;
- `pipeline.execution.pathVariant`: явное различие между one-shot baseline и modular native path.

Инвариант success-path:
- successful Stage 2 run должен завершаться ровно 5 visible caption options;
- если после repair/validation нельзя собрать publishable shortlist из 5 distinct options, run падает явно, а не сохраняет противоречивый partial-success.

Дополнительная валидация:
- `TOP`: диапазон задается channel hard constraints; сам `TOP` трактуется как contextual hook / compressed setup, а не как буквальное описание скриншота;
- `BOTTOM`: диапазон задается channel hard constraints;
- сохраняются banned words / banned openers / anti-AI ограничения из worker config.
- `BOTTOM` больше не зависит от legacy правила `bottom quote required`; quoted opener допускается только если это естественно для конкретного клипа.
- Для reveal-клипов default policy: `hint, don't fully spoil`. `TOP` должен ввести в контекст и напряжение, а не пересказать весь payoff заранее.
- Во время shortlist assembly worker теперь мягко штрафует screenshot-style `TOP`-ы: comma-chained object lists, beat-by-beat narration, поздний why-care hook и другие inventory-first формулировки проигрывают hook-forward альтернативам.
- На social / meme clips Stage 2 теперь дополнительно предпочитает plain spoken / comment-native phrasing вместо synthetic editorial English. Псевдо-сленг и сконструированные выражения вроде `social math`, `human move`, `shared-room` и похожие конструкции получают мягкий penalty на shortlist.

Channel-specific mapping теперь задается через `Stage 2` в Channel Manager.

### Guided channel bootstrap and learning

- `+ New Channel` больше не создаёт канал сразу в старой edit-форме.
- Вместо этого открывается wizard, который проводит редактора через:
  - basics;
  - Stage 2 base settings;
  - reference links;
  - dynamic style picks.
- После добавления 10+ reference clips запускается отдельный LLM discovery pass.
- Этот pass генерирует около 20 human-readable style directions.
- Discovery обязан держать баланс между core high-fit directions, adjacent possibilities и smaller exploratory tail, а не просто перефразировать одни и те же reference narratives.
- Editor может выбрать много направлений, включая почти весь пул, и именно этот набор становится initial style prior канала.
- Если reference links меняются после discovery, старый style pool не пропадает автоматически: wizard помечает его как stale и ждёт явного regenerate.
- Дальше normal Stage 2 work может дообучать канал через:
  - `More like this`
  - `Less like this`
  - optional note
  - lightweight `selected option` signal
- Feedback хранится как bounded rolling memory: сильнее всего влияют последние ~30 реакций.
- При этом около 25% option space всегда остаётся exploratory, чтобы канал мог эволюционировать.

Подробная документация по новому learning layer:
- [docs/stage2-channel-learning.md](/Users/neich/Documents/Macedonian Imperium/clips automations/docs/stage2-channel-learning.md)

Primary Stage 2 control surface:
- owner редактирует workspace-wide defaults через `Default settings`;
- там же задаются:
  - `hard constraints`
  - prompt source: `system_prompt`, `animals_system_prompt` или custom workspace prompt
  - examples source: default presets `Base` / `Animals` или custom workspace JSON
  - one-shot model + reasoning
  - `Caption provider` для caption-only stages:
    - `Shared Codex`, `Anthropic API` или `OpenRouter API`
    - свободный `Anthropic model` field с дефолтом `claude-opus-4-6`
    - свободный `OpenRouter model` field с дефолтом `anthropic/claude-opus-4.7`
    - owner-only connect / update / disconnect для Anthropic API key
    - owner-only connect / update / disconnect для OpenRouter API key
- owner отдельно управляет baseline Shared Codex integration через header block `Shared Codex` / `Connect Codex`;
- у конкретного канала есть template type selector, channel-level hard constraints, optional prompt override и optional examples override;
- template type выбирается кнопками `Top / Bottom` и `Lead / Main Caption`; активная кнопка определяет, какой prompt contract, labels constraints и JSON examples placeholder показываются в Stage 2;
- prompt override может выбрать system preset или custom prompt;
- examples override сначала выбирает между `Default presets` и `Custom`; внутри default доступны `Base` и `Animals`, внутри custom доступны JSON или plain text;
- новых selector/writer/critic loops больше нет: active path идёт через prompt-first `classicOneShot` или `storyOneShot` по выбранному template type;
- UI во время генерации показывает активный pipeline step в реальном времени.

Anthropic setup links:
- [API keys](https://platform.claude.com/settings/keys)
- [Billing](https://platform.claude.com/settings/billing)
- [Pricing](https://docs.anthropic.com/en/docs/about-claude/pricing)

OpenRouter setup links:
- [API keys](https://openrouter.ai/settings/keys)
- [Credits](https://openrouter.ai/settings/credits/)
- [Pricing](https://openrouter.ai/pricing)

Publishing / YouTube queue:
- planner публикации остаётся offline, пока для канала не подключён YouTube OAuth и не выбран целевой YouTube-канал;
- успешный render сохраняет `render export`, но не создаёт queued-публикацию, если publishing integration ещё не готова.
- в Step 3 рядом с render доступен чекбокс `Опубликовать`: только при включённом флаге render ставится в publish queue, а UI заранее показывает ожидаемое время публикации.
- новые queued-публикации по умолчанию стартуют с выключенным `notify subscribers`; оператор включает уведомление подписчиков только явно для нужного канала или ролика.
- один chat/source clip не создаёт вторую активную публикацию: повторный render обновляет queued/paused/failed запись или возвращает уже uploading/scheduled/published запись без нового upload.
- готовый `mp4`, отправленный из Step 1 через `В очередь YouTube`, использует тот же planner, duplicate guard, slot settings, upload lease и retry/resume path, что и publication после Stage 3 render.
- channel-level duplicate guard fail-closed блокирует второй upload того же source URL или того же normalized title: проверка срабатывает при queue creation, ручном edit/retry/resume/publish-now и прямо перед YouTube upload.
- во время `uploading` planner блокирует конфликтующие действия, а сервер не принимает мутации, которые могли бы сбросить lease и породить второй YouTube upload.
- YouTube metadata sync для уже загруженных роликов сохраняет валидный `snippet.categoryId`; title/description можно безопасно исправлять и у scheduled, и у published видео без повторной загрузки и без изменения visibility.
- Machine Publishing API удаляет URL и пустую подпись `Source`/`Источник` из YouTube description на серверной границе; source URL остаётся только во внутренних receipts.
- YouTube upload использует сохранённый resumable session URL и lease heartbeat, поэтому после сбоя процесс продолжает тот же upload session вместо открытия дублирующего.
- YouTube publishing может быть разнесён по нескольким Google OAuth projects: канал сохраняет `oauthClientKey`, подключается и обновляет refresh token через выбранный project, а audit events фиксируют project key/label/number для будущего quota accounting.

Подробная документация по текущей Stage 2 архитектуре:
- [docs/stage2-runtime.md](/Users/neich/Documents/Macedonian Imperium/clips automations/docs/stage2-runtime.md)

## Переменные окружения (опционально)

- `CODEX_STAGE2_MODEL` — принудительно выбрать модель для `codex exec`.
- `CODEX_STAGE2_REASONING_EFFORT` — reasoning effort для Stage 2 worker (`low|medium|high|xhigh`, можно передать `extra-high`).
  В `next dev` по умолчанию используется `low`, чтобы тяжелые writer stages реже упирались в timeout.
- `CODEX_STAGE2_TIMEOUT_MS` — таймаут Stage 2 в миллисекундах.
- `CODEX_STAGE2_DESCRIPTION_REASONING_EFFORT` — отдельный reasoning effort для SEO-генерации.
- `CODEX_BIN` — путь к бинарнику codex, если Next.js не видит его в PATH.
  Пример для macOS app: `/Applications/Codex.app/Contents/Resources/codex`
- `STAGE2_MAX_CONCURRENT_RUNS` — параллелизм hosted Stage 2 run-ов. После апгрейда Render-плана разумный production starting point: `4`.
- `SOURCE_MAX_CONCURRENT_JOBS` — параллелизм hosted source intake/download jobs. Для production после scale-up обычно достаточно `4`.
- `CHANNEL_STYLE_DISCOVERY_MAX_CONCURRENT_RUNS` — параллелизм bootstrap style discovery/onboarding run-ов. Для production после scale-up обычно достаточно `4`.
- `HOSTED_SUBPROCESS_MAX_CONCURRENT` — общий лимит параллельных hosted subprocess-heavy задач (`codex`, `yt-dlp`, часть media/runtime helper paths). После апгрейда плана разумный starting point: `4`.
- `REMOTION_RENDER_TIMEOUT_MS` — таймаут Stage 3 рендера в миллисекундах.
- `STAGE3_DEFAULT_EXECUTION_TARGET` — `local|host`, seed/fallback для новых workspace и пустых значений в БД. Production starting point обычно `local`, даже если owner может вручную переключать workspace на `Хостинг`.
- `STAGE3_ALLOW_HOST_EXECUTION` — capability gate для host-heavy Stage 3 execution. Если `1`, owner увидит в `Channel Manager -> Общие настройки -> Рендер` оба режима: `Локальный executor` и `Хостинг`. Если `0`, owner не сможет выбрать `Хостинг` как workspace default, а уже сохранённый `host` будет честно fallback-иться в `local`.
- `STAGE3_HOST_MAX_CONCURRENT_JOBS` — сколько host Stage 3 job-ов можно выполнять одновременно, если аварийный host execution всё же включён. Безопасный production starting point после scale-up: `4`.
- `STAGE3_HOSTED_HEAVY_JOB_MAX_CONCURRENT` — shared slot gate для hosted `preview` / `render` / `editing-proxy` / `source-download`. После апгрейда плана разумный starting point: `4`.
- `STAGE3_WORKER_PAIRING_TTL_SEC` — TTL pairing token в секундах.
- `STAGE3_WORKER_SESSION_TTL_SEC` — TTL worker session token в секундах.
- `APP_BOOTSTRAP_SECRET` — обязателен в production и на Vercel для one-time owner bootstrap.
- `APP_ENCRYPTION_KEY` — нужен для хранения OAuth credential payloads публикации. Для production задавайте стабильный ключ, а не dev fallback.
- `YOUTUBE_DATA_API_KEY` — серверный API key для `YouTube Data API v3`. Это основной production path для комментариев YouTube с любых публичных каналов. Ownership/OAuth не нужны.
- `GOOGLE_OAUTH_CLIENT_ID` / `GOOGLE_OAUTH_CLIENT_SECRET` — legacy single-project config для подключения YouTube канала и публикации через OAuth.
- `YOUTUBE_OAUTH_CLIENTS_JSON` — multi-project config для YouTube publishing pool. Если задан, он заменяет legacy single-project config:

```json
[
  {
    "key": "primary",
    "label": "Clips API Project 1",
    "projectNumber": "122834058966",
    "clientId": "...apps.googleusercontent.com",
    "clientSecret": "...",
    "dailyUploadBudget": 8
  },
  {
    "key": "secondary",
    "label": "Clips API Project 2",
    "projectNumber": "123456789012",
    "clientId": "...apps.googleusercontent.com",
    "clientSecret": "...",
    "dailyUploadBudget": 8
  }
]
```

- `YOUTUBE_OAUTH_DEFAULT_CLIENT_KEY` — optional default project key from `YOUTUBE_OAUTH_CLIENTS_JSON`; if omitted, the first configured client is used.
- `YTDLP_COOKIES` / `YTDLP_COOKIES_PATH` — optional fallback для `yt-dlp` comments/metadata paths и локального worker media path. Для hosted YouTube source download production path теперь использует `Visolix` и не пытается идти в `yt-dlp`.
- `APP_STORAGE_MIN_FREE_MB` — минимальный свободный запас на persistent disk перед записью нового media-файла. Если места меньше, cleanup автоматически переходит в аварийный режим. Production default: `768`.
- `APP_STORAGE_RENDER_EXPORT_MAX_AGE_HOURS` / `APP_STORAGE_RENDER_EXPORT_EMERGENCY_MAX_AGE_HOURS` — сколько хранить неактивные render exports. Defaults: `168` часов в обычном режиме, `24` часа в аварийном. Файлы queued/uploading/paused/failed и scheduled без `youtube_video_id` защищены. После того как YouTube вернул непустой video id, локальный render и upload-source освобождаются ближайшей фоновой уборкой независимо от возраста; активная задача, использующая тот же source, сохраняет hard protection.
- `APP_STORAGE_UPLOADED_SOURCE_MAX_AGE_HOURS` / `APP_STORAGE_UPLOADED_SOURCE_EMERGENCY_MAX_AGE_HOURS` — сколько хранить uploaded-source mp4, которые уже не относятся к свежему чату, активному source/stage3 job или активной публикации. Defaults: `168` часов в обычном режиме, `24` часа в аварийном.
- `APP_STORAGE_RECENT_SOURCE_PROTECTION_HOURS` — сколько времени считать чат свежим для защиты его uploaded source от cleanup. Default: `168`.

Для Stage 3 local worker YouTube source сначала пробуется локально, но при user-specific anti-bot/IP отказе worker может сделать защищенный fallback через хост. Если Step 1/2 у всех проходит, а Stage 3 ломается только у одного редактора, сначала проверьте personal worker status текущего пользователя и runtime compatibility, затем локальный runtime/IP конкретной машины.

Hosted Step 1 source download:
- primary path: `Visolix`
- если Visolix вернул transient/infra error или неполный download job без `download_url`/`progress_url`/`id`, backend автоматически ждёт 5 секунд и делает ровно один повторный запрос
- если обе попытки не сработали, job падает с честной провайдерной причиной `Visolix`
- hosted runtime сознательно не запускает `yt-dlp` fallback для YouTube source download; `yt-dlp` остаётся для comments/metadata путей и local/dev сценариев

Ограничения comments fetch для YouTube:
- `comments disabled` — YouTube API честно вернёт, что комментарии отключены.
- `video unavailable / not found` — видео недоступно или удалено.
- `quota exceeded` — исчерпана квота `YouTube Data API`.
- `api auth/config broken` — серверный ключ невалиден или API не включён.
- если API временно падает, backend может сделать fallback через `yt-dlp`;
- если оба пути не сработали, источник всё равно можно продолжить без комментариев.

Шаблон:

```bash
cp .env.example .env.local
```

## Vercel deployment

Текущее приложение не является полностью Vercel-native. В серверной части оно использует:
- локальный `codex` CLI;
- `yt-dlp`;
- `ffmpeg` и `ffprobe`;
- локальную файловую БД `.data/app.db`.

Из-за этого на Vercel:
- UI и базовый auth shell могут собраться;
- полный `Step 2`, `Step 3`, workspace AI integrations и media pipeline в текущем виде не гарантированно заработают.

Если всё же нужен preview deploy:

1. В `Project Settings -> Build and Deployment`:
   - `Framework Preset` = `Next.js`
   - `Node.js Version` = `22.x`
   - `Build Command` = `npm run build`
   - `Install Command` = `npm install`
   - `Output Directory` = пусто
2. В `Environment Variables` добавьте:
   - `APP_BOOTSTRAP_SECRET`
   - `APP_ENCRYPTION_KEY`, если нужен YouTube OAuth/publishing
   - `GOOGLE_OAUTH_CLIENT_ID` и `GOOGLE_OAUTH_CLIENT_SECRET`, если нужен YouTube OAuth/publishing
   - при необходимости `APP_DATA_DIR` и `CODEX_SESSIONS_DIR`
   - при желании tuning vars из `.env.example`
3. Не задавайте `CODEX_BIN=/Applications/...` на Vercel. Этот путь работает только локально на macOS.

На Vercel приложение теперь по умолчанию использует:
- `APP_DATA_DIR=/tmp/clips-automations-data`
- `CODEX_SESSIONS_DIR=/tmp/clips-automations-codex-sessions`

Это убирает проблему записи в read-only deployment bundle, но не делает автоматически доступными системные бинарники вроде `yt-dlp`, `ffmpeg` и локального `codex`.

Если нужен рабочий production для всего пайплайна, а не только UI preview, выносите backend на VM/container, где можно поставить `codex`, `yt-dlp`, `ffmpeg` и держать постоянное файловое хранилище.

## Render deployment (optional)

Render не нужен для production video flow. Он допустим как отдельно выбранный
public UI/API или diagnostic service. Blueprint отключает auto-deploy и hosted
Stage 3 execution; Render health/credentials/deploy не входят в local-first
preflight.

Если такой optional сервис явно нужен, используйте `Docker` runtime:

1. Подключите репозиторий к Render.
2. Создайте `Web Service` с `Docker` runtime
3. Выберите `Starter` или выше
4. Добавьте persistent disk на `/var/data`
5. Добавьте `APP_BOOTSTRAP_SECRET`
6. Если нужен YouTube OAuth/publishing, добавьте:
   - `APP_ENCRYPTION_KEY`
   - `GOOGLE_OAUTH_CLIENT_ID`
   - `GOOGLE_OAUTH_CLIENT_SECRET`
7. Если YouTube отвечает `Sign in to confirm you’re not a bot`, добавьте:
   - `YTDLP_COOKIES_PATH=/var/data/yt-dlp/cookies.txt`
   - или `YTDLP_COOKIES` с содержимым `cookies.txt`

В репозитории уже есть:
- `Dockerfile` с установкой `yt-dlp`, `ffmpeg`, `ffprobe` и `codex`
- `render.yaml` с регионом `Frankfurt`, `Starter` plan, mount path `/var/data`,
  отключёнными auto-deploy и hosted Stage 3 execution

Для `Starter` имеет смысл сразу зажать фоновые очереди:
- `STAGE2_MAX_CONCURRENT_RUNS=1`
- `SOURCE_MAX_CONCURRENT_JOBS=1`

Иначе несколько одновременных Stage 1/Stage 2 задач могут упереться в лимит памяти инстанса раньше, чем Render успеет восстановить сервис.

Если hosted instance всё же упал во время `Stage 1` / `Stage 2`, после следующего boot такие задачи не должны автоматически продолжаться по кругу. Их лучше запускать вручную после восстановления сервиса, иначе можно поймать restart-loop на маленьком инстансе.

Если сервис создан как native `Node` web service, он не увидит системные бинарники. В этом случае создайте новый Docker-based service или переведите сервис на `runtime: docker` через Render Blueprint.

## Ограничения

- Работают только публичные ссылки.
- Если у пользователя нет `yt-dlp`/`ffmpeg`/`ffprobe` и managed tool manifest не настроен для его платформы, Stage 3 local worker не сможет выполнять preview/render/source-download.
- Для полноценного Stage 2 нужен готовый workspace AI runtime:
  - Shared Codex должен быть подключён владельцем как baseline executor;
  - если `Caption provider = Anthropic API`, дополнительно нужен проверенный Anthropic API key и model;
  - если `Caption provider = OpenRouter API`, дополнительно нужен проверенный OpenRouter API key и model.
- Количество комментариев зависит от того, что реально отдаёт источник/экстрактор `yt-dlp`.
- Используйте только контент, на который у вас есть права.
