# Спецификация: namespace scope и правки по ревью

Ветка `namespace-scope-pt`, версия 1.5.0. Документ описывает **всё, что ветка добавляет
относительно `main`**, в четырёх частях:

1. **Часть I** — сам механизм namespace scope: настройка `kubi.namespaceScope`, реестр
   скоупов, перезапись flags у namespaced-чтений и публикация скоупа из панели.
2. **Часть II** — четыре правки (находки 11–14) по итогам ревью сравнения ветвей
   `namespace-scope` и `namespace-scope-pt`. Они не меняют сам механизм скоупа, только его края.
3. **Часть III** — три правки вне исходного ревью: правка A — зависание `kubectl edit` на
   VS Code Server, правка B — переполнение буфера вывода на cluster-wide списках, правка В —
   редактирование значения ключа секрета из drawer'а.

---

# Часть I. Механизм namespace scope

## Настройка

[`kubi.namespaceScope`](package.json:183) — строковая настройка с двумя значениями:

- `kubeconfig` (по умолчанию) — namespaced-чтения следуют за namespace, выбранным в пикере
  дашборда, вместо `--all-namespaces`;
- `off` — прежнее поведение: каждое чтение кластерно-scope, пикер только фильтрует строки
  на экране.

Описание в [`package.json:183`](package.json:183) и строка в таблице настроек
[`README.md:406`](README.md:406) добавлены этой веткой.

## Зачем

Namespace-ограниченный аккаунт — ServiceAccount, привязанный к своим namespace, обычный
случай на managed-кластерах — получает отказ на каждый cluster-scope список:

```
Error from server (Forbidden): pods is forbidden: User
"system:serviceaccount:…:…" cannot list resource "pods" in API group ""
at the cluster scope
```

Одна такая выборка роняет всю страницу. Скоуп переводит чтения на `-n <ns>`, где права
у аккаунта есть.

## Реестр скоупов — `src/kubectl.ts`

Пер-контекстное хранилище опубликованных namespace — [`src/kubectl.ts:29`](src/kubectl.ts:29):

```ts
const scopedNamespaces = new Map<string, string>();
```

Ключ — имя контекста, а не поле панели: несколько дашбордов, открытых на разных кластерах,
не воюют за одно значение. Мутации не переписываются никогда: тихая перезапись namespace
не должна действовать на чужой объект.

- [`scopeEnabled()`](src/kubectl.ts:32) — читает настройку; `off` возвращает `false`.
- [`scopedNamespace()`](src/kubectl.ts:37) — внутренняя: опубликованный namespace контекста,
  если скоуп включён.
- [`setNamespaceScope()`](src/kubectl.ts:46) — публикация из панели. Без namespace или с
  маркером `ALL_NAMESPACES` скоуп снимается, чтения возвращаются на cluster scope.

## `readScope()` — перезапись flags чтений

[`readScope()`](src/kubectl.ts:189) решает, какой namespace-флаг получить вызову, который
«оставил выбор открытым»:

| Что передал вызывающий | Что подставляется |
| --- | --- |
| Явный namespace | `['-n', ns]` — без изменений |
| Ничего (cluster-scoped вид) | `[]` — без изменений |
| `ALL_NAMESPACES` + скооп опубликован | `['-n', <scoped>]` |
| `ALL_NAMESPACES` без скоупа | `['--all-namespaces']` |

Ключевой факт, проверенный на реальном кластере: `kubectl` игнорирует `-n` для
cluster-scoped видов, поэтому скоуп влияет только на namespaced-виды и страницы, читающие
namespaced-данные.

`run()` ([`src/kubectl.ts:146`](src/kubectl.ts:146)) argv не переписывает — комментарий к
нему ([`src/kubectl.ts:143`](src/kubectl.ts:143)) фиксирует правило: скоуп применяется до
`run`, мутации не переписываются никогда.

## Места применения

- [`list()`](src/kubectl.ts:390) — построение argv заменено на
  [`readScope()`](src/kubectl.ts:397); это все таблицы видов и колокол.
- [`metrics()`](src/kubectl.ts:547) — pod-метрики namespaced, как любое чтение: URL строится
  с namespace-путём ([`src/kubectl.ts:556`](src/kubectl.ts:556)) для `pods`; node-метрики
  cluster-scoped по природе и остаются без пути.
- [`eventsFor()`](src/kubectl.ts:584) — события cluster-scoped объекта пишутся в `default`,
  поэтому ищутся по всем namespace — что ограниченному аккаунту запрещено; вызов идёт через
  [`readScope(namespace ?? ALL_NAMESPACES, …)`](src/kubectl.ts:596).

## Публикация скоупа — `src/panel.ts`

Три места вызывают [`setNamespaceScope()`](src/kubectl.ts:46):

- Обработчик `setNamespace` ([`src/panel.ts:768`](src/panel.ts:768)) — выбор в пикере:
  публикация namespace, сохранение в `workspaceState`, [`events.invalidate()`](src/events.ts:198)
  и перезагрузка scope-sensitive страницы (см. находку 13).
- Обработчик настройки ([`src/panel.ts:517`](src/panel.ts:517)) — включение/выключение
  `kubi.namespaceScope` применяется к открытым дашбордам сразу, без перезагрузки окна.
