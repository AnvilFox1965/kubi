# Спецификация: исправление находок 11–14

Ветка `namespace-scope-pt`, версия 1.5.0. Документ описывает четыре правки по итогам ревью
сравнения ветвей `namespace-scope` и `namespace-scope-pt`. Правки не меняют сам механизм
скоупа, только его края.

## Как устроен механизм (для контекста)

Настройка `kubi.namespaceScope` (`kubeconfig` по умолчанию, `off` — прежнее поведение).
Когда она включена, [`readScope()`](src/kubectl.ts:160) подставляет `-n <ns>` вместо
`--all-namespaces` для namespaced-чтений, если для контекста опубликовано пространство имён
через [`setNamespaceScope()`](src/kubectl.ts:45). Мутации не переписываются никогда.

Ключевой факт, проверенный на реальном кластере: `kubectl` игнорирует `-n` для
cluster-scoped видов (`kubectl get nodes -n <ns>` всё равно падает на cluster scope).
Поэтому скоуп влияет только на namespaced-виды и на страницу Overview, которая читает поды.

---

## Находка 11. Дашборд открывается суженным для любого контекста с объявленным namespace

### Где

[`defaultNamespace()`](src/panel.ts:1011), вызов — [`bootstrap()`](src/panel.ts:966).

```ts
private defaultNamespace(): string {
  return (k.scopeEnabled() && this.contextInfo?.namespace) || k.ALL_NAMESPACES;
}
```

### Проблема

При настройке по умолчанию (`kubeconfig`) любой контекст, у которого в kubeconfig объявлен
namespace, открывается отфильтрованным по нему. А объявлен он почти всегда: `default`,
`kube-system`, либо то, что осталось от последнего `kubectl -n`.

Сценарий отказа: у пользователя полные права на кластер, в контексте стоит
`namespace: default`. Дашборд открывается на `default`, где лежит два пода, и выглядит
пустым. Пользователь делает вывод, что кластер пуст, и не трогает пикер.

Собственный комментарий функции ([`src/panel.ts:997`](src/panel.ts:997)) прямо говорит, что
объявленный namespace — «обычно артефакт последнего `kubectl -n`», и тут же использует его
как стартовое значение. Комментарий описывает намерение, код его не выполняет.

### Правка

Стартовать всегда с `ALL_NAMESPACES`, а объявленный namespace брать только тогда, когда
аккаунт действительно не может читать на cluster scope. Проверка — один вызов
`kubectl auth can-i list pods --all-namespaces`: на ограниченном ServiceAccount он печатает
`no` и выходит с кодом 1, на полноправном — `yes` и 0. Это SelfSubjectAccessReview, один
round-trip без листинга.

**`src/kubectl.ts`** — после [`setNamespaceScope()`](src/kubectl.ts:45):

```ts
/**
 * Whether this context may list a namespaced kind across the cluster. A
 * namespace-restricted ServiceAccount is refused, and the dashboard has to
 * open on the one namespace it can read rather than die on the first fetch.
 *
 * `auth can-i` is a SelfSubjectAccessReview — one round trip, no list — and it
 * exits non-zero on "no".
 *
 * shortcut: any failure counts as "no", including an unreachable cluster;
 * narrowing then is harmless, the load fails either way.
 */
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

**`src/panel.ts`** — [`defaultNamespace()`](src/panel.ts:1011) становится асинхронной:

```ts
/**
 * Opens showing every namespace, unless the account cannot read at the cluster
 * scope and the context declares the one namespace it can.
 *
 * A kubeconfig context namespace is usually an artifact of the last
 * `kubectl -n` (often `default` or `kube-system`) rather than what someone
 * wants to see first, and starting narrowed to it makes the dashboard look
 * empty. So it is only used when the alternative is a Forbidden on the first
 * fetch — which is exactly the namespace-restricted account the scope exists
 * for.
 */