- [`bootstrap()`](src/panel.ts:920) — namespace публикуется **до** первой загрузки, иначе на
  ограниченном аккаунте загрузка умерла бы на cluster-scope Forbidden раньше, чем пикер
  появится на экране ([`src/panel.ts:963`](src/panel.ts:963)).

## Инвалидация колокола — `src/events.ts`

Хранилище событий одно на контекст и держит issues, прочитанные под старым скоупом, поэтому
при любой смене скоупа вызывается новый метод [`invalidate()`](src/events.ts:198):

```ts
invalidate(): void {
  this.fetchedAt = 0;
  this.inFlight = undefined;
  this.abort.abort();
  this.abort = new AbortController();
}
```

Он сбрасывает свежесть (следующий `refresh()` реально сходится в кластер) и **убивает**
текущую выборку, а не оставляет её догорать: она была скоуплена на namespace, который
пользователь только что покинул, и её `ingest` снова проставил бы свежесть, спрятав issues
нового скоупа на целый опрос.

Попутно [`refresh()`](src/events.ts:169) перестроен с `??=` на явную проверку с фиксацией
владения: `.finally` чистит `inFlight` только если тот всё ещё указывает на этот запуск
([`src/events.ts:181`](src/events.ts:181)) — иначе `invalidate`, заменивший запущенную
выборку, был бы затёр её завершением. Комментарий в `retain()`
([`src/events.ts:137`](src/events.ts:137)) приведён в соответствие с реальностью (находка 12).

---

# Часть II. Находки 11–14

## Находка 11. Дашборд открывается суженным для любого контекста с объявленным namespace

### Где

[`defaultNamespace()`](src/panel.ts:1014), вызов — [`bootstrap()`](src/panel.ts:920).

### Проблема

При настройке по умолчанию (`kubeconfig`) любой контекст, у которого в kubeconfig объявлен
namespace, открывается отфильтрованным по нему. А объявлен он почти всегда: `default`,
`kube-system`, либо то, что осталось от последнего `kubectl -n`.

Сценарий отказа: у пользователя полные права на кластер, в контексте стоит
`namespace: default`. Дашборд открывается на `default`, где лежит два пода, и выглядит
пустым. Пользователь делает вывод, что кластер пуст, и не трогает пикер.

### Правка

Стартовать всегда с `ALL_NAMESPACES`, а объявленный namespace брать только тогда, когда
аккаунт действительно не может читать на cluster scope. Проверка — один вызов
`kubectl auth can-i list pods --all-namespaces`: на ограниченном ServiceAccount он печатает
`no` и выходит с кодом 1, на полноправном — `yes` и 0. Это SelfSubjectAccessReview, один
round-trip без листинга.

**`src/kubectl.ts`** — [`canListAllNamespaces()`](src/kubectl.ts:65):

```ts
export async function canListAllNamespaces(context: string): Promise<boolean> {
  try {
    await run(['auth', 'can-i', 'list', 'pods', '--all-namespaces'], context, 8000);
    return true;
  } catch {
    return false;
  }
}
```

Мемоизация не нужна: `defaultNamespace()` вызывается только при `!this.namespace`, а
`this.namespace` пишется в `workspaceState` при первом же выборе — то есть один вызов на
контекст за всё время жизни установки.

**`src/panel.ts`** — [`defaultNamespace()`](src/panel.ts:1014) асинхронная:

```ts
private async defaultNamespace(): Promise<string> {
  const declared = this.contextInfo?.namespace;
  if (!k.scopeEnabled() || !declared) {
    return k.ALL_NAMESPACES;
  }
  return (await k.canListAllNamespaces(this.contextName)) ? k.ALL_NAMESPACES : declared;
}
```

Вызов в [`bootstrap()`](src/panel.ts:920):

```ts
if (!this.namespace) {
  this.namespace = await this.defaultNamespace();
}
```

### Почему не «поймать Forbidden и повторить»

Вариант «стартовать широко, поймать cluster-scope Forbidden в первой загрузке, сузиться и
перезагрузить» выглядит дешевле, но требует подавить ошибку в
[`loadKind()`](src/panel.ts:1506) — иначе пользователь увидит баннер и тост
[`notifyError()`](src/panel.ts:618) перед тем, как всё заработает. Подавление ошибки по
регэкспу на текст stderr хрупче, чем один явный вопрос кластеру.

### Файлы

- [`src/kubectl.ts`](src/kubectl.ts:65) — новый экспорт.
- [`src/panel.ts`](src/panel.ts:1014) — `defaultNamespace()` и его вызов в `bootstrap()`.
- [`CHANGELOG.md`](CHANGELOG.md) — запись про `kubi.namespaceScope` в блоке 1.5.0.

### Риск

- Один дополнительный вызов kubectl на контекст, и только для контекстов с объявленным
  namespace. Повторяется лишь если пользователь ни разу не выбрал namespace в пикере.
- Сохранённый выбор пользователя (`workspaceState`) по-прежнему главнее: проверка
  выполняется только при `!this.namespace`, то есть на первом открытии контекста.