private async defaultNamespace(): Promise<string> {
  const declared = this.contextInfo?.namespace;
  if (!k.scopeEnabled() || !declared) {
    return k.ALL_NAMESPACES;
  }
  return (await k.canListAllNamespaces(this.contextName)) ? k.ALL_NAMESPACES : declared;
}
```

Вызов в [`bootstrap()`](src/panel.ts:966):

```ts
if (!this.namespace) {
  this.namespace = await this.defaultNamespace();
}
```

### Почему не «поймать Forbidden и повторить»

Вариант «стартовать широко, поймать cluster-scope Forbidden в первой загрузке, сузиться и
перезагрузить» выглядит дешевле, но требует подавить ошибку в
[`loadKind()`](src/panel.ts:1545) — иначе пользователь увидит баннер и тост
[`notifyError()`](src/panel.ts:615) перед тем, как всё заработает. Подавление ошибки по
регэкспу на текст stderr хрупче, чем один явный вопрос кластеру.

### Файлы

- [`src/kubectl.ts`](src/kubectl.ts) — новый экспорт.
- [`src/panel.ts`](src/panel.ts) — `defaultNamespace()` и его вызов.
- [`CHANGELOG.md`](CHANGELOG.md:12) — строка «A context that declares a namespace opens on
  it» перестаёт быть правдой; заменить на «…opens on it only when the account cannot read at
  the cluster scope».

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
   All namespaces и падает с Forbidden, как и раньше (сужать не к чему).

---

## Находка 12. Очистка `inFlight` в `retain()` и неверный комментарий

### Где

[`retain()`](src/events.ts:123), строки [137–139](src/events.ts:137).

```ts
this.abort.abort();
// The aborted fetch never settles into a usable result, and holding it
// would have the next dashboard's first poll join a dead promise.
this.inFlight = undefined;
```

### Проблема

Комментарий утверждает, что без этих строк следующий дашборд присоединится к мёртвому
промису. Это не так: прерванный `run` отклоняется, и его собственный `.finally`
([`src/events.ts:178`](src/events.ts:178)) уже очищает `inFlight`, если тот всё ещё указывает
на этот запуск.

Строки при этом не вредны. Между `abort()` и выполнением `.finally` проходит как минимум
один тик микротасков; если бы панель успела открыться в этом тике, её первый `poll()` увидел
бы старый `inFlight` и присоединился бы к отклоняющемуся прому. На практике это недостижимо
(закрытие и открытие дашборда — разные задачи), но защита корректна и стоит две строки.

### Правка

Правка — только комментарий. Удаление строк было бы изменением поведения ради выигрыша в две
строки, а находка жалуется именно на вводящий в заблуждение текст.

```ts
this.abort.abort();
// The abort's rejection lands a tick later; a dashboard opened in that tick
// would otherwise join it and skip its first poll.
this.inFlight = undefined;
```

### Файлы

- [`src/events.ts`](src/events.ts:137) — комментарий.

### Риск

Нет. Поведение не меняется.

### Проверка

Чтение диффа. Отдельной проверки не требует.

---

## Находка 13. Смена namespace перезагружает cluster-scoped вкладку

### Где

Обработчик `setNamespace` — [`src/panel.ts:775`](src/panel.ts:775), и симметричный
обработчик настройки — [`src/panel.ts:515`](src/panel.ts:515).

```ts
if (k.scopeEnabled() && previous !== message.namespace) {
  this.cache.clearContext(this.contextName);
  this.events.invalidate();
  this.cancelLoad();
  await this.load(this.activeKind);
}
```

### Проблема

`this.load(this.activeKind)` выполняется для любой открытой страницы. Если открыта вкладка
Nodes (или Namespaces, CRD, ClusterRoles — любой cluster-scoped вид), смена namespace не
может изменить её строки: [`loadKind()`](src/panel.ts:1508) передаёт `undefined` для
не-namespaced видов, и `readScope` возвращает пустой список флагов. То есть это лишний
вызов kubectl, лишний спиннер и лишняя перерисовка таблицы на каждое нажатие пикера.

`cancelLoad()` там же гасит загрузку, которую смена скоупа тоже не затрагивает.

### Правка

Один хелпер, отвечающий на вопрос «зависит ли полезная нагрузка этой страницы от скоупа».
Он же нужен находке 14, поэтому вводится один раз.

**`src/panel.ts`**, рядом с [`cacheKey()`](src/panel.ts:1019):

```ts
/**
 * Whether this page's payload depends on the namespace scope. A namespaced
 * kind's rows do; the Overview's pod counts do; the bell's issues do. A
 * cluster-scoped kind, the CRD list and the About page do not.
 */