- Недоступный кластер трактуется как «нельзя» — дашборд откроется суженным и всё равно
  покажет ошибку загрузки. Поведение не хуже текущего.
- `bootstrap()` теперь ждёт этот вызов перед первой загрузкой. Таймаут 8 с, и только на
  первом открытии контекста; на недоступном кластере это добавляет до 8 с к появлению
  ошибки. Если это неприемлемо — понизить таймаут до 3 с: ответ SelfSubjectAccessReview
  приходит за один round-trip.

### Проверка

```sh
kubectl auth can-i list pods --all-namespaces   # ограниченный аккаунт: no, exit 1
kubectl auth can-i list pods -n <ns>            # он же: yes, exit 0
```

1. Контекст с `namespace: default` и полными правами → дашборд открывается на
   **All namespaces**, таблица Nodes/Pods заполнена.
2. Контекст ограниченного ServiceAccount с объявленным namespace → открывается на этом
   namespace, баннера Forbidden нет.
3. Тот же ограниченный контекст без объявленного namespace → открывается на
   All namespaces и падает с Forbidden, как и раньше (сужать не чему).

---

## Находка 12. Очистка `inFlight` в `retain()` и неверный комментарий

### Где

[`retain()`](src/events.ts:123), строки [137–139](src/events.ts:137).

### Проблема

Старый комментарий утверждал, что без сброса `inFlight` следующий дашборд присоединится к
мёртвому промису. Это не так: прерванный `run` отклоняется, и его собственный `.finally`
уже очищает `inFlight`, если тот всё ещё указывает на этот запуск.

Строки при этом не вредны. Между `abort()` и выполнением `.finally` проходит как минимум
один тик микротасков; если бы панель успела открыться в этом тике, её первый `poll()` увидел
бы старый `inFlight` и присоединился бы к отклоняющемуся промису. На практике это недостижимо
(закрытие и открытие дашборда — разные задачи), но защита корректна и стоит две строки.

### Правка

Правка — только комментарий. Удаление строк было бы изменением поведения ради выигрыша в две
строки, а находка жалуется именно на вводящий в заблуждение текст:

```ts
this.abort.abort();
// The abort's rejection lands a tick later; a dashboard opened in that
// tick would otherwise join it and skip its first poll.
this.inFlight = undefined;
```

### Файлы

- [`src/events.ts:137`](src/events.ts:137) — комментарий.

### Риск

Нет. Поведение не меняется.

### Проверка

Чтение диффа. Отдельной проверки не требует.

---

## Находка 13. Смена namespace перезагружает cluster-scoped вкладку

### Где

Обработчик `setNamespace` — [`src/panel.ts:768`](src/panel.ts:768), и симметричный
обработчик настройки — [`src/panel.ts:517`](src/panel.ts:517).

### Проблема

`this.load(this.activeKind)` выполняется для любой открытой страницы. Если открыта вкладка
Nodes (или Namespaces, CRD, ClusterRoles — любой cluster-scoped вид), смена namespace не
может изменить её строки: [`loadKind()`](src/panel.ts:1506) передаёт `undefined` для
не-namespaced видов, и `readScope` возвращает пустой список флагов. То есть это лишний
вызов kubectl, лишний спиннер и лишняя перерисовка таблицы на каждое нажатие пикера.

`cancelLoad()` там же гасит загрузку, которую смена скоупа тоже не затрагивает.

### Правка

Один хелпер, отвечающий на вопрос «зависит ли полезная нагрузка этой страницы от скоупа».
Он же нужен находке 14, поэтому вводится один раз.

**`src/panel.ts`**, рядом с [`cacheKey()`](src/panel.ts:1037) —
[`scopeSensitive()`](src/panel.ts:1027):

```ts
private scopeSensitive(kindId: string): boolean {
  return kindId === 'overview' || kindId === 'notifications' || Boolean(this.kind(kindId)?.namespaced);
}
```

`this.kind()` ([`src/panel.ts:544`](src/panel.ts:544)), а не `kindById()`, — чтобы custom
виды, объявленные кластером, тоже учитывались.

Обработчик `setNamespace` ([`src/panel.ts:768`](src/panel.ts:768)):

```ts
if (k.scopeEnabled() && previous !== message.namespace) {
  this.events.invalidate();
  if (this.scopeSensitive(this.activeKind)) {
    this.cancelLoad();
    await this.load(this.activeKind);
  }
}
```

Обработчик настройки ([`src/panel.ts:517`](src/panel.ts:517)):

```ts
if (e.affectsConfiguration('kubi.namespaceScope')) {
  k.setNamespaceScope(this.contextName, this.namespace);
  this.events.invalidate();
  if (this.scopeSensitive(this.activeKind)) {
    this.cancelLoad();
    void this.load(this.activeKind);
  }
}
```

`this.events.invalidate()` остаётся вне условия: колокол читает события, а это
namespaced-вид, независимо от того, что открыто на экране.

`this.cache.clearContext(...)` из обоих обработчиков удалён — его заменяет находка 14.

### Файлы

- [`src/panel.ts`](src/panel.ts:1027) — новый `scopeSensitive()`, два обработчика.

### Риск

- Overview остаётся в списке «зависит»: [`loadOverview()`](src/panel.ts:1697) читает поды
  под скоупом.
- Если в полёте загрузка другого вида, чем `activeKind`, она не отменяется. Такого состояния
  нет: [`load()`](src/panel.ts:1254) вытесняет предыдущую загрузку при смене вида.

### Проверка

Временный wrapper на `kubi.kubectlPath`, логирующий argv:

```sh
#!/bin/sh
echo "$@" >> /tmp/kubi-calls.log
exec kubectl "$@"
```

1. Открыть Nodes, переключить namespace в пикере → в логе **нет** новых строк, спиннер не
   появляется.
2. Открыть Pods, переключить namespace → ровно один `get pods -n <новый>`, спиннер есть.
3. Открыть Overview, переключить namespace → загрузка Overview происходит.
4. Открыть About, переключить namespace → загрузки нет.

---

## Находка 14. Смена namespace стирает весь кэш контекста

### Где

[`cacheKey()`](src/panel.ts:1037) и старые вызовы `clearContext` в обоих обработчиках.

### Проблема

Ключ кэша не содержал namespace, поэтому строки, прочитанные под одним скоупом, лежали под тем
же ключом, что и строки другого. Чтобы не отдать их как чужие, оба обработчика вызывали
`clearContext()` — и стирали **всё** для контекста: строки всех видов, список пространств
имён, список CRD-видов.

Сценарий отказа: пользователь смотрит поды в `prod`, переключается в `staging`, потом
возвращается в `prod`. Второй возврат — снова полная загрузка с нуля и пустая таблица на
время запроса, хотя данные `prod` никуда не девались и лежали в кэше минуту назад.

Побочно: стирался и `customkinds`, из-за чего рельс терял custom-виды до следующего
`discoverCustomKinds()`.

### Правка

Внести скоуп в ключ. Тогда переключение namespace читает другую запись, а не чужую, и
стирать ничего не нужно.

**`src/panel.ts`** — [`cacheKey()`](src/panel.ts:1037):

```ts
private cacheKey(kindId: string): string {
  return DashboardCache.key(
    this.contextName,
    kindId,
    this.scopeSensitive(kindId) && k.scopeEnabled() ? this.namespace : undefined
  );
}
```

Все места вызова остаются без изменений: `scopeSensitive` сам решает, входит ли скоуп в ключ.
Это важно для `customkinds` ([`src/panel.ts:1653`](src/panel.ts:1653)) и `about`
([`src/panel.ts:1842`](src/panel.ts:1842)) — они общие для всех скоупов, иначе рельс терял бы
custom-виды при каждом переключении.

Ключи `describe` и `events` ([`src/panel.ts:1899`](src/panel.ts:1899),
[`1929`](src/panel.ts:1929)) строятся напрямую через `DashboardCache.key` с namespace
объекта, а не через `cacheKey()`, и правкой не затрагиваются. Список namespace пикера — тоже
([`src/panel.ts:979`](src/panel.ts:979)).

**`src/cache.ts`** — метод `clearContext()` удалён целиком; комментарий к
[`key()`](src/cache.ts:133) переписан:

```ts
/**
 * Namespace is part of the key for entries that are scoped to one — a
 * namespaced kind's rows under a namespace scope, a describe or events
 * payload. Entries that span every namespace pass undefined.
 */
```

### Что меняется в поведении

- Переключение namespace больше не стирает кэш: возврат на прежний namespace рисует строки
  сразу, помеченные `stale`, и обновляет их в фоне — как при любом другом кэшированном
  открытии ([`postCached()`](src/panel.ts:1047)).
- `events.invalidate()` остаётся: хранилище событий одно на контекст и держит issues,
  прочитанные под старым скоупом (см. Часть I).
- Записи, лежащие под старым ключом `''`, для scope-sensitive видов становятся
  недостижимыми. Они не удаляются явно, а вычищаются обычным путём: `MAX_AGE_MS` (7 дней,
  [`src/cache.ts:47`](src/cache.ts:47)) или `MAX_ENTRIES` (240,
  [`src/cache.ts:50`](src/cache.ts:50)) в [`prune()`](src/cache.ts:199). Миграция не нужна.
- `metrics.seed()` ([`src/panel.ts:473`](src/panel.ts:473)) на самом первом открытии
  контекста получит ключ без скоупа (`this.namespace` ещё не определён), то есть ничего не
  засеет. На первом открытии кэша и так нет; на последующих `this.namespace` уже прочитан из
  `workspaceState` — порядок инициализации верный.

### Обязательная часть правки: порядок в `bootstrap()`

[`postNotifications()`](src/panel.ts:1070) вызывался **до** того, как `bootstrap()`
определяет `this.namespace`. С ключом, зависящим от скоупа, это записало бы снимок колокола
под ключ без namespace, а следующий опрос — уже под ключом со скоупом. Две записи вместо
одной, первая навсегда мёртвая.

Правка — перенести вызов внутрь `try`, сразу после публикации namespace
([`src/panel.ts:976`](src/panel.ts:976)):