private scopeSensitive(kindId: string): boolean {
  return kindId === 'overview' || kindId === 'notifications' || Boolean(this.kind(kindId)?.namespaced);
}
```

`this.kind()` ([`src/panel.ts:541`](src/panel.ts:541)), а не `kindById()`, — чтобы custom
виды, объявленные кластером, тоже учитывались.

Обработчик `setNamespace`:

```ts
if (k.scopeEnabled() && previous !== message.namespace) {
  this.events.invalidate();
  if (this.scopeSensitive(this.activeKind)) {
    this.cancelLoad();
    await this.load(this.activeKind);
  }
}
```

Обработчик настройки:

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

`this.cache.clearContext(...)` из обоих обработчиков уходит — его заменяет находка 14.

### Файлы

- [`src/panel.ts`](src/panel.ts) — новый `scopeSensitive()`, два обработчика.

### Риск

- Overview остаётся в списке «зависит»: [`loadOverview()`](src/panel.ts:1682) читает поды
  через `ALL_NAMESPACES`, то есть под скоупом.
- Если в полёте загрузка другого вида, чем `activeKind`, она не отменяется. Такого состояния
  нет: [`load()`](src/panel.ts:1231) вытесняет предыдущую загрузку при смене вида.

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

[`cacheKey()`](src/panel.ts:1019) и вызовы `clearContext` в
[`src/panel.ts:517`](src/panel.ts:517) и [`src/panel.ts:776`](src/panel.ts:776).

```ts
private cacheKey(kindId: string): string {
  return DashboardCache.key(this.contextName, kindId, undefined);
}
```

### Проблема

Ключ кэша не содержит namespace, поэтому строки, прочитанные под одним скоупом, лежат под тем
же ключом, что и строки другого. Чтобы не отдать их как чужие, оба обработчика вызывают
[`clearContext()`](src/cache.ts:179) — и стирают **всё** для контекста: строки всех видов,
список пространств имён, список CRD-видов.

Сценарий отказа: пользователь смотрит поды в `prod`, переключается в `staging`, потом
возвращается в `prod`. Второй возврат — снова полная загрузка с нуля и пустая таблица на
время запроса, хотя данные `prod` никуда не девались и лежали в кэше минуту назад.

Побочно: стирается и `customkinds`, из-за чего рельс теряет custom-виды до следующего
`discoverCustomKinds()`.

### Правка

Внести скоуп в ключ. Тогда переключение namespace читает другую запись, а не чужую, и
стирать ничего не нужно.

**`src/panel.ts`** — [`cacheKey()`](src/panel.ts:1019):

```ts
/**
 * Cache key for a kind. A payload read under a namespace scope belongs to that
 * scope, so the scope is part of the identity: switching the picker reads a
 * different entry instead of replaying the previous scope's rows. Kinds whose
 * payload does not depend on it — a cluster-scoped one, the CRD list, the About
 * page — keep one entry for every scope.
 */