```ts
if (!this.namespace) {
  this.namespace = await this.defaultNamespace();
}
k.setNamespaceScope(this.contextName, this.namespace);
this.post({ type: 'namespace', namespace: this.namespace });
// The bell paints with the first frame, from whatever the store holds —
// the last session's issues until the first poll lands. Posted after the
// namespace is known, so the snapshot is cached under the scope it was
// read in.
this.postNotifications();
```

Порядок относительно первой загрузки не меняется: `postNotifications()` по-прежнему
выполняется до `await this.load(...)`.

### Риск

- Кэш растёт: каждый просмотренный namespace добавляет до ~15 записей. `MAX_ENTRIES = 240`
  ограничивает сверху, вытесняя самые старые записи — в том числе других контекстов.
  Приемлемо: цена — повторная загрузка, а не ошибка.
- `scopeSensitive()` вызывается на каждый `cacheKey()`, то есть на каждую загрузку и каждый
  `postCached`. Это поиск по массиву из ~40 элементов — на фоне запуска kubectl незаметно.

### Проверка

1. Открыть Pods в namespace A, дождаться строк. Переключить на B, дождаться строк.
   Вернуться на A → строки появляются **до** ответа kubectl (нет пустой таблицы со
   спиннером), затем тихо обновляются.
2. То же для Overview.
3. Открыть Nodes, переключить namespace → строки не мигают и не перезагружаются (ключ не
   изменился).
4. Открыть About, переключить namespace → страница не перезагружается.
5. Переключить `kubi.namespaceScope` в `off` и обратно → таблица перезагружается один раз на
   каждое переключение, кэш не стирается.
6. Рельс: custom-виды не пропадают при переключении namespace.

---

# Часть III. Правки вне исходного ревью

## Правка A. `kubectl edit` зависает на VS Code Server

### Где

Поток правки в панели: [`runEdit()`](src/panel.ts:2009), [`isRemoteEditor()`](src/panel.ts:2033),
[`editInWorkspace()`](src/panel.ts:2047), вызов — `case 'edit'` в
[`runAction()`](src/panel.ts:2139). В kubectl: [`getYaml()`](src/kubectl.ts:626),
[`applyFile()`](src/kubectl.ts:901), [`applyText()`](src/kubectl.ts:913).

### Проблема

`code --wait` блокируется до закрытия вкладки — на это рассчитан весь механизм `kubectl edit`.
Но в extension host, работающем внутри VS Code Server (Remote SSH/WSL, dev containers,
code-server), `code --wait` **не возвращается после закрытия вкладки**: процесс редактора
остаётся привязан к окну сервера. kubectl ждёт редактор, [`edit()`](src/kubectl.ts:866) ждёт
kubectl, промис висит вечно — объект навсегда помечен «editing», кнопка заблокирована.

В web-UI (code-server, vscode.dev) локального бинарника `code` может не быть вовсе.

### Правка

В server-окружении `code --wait` не запускается: объект читается
[`getYaml()`](src/kubectl.ts:626), пишется в **реальный файл** во временном каталоге extension
host (та же машина, где работает kubectl), и этот файл открывается вкладкой рядом с
дашбордом. Каждое сохранение применяет файл через [`applyFile()`](src/kubectl.ts:901)
(`kubectl apply -f`, таймаут 60 с). Закрытие вкладки — аналог выхода из редактора; файл
удаляется при закрытии. Закрытие без применённого сохранения считается отменой правки, как в
`kubectl edit`.

Файл, а не untitled-документ: в code-server untitled-вкладка не сохраняется обычным
Ctrl+S — редактор предлагает только «Save as» в локальную директорию браузера, и применить
манифест из неё невозможно. Реальный файл делает Ctrl+S обычной записью на диск машины,
где живёт kubectl ([`src/panel.ts:2054`](src/panel.ts:2054)).

Определение окружения — [`isRemoteEditor()`](src/panel.ts:2033):

```ts
private isRemoteEditor(): boolean {
  return vscode.env.remoteName !== undefined || vscode.env.uiKind === vscode.UIKind.Web;
}
```

Десктоп: `remoteName === undefined`, `uiKind === Desktop` — обе ветки ложны, поведение
прежнее (`k.edit()` внутри [`runEdit()`](src/panel.ts:2009)).

Выбор пути — [`runEdit()`](src/panel.ts:2009): server → `editInWorkspace()`, десктоп →
прежний `k.edit()`.

Конец правки — два сигнала, потому что ни один по отдельности не гарантирован:
`onDidCloseTextDocument` может не сработать для кэшированного файла-документа (наблюдаемое
зависание кнопки «Editing…» после закрытия вкладки), а событие групп вкладок отсутствует на
старых хостах. Кто первый пришёл — тот и завершает правку, `done` гасит второй
([`src/panel.ts:2072`](src/panel.ts:2072)):

```ts
const finish = (cancelled: string | undefined) => {
  if (done) return;
  done = true;
  subs.forEach((s) => s.dispose());
  void fs.promises.rm(file, { force: true });
  if (cancelled) {
    vscode.window.showInformationMessage(`Kubi: ${cancelled} (${label})`);
  }
  resolve(cancelled);
};
subs.push(
  vscode.workspace.onDidCloseTextDocument((d) => {
    if (d === doc) finish(applied ? undefined : 'edit cancelled');
  }),
  // Надёжный сигнал закрытия: вкладки с этим URI больше нет ни в одной группе.
  // Реакция только на удаление — перенос вкладки правку не завершает.
  tabs.onDidChangeTabs(() => {
    if (!tabOpen()) finish(applied ? undefined : 'edit cancelled');
  })
);
```

где `tabOpen()` ищет вкладку с `doc.uri` среди `vscode.window.tabGroups.all`
([`src/panel.ts:2117`](src/panel.ts:2117)).

Применение — [`applyFile()`](src/kubectl.ts:901): панель сама пишет YAML в файл
`kubi-edit-<label>-<pid>.yaml` в `os.tmpdir()` и вызывает `kubectl apply -f` на каждое
сохранение; файл удаляется в `finish()` при закрытии вкладки. Namespace отдельно не
передаётся — манифест несёт свой. Повторные Ctrl+S сериализуются флагом `applying`
([`src/panel.ts:2088`](src/panel.ts:2088)) — второй не уходит в гонку с первым.

Рядом в [`src/kubectl.ts:913`](src/kubectl.ts:913) живёт [`applyText()`](src/kubectl.ts:913) —
текстовый вариант того же применения: манифест из строки пишется во временный файл и
применяется, файл удаляется в `finally` при любом исходе. Текущий server-поток его не
использует (панель уже держит файл на диске и зовёт `applyFile` напрямую) — это экспорт
на тот случай, когда YAML существует только в памяти.

Семантика относительно `kubectl edit` сохранена:

| Действие пользователя | `kubectl edit` (десктоп) | Workspace-правка (server) |
| --- | --- | --- |
| Сохранил и закрыл | применено | применено (apply на каждый save) |
| Сохранил, ошибка, закрыл | отказ apply, файл на месте | таб остаётся открыт, тост с ошибкой; закрытие — «edit cancelled» |
| Закрыл без сохранения | edit cancelled | «edit cancelled» |

Отличие: `kubectl edit` применяет один раз при выходе, workspace-правка — на каждое
сохранение, включая повторные после исправления ошибки.

### Файлы

- [`src/panel.ts`](src/panel.ts:2009) — `runEdit()`, `isRemoteEditor()`, `editInWorkspace()`,
  вызов в `case 'edit'`.
- [`src/kubectl.ts`](src/kubectl.ts:901) — `applyFile()`, `applyText()`.
- [`package.json:120`](package.json:120), [`README.md`](README.md) — у `kubi.editorCommand`
  пометка, что на server-окружении настройка игнорируется.
- [`CHANGELOG.md`](CHANGELOG.md) — запись в `[Unreleased] / Fixed`.

### Что не входит

- Использование `kubi.editorCommand` на server-окружении: даже не-`code` редактор
  (`vi`) там игнорируется. Workspace-путь всегда.
- Отслеживание «последнего применённого текста» для сообщения при закрытии: закрытие
  считается отменой только если ни один apply не прошёл, промежуточные сохранения не
  сравниваются с исходным YAML.

### Риск

- Подписки `onDidSaveTextDocument`/`onDidCloseTextDocument`/`onDidChangeTabs` висят, пока
  вкладка открыта; при dispose панели без закрытия вкладки подписки остаются в
  `this.disposables` и снимаются его очисткой. Промис же остаётся неразрешённым до закрытия
  вкладки — «editing» в переигранном вебвью ([`src/panel.ts:960`](src/panel.ts:960)) это
  корректно отражает.
- Настройка `kubi.editorCommand` с не-`code` значением на server-окружении молча
  игнорируется — задокументировано, но не проверяется на противоречие.

### Проверка

1. Десктоп VS Code: правка секрета открывает `code --wait`, сохранение+закрытие применяет,
   закрытие без сохранения — «edit cancelled». Настройка `kubi.editorCommand` продолжает
   действовать.
2. Remote SSH (или dev container, или code-server): правка открывает вкладку YAML рядом с
   дашбордом. Сохранение → тост «edited». Закрытие без сохранения → «edit cancelled».
3. Там же: сохранить манифест с синтаксической ошибкой → тост с ошибкой apply, вкладка
   открыта; исправить и сохранить снова → «edited».
4. Там же: два дашборда разных контекстов, правка в каждом — независимо.

---

## Правка B. Переполнение буфера вывода на cluster-wide списках

### Где

[`run()`](src/kubectl.ts:146), [`runWithStdin()`](src/kubectl.ts:663) и `edit` — все три
места запуска kubectl ([`src/kubectl.ts:161`](src/kubectl.ts:161),
[`666`](src/kubectl.ts:666), [`876`](src/kubectl.ts:876)).

### Проблема

Сценарий отказа, воспроизведённый пользователем: `kubectl get secrets --all-namespaces
-o json` на большом кластере. Каждый Secret несёт base64-сертификаты и токены; список целиком
превышает 32 MB, `execFile` убивает вывод ошибкой «stdout maxBuffer length exceeded», и
вместо таблицы — сообщение «kubectl get failed».

Порог зависит от кластера: те же ConfigMaps или CRD с большими схемами дают тот же отказ
раньше или позже.