private cacheKey(kindId: string): string {
  return DashboardCache.key(
    this.contextName,
    kindId,
    this.scopeSensitive(kindId) && k.scopeEnabled() ? this.namespace : undefined
  );
}
```

Все одиннадцать мест вызова остаются без изменений: `scopeSensitive` сам решает, входит ли
скоуп в ключ. Это важно для `customkinds` ([`src/panel.ts:452`](src/panel.ts:452),
[`1630`](src/panel.ts:1630)) и `about` ([`1819`](src/panel.ts:1819)) — они общие для всех
скоупов, иначе рельс терял бы custom-виды при каждом переключении.

Ключи `describe` и `events` ([`src/panel.ts:1876`](src/panel.ts:1876),
[`1906`](src/panel.ts:1906)) строятся напрямую через `DashboardCache.key` с namespace
объекта, а не через `cacheKey()`, и правкой не затрагиваются.

**`src/cache.ts`** — [`clearContext()`](src/cache.ts:179) остаётся без вызовов, удалить метод
вместе с комментарием. `clearAll()` не трогать.

**`src/cache.ts`** — комментарий к [`key()`](src/cache.ts:129) перестаёт быть правдой:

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
  открытии ([`postCached()`](src/panel.ts:1024)).
- `events.invalidate()` остаётся: хранилище событий одно на контекст и держит issues,
  прочитанные под старым скоупом.
- Записи, лежащие под старым ключом `''`, для scope-sensitive видов становятся
  недостижимыми. Они не удаляются явно, а вычищаются обычным путём: `MAX_AGE_MS` (7 дней)
  или `MAX_ENTRIES` (240) в [`prune()`](src/cache.ts:209). Миграция не нужна.
- `metrics.seed()` ([`src/panel.ts:471`](src/panel.ts:471)) на самом первом открытии
  контекста получит ключ без скоупа (`this.namespace` ещё не определён), то есть ничего не
  засеет. На первом открытии кэша и так нет; на последующих `this.namespace` уже прочитан из
  `workspaceState` ([`src/panel.ts:454`](src/panel.ts:454)) — порядок инициализации верный.

### Обязательная часть правки: порядок в `bootstrap()`

[`postNotifications()`](src/panel.ts:955) вызывается **до** того, как `bootstrap()`
определит `this.namespace` ([`src/panel.ts:966`](src/panel.ts:966)). С ключом, зависящим от
скоупа, это запишет снимок колокола под ключ без namespace, а следующий опрос — уже под
ключом со скоупом. Две записи вместо одной, первая навсегда мёртвая.

Правка — перенести вызов внутрь `try`, сразу после публикации namespace:

```ts
try {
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
  ...
```

Комментарий у старого вызова ([`src/panel.ts:953`](src/panel.ts:953)) переезжает вместе с
ним. Порядок относительно первой загрузки не меняется: `postNotifications()` по-прежнему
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

## Порядок работ

1. **Находка 12** — одна строка комментария, ни от чего не зависит.
2. **Находки 13 и 14 вместе** — обе опираются на `scopeSensitive()`; разделять их значит
   вводить хелпер дважды. Порядок внутри шага:
   1. `scopeSensitive()` рядом с `cacheKey()`.
   2. `cacheKey()` с namespace в ключе.
   3. Перенос `postNotifications()` в `bootstrap()` — иначе первый снимок колокола ляжет
      под ключ без скоупа.
   4. Удаление `clearContext()` из `cache.ts` и обоих его вызовов.
   5. Условие `scopeSensitive()` вокруг перезагрузки в двух обработчиках.
3. **Находка 11** — независима, но трогает `bootstrap()` и `kubectl.ts`; делать последней,
   чтобы не смешивать с правками кэша при проверке. `bootstrap()` к этому моменту уже
   переставлен шагом 2.3 — правка 11 добавляет в него только `await` у `defaultNamespace()`.

После всех правок: `npm run compile`, затем `npm run package`.

## Что не входит в объём

- Мутации (`delete`, `scale`, `restart`, `edit`) — скоуп их не касается и касаться не должен.
- Новая настройка или новое значение `kubi.namespaceScope`.
- Миграция существующих записей кэша.
- Автотестов в репозитории нет (нет ни `test`-скрипта, ни каталога с тестами), поэтому
  проверка — ручная по спискам выше.