### Правка

Лимит поднят до 256 MB и вынесен в константу [`MAX_BUFFER`](src/kubectl.ts:132), которую
читают все три места запуска. Три вхождения `32 * 1024 * 1024` заменены на `MAX_BUFFER`;
другого кода правка не касается.

256 MB, а не «сколько влезет»: буфер — память extension host, и граница должна быть
явной. Реальный кластер-wide список Secrets остаётся значительно ниже; список выше границы
по-прежнему отказывает с той же ошибкой, но осознанно.

### Файлы

- [`src/kubectl.ts:132`](src/kubectl.ts:132) — константа и три замены.
- [`CHANGELOG.md`](CHANGELOG.md) — запись в `[Unreleased] / Fixed`.

### Риск

- До 256 MB памяти extension host на один вызов — только если кластер реально вернёт
  столько. Одновременные вызовы складываются, но обычная страница делает несколько
  последовательных, а не параллельных запросов одного объёма.
- Проверка на кластере с настоящим >32 MB списком не выполнялась: отказ до правки
  воспроизведён пользователем, после правки — сверка по коду.

### Проверка

1. Кластер, где Secrets-список раньше падал: Secrets → All namespaces → таблица заполнена.
2. Обычные страницы (Nodes, Pods, Overview) — без изменений.

---

## Правка В. Редактирование значения ключа секрета из drawer'а

### Где

Ключевой поток drawer'а: ключи на строке секрета строит рендер drawer'а в
[`media/dashboard.js:6570`](media/dashboard.js:6570), хранилище редактируемых ключей —
[`secretEdits`](media/dashboard.js:331), стиль бокса — [`.secret-edit`](media/dashboard.css:2801).
Продление жизни открытого бокса при перерисовке — [`renderContentOnly()`](media/dashboard.js:2545),
кнопки Save/Cancel — [`media/dashboard.js:6590`](media/dashboard.js:6590). Обработка ответа на
сохранение — [`media/dashboard.js:8421`](media/dashboard.js:8421). Обработчик панели —
[`secretSave()`](src/panel.ts:2797), запрос kubectl —
[`patchSecretKeyValue()`](src/kubectl.ts:631).

До правки drawer секрета был read-only: у ключа были только Reveal и Copy. Изменить значение
можно было только `kubectl edit`/`kubectl patch` в терминале — либо правкой всего манифеста,
где легко задеть не тот ключ.

### Проблема

У правки значения секрета из дашборда не было пути: Reveal показывает значение, Copy кладёт
его в буфер, но ни один элемент UI не позволяет записать значение обратно в кластер. При этом
весь безопасный каркас уже был: значение берётся по одному ключу на запрос
([`secretKeyValue()`](src/kubectl.ts:617)) и никогда не попадает в таблицу, а мутация
(namespace передаётся явно через `scopeArgs`, скоупом не переписывается) следует правилу
«мутации не переписываются никогда» из Части I.

Сценарий отказа: нужно заменить протухший токен в одном ключе секрета с пятью ключами.
`kubectl edit secret` требует пройти весь манифест: легко изменить не тот ключ, потерять
другой ключ опечаткой, либо получить отказ apply из-за не относящихся к правке полей.

### Правка

Кнопка **Edit** у каждого уже открытого (revealed) ключа открывает textarea с декодированным
значением; **Save** кодирует его в base64 на стороне панели ([`src/panel.ts:2801`](src/panel.ts:2801))
и применяет одним strategic-merge patch — `kubectl patch secret <name> -p '{"data":{"<key>":"…"}}'`
([`patchSecretKeyValue()`](src/kubectl.ts:631), таймаут 60 с). Патч касается ровно одного ключа,
остальное тело секрета не затрагивается — в отличие от правки манифеста целиком.

Детали:

- **Редактирование требует Reveal.** Кнопка появляется только у ключа, чьё значение уже
  показано (`shown && entry.text !== undefined`). Бинарные значения (у которых есть
  `binary`, но нет `text`) не редактируются: правка base64-подобного текста через
  textarea дала бы невалидный результат.
- **Текст выживает перерисовку.** Опросы и переключения вкладок перестраивают DOM;
  [`secretEdits`](media/dashboard.js:331) держит сам элемент textarea, и рендер вставляет его
  обратно. [`renderContentOnly()`](media/dashboard.js:2545) дополнительно запоминает фокус и
  позицию каретки перед заменой DOM и возвращает их после — набор текста не прерывается
  фоновым опросом.
- **Ответ на save обновляет значение на месте.** Ранее `secretValue`-ответ обрабатывался
  только когда значение не было открыто; теперь ветка [`else if (entry)`](media/dashboard.js:8421)
  обновляет уже открытое значение, сохраняя его таймер авто-маскировки. После успешного
  сохранения пользователь сразу видит в drawer'е то, что записалось в кластер.
- **Ошибки — в drawer.** Отказ patch (RBAC-запрет, Immutable Secret) приходит как
  `secretValue`-ответ с `error` и рисуется красным в позиции значения — тот же путь, что у
  ошибок Reveal. Тост не нужен.
- **Один ключ — одна запись.** Скрытие ключа (Hide) или закрытие drawer'а сбрасывает и
  открытый бокс ([`media/dashboard.js:322`](media/dashboard.js:322)); незавершённый набор
  текста теряется, как и в `kubectl edit` при выходе без сохранения.
- **Мутация, а не чтение.** `patchSecretKeyValue` получает namespace явно и через
  `scopeArgs`, как все мутации — скоуп пикера на неё не влияет.

### Файлы

- [`src/kubectl.ts`](src/kubectl.ts:631) — новый экспорт `patchSecretKeyValue()`.
- [`src/panel.ts`](src/panel.ts:2797) — тип `secretSave` в `Inbound`, кейс в `onMessage`,
  обработчик `secretSave()`.
- [`media/dashboard.js`](media/dashboard.js:6570) — `secretEdits`, кнопки Edit/Cancel/Save,
  переживание перерисовки, ветка обновления после save.
- [`media/dashboard.css`](media/dashboard.css:2801) — стиль `.secret-edit`.
- [`CHANGELOG.md`](CHANGELOG.md) — запись в `[Unreleased] / Added`.

### Риск

- Третья мутация из drawer'а (после delete/scale) — но первая, изменяющая содержимое объекта
  по частям. Patch атомарен на уровне API, частично применённого состояния нет.
- Значение редактируемого ключа держится в DOM textarea, пока бокс открыт — дольше, чем при
  обычном Reveal (там значение скрыто по таймеру). Таймер авто-маскировки открытого значения
  при этом продолжает работать по своему расписанию.
- Правка конфликта (secret изменён в кластере между Reveal и Save) не отслеживается:
  последний сохранённый wins, как в `kubectl edit`. На practice patch по одному ключу
  сужает окно конфликта до содержимого одного ключа.
- Base64-кодирование — на стороне панели, декодированный текст ходит между webview и панелью
  в открытом виде. Это тот же уровень доверия, что у уже существовавшего Reveal.

### Проверка

1. Secrets → строка с несколькими ключами → Reveal ключа → кнопка **Edit** → изменить текст
   → **Save** → тост в статус-баре `Kubi: saved <key>`, значение в drawer'е обновилось.
2. Там же: Hide до сохранения → бокс закрылся, текст потерян, кластер не тронут.
3. Там же: правка на ограниченном аккаунте без права `patch secrets` → ошибка apply
   рисуется красным в позиции значения, бокс доступен для повтора.
4. Во время набора текста дождаться фонового опроса таблицы → фокус и каретка в textarea
   сохраняются, набранный текст на месте.
5. Binary-секрет (сертификат): у ключа есть Copy base64, кнопки Edit нет.
6. Иммутабельный секрет → Save даёт ошибку от API, значение не меняется.

---

# Порядок работ (выполнен)

1. **Часть I** — механизм скоупа: настройка, реестр, `readScope`, три места применения,
   публикация из панели, `events.invalidate()`.
2. **Находка 12** — одна строка комментария, ни от чего не зависит.
3. **Находки 13 и 14 вместе** — обе опираются на `scopeSensitive()`; разделять их значит
   вводить хелпер дважды. Порядок внутри шага:
   1. `scopeSensitive()` рядом с `cacheKey()`.
   2. `cacheKey()` с namespace в ключе.
   3. Перенос `postNotifications()` в `bootstrap()` — иначе первый снимок колокола ляжет
      под ключ без скоупа.
   4. Удаление `clearContext()` из `cache.ts` и обоих его вызовов.
   5. Условие `scopeSensitive()` вокруг перезагрузки в двух обработчиках.
4. **Находка 11** — независима, но трогает `bootstrap()` и `kubectl.ts`; после правок кэша,
   чтобы не смешивать их при проверке.
5. **Правка A** — [`src/kubectl.ts`](src/kubectl.ts:901) (`applyFile`, `applyText`), затем
   [`src/panel.ts`](src/panel.ts:2009) (`runEdit`, `isRemoteEditor`, `editInWorkspace`, вызов),
   затем документация.
6. **Правка B** — одна константа и три замены в [`src/kubectl.ts:132`](src/kubectl.ts:132),
   запись в changelog.
7. **Правка В** — [`src/kubectl.ts`](src/kubectl.ts:631) (`patchSecretKeyValue`), затем
   [`src/panel.ts`](src/panel.ts:2797) (тип, кейс, обработчик), затем webview
   ([`media/dashboard.js`](media/dashboard.js:6570), [`media/dashboard.css`](media/dashboard.css:2801)).
   Добавлена последней, потому что опирается только на готовые чтения drawer'а и ни с чем
   из правок A–B не пересекается.

После всех правок: `npm run compile`, затем `npm run package`.

# Что не входит в объём

- Мутации (`delete`, `scale`, `restart`) — скоуп их не касается и касаться не должен.
  Правка `edit` меняется отдельно (правка A), но только в выборе способа запуска, не в
  отношении к скоупу.
- Новая настройка или новое значение `kubi.namespaceScope` помимо двух существующих.
- Миграция существующих записей кэша.
- Автотестов в репозитории нет (нет ни `test`-скрипта, ни каталога с тестами), поэтому
  проверка — ручная по спискам выше.
