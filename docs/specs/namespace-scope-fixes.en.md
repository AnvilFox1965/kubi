# Specification: namespace scope and review fixes

Branch `namespace-scope-pt`, version 1.5.0. This document describes **everything the branch
adds relative to `main`**, in three parts:

1. **Part I** — the namespace scope mechanism itself: the `kubi.namespaceScope` setting, the
   scope registry, flag rewriting for namespaced reads, and publishing the scope from the
   panel.
2. **Part II** — four fixes (findings 11–14) from the review comparing the `namespace-scope`
   and `namespace-scope-pt` branches. They do not change the scope mechanism itself, only its
   edges.
3. **Part III** — three fixes outside the original review: fix A — `kubectl edit` hanging on
   VS Code Server, fix B — output buffer overflow on cluster-wide lists, fix C — editing a
   Secret key's value from the drawer.

---

# Part I. The namespace scope mechanism

## The setting

[`kubi.namespaceScope`](package.json:183) — a string setting with two values:

- `kubeconfig` (the default) — namespaced reads follow the namespace picked in the dashboard
  picker instead of `--all-namespaces`;
- `off` — the stock behaviour: every read is cluster-scoped, the picker only filters the rows
  on screen.

The description in [`package.json:183`](package.json:183) and the row in the settings table
([`README.md:406`](README.md:406)) were added by this branch.

## Why

A namespace-restricted account — a ServiceAccount bound to its own namespaces, common on
managed clusters — is refused every cluster-scope list:

```
Error from server (Forbidden): pods is forbidden: User
"system:serviceaccount:…:…" cannot list resource "pods" in API group ""
at the cluster scope
```

One such fetch fails the whole page. The scope moves reads to `-n <ns>`, where the account
does have rights.

## The scope registry — `src/kubectl.ts`

The per-context store of published namespaces — [`src/kubectl.ts:29`](src/kubectl.ts:29):

```ts
const scopedNamespaces = new Map<string, string>();
```

Keyed by context name rather than held on the panel: several dashboards open on different
clusters never fight over one value. Mutations are never rewritten: a silent namespace
rewrite must never act on the wrong object.

- [`scopeEnabled()`](src/kubectl.ts:32) — reads the setting; `off` returns `false`.
- [`scopedNamespace()`](src/kubectl.ts:37) — internal: the context's published namespace, if
  the scope is enabled.
- [`setNamespaceScope()`](src/kubectl.ts:46) — publication from the panel. No namespace, or
  the `ALL_NAMESPACES` marker, clears the scope and reads go back to the cluster scope.

## `readScope()` — rewriting the flags of reads

[`readScope()`](src/kubectl.ts:189) decides which namespace flag a call that "left the choice
open" receives:

| What the caller passed | What is substituted |
| --- | --- |
| An explicit namespace | `['-n', ns]` — unchanged |
| Nothing (a cluster-scoped kind) | `[]` — unchanged |
| `ALL_NAMESPACES` + a scope published | `['-n', <scoped>]` |
| `ALL_NAMESPACES` without a scope | `['--all-namespaces']` |

A key fact, verified on a real cluster: `kubectl` ignores `-n` for cluster-scoped kinds, so
the scope only affects namespaced kinds and pages that read namespaced data.

`run()` ([`src/kubectl.ts:146`](src/kubectl.ts:146)) never rewrites argv — its comment
([`src/kubectl.ts:143`](src/kubectl.ts:143)) fixes the rule: the scope is applied before
`run`, and mutations are never rewritten.

## Where it applies

- [`list()`](src/kubectl.ts:390) — argv construction replaced with
  [`readScope()`](src/kubectl.ts:397); this covers all kind tables and the bell.
- [`metrics()`](src/kubectl.ts:547) — pod metrics are namespaced like any read: the URL is
  built with a namespace path ([`src/kubectl.ts:556`](src/kubectl.ts:556)) for `pods`; node
  metrics are cluster-scoped by nature and stay pathless.
- [`eventsFor()`](src/kubectl.ts:584) — a cluster-scoped object's events are written into
  `default`, so they are searched across all namespaces — which a restricted account is
  refused; the call goes through
  [`readScope(namespace ?? ALL_NAMESPACES, …)`](src/kubectl.ts:596).

## Publishing the scope — `src/panel.ts`

Three places call [`setNamespaceScope()`](src/kubectl.ts:46):

- The `setNamespace` handler ([`src/panel.ts:768`](src/panel.ts:768)) — a picker pick:
  publish the namespace, persist it in `workspaceState`,
  [`events.invalidate()`](src/events.ts:198), and reload the scope-sensitive page (see
  finding 13).
- The settings handler ([`src/panel.ts:517`](src/panel.ts:517)) — toggling
  `kubi.namespaceScope` applies to open dashboards immediately, without a window reload.
- [`bootstrap()`](src/panel.ts:920) — the namespace is published **before** the first load,
  otherwise on a restricted account the load would die on a cluster-scope Forbidden before
  the picker is on screen ([`src/panel.ts:963`](src/panel.ts:963)).

## Bell invalidation — `src/events.ts`

The events store is one per context and holds issues read under the previous scope, so every
scope change calls the new [`invalidate()`](src/events.ts:198) method:

```ts
invalidate(): void {
  this.fetchedAt = 0;
  this.inFlight = undefined;
  this.abort.abort();
  this.abort = new AbortController();
}
```

It resets freshness (the next `refresh()` really goes to the cluster) and **kills** the fetch
under way rather than letting it land: it was scoped to the namespace the user just left, and
its `ingest` would stamp freshness again, hiding the new scope's issues for a whole poll.

Incidentally, [`refresh()`](src/events.ts:169) was rebuilt from `??=` to an explicit check
with ownership fixed: the `.finally` clears `inFlight` only if it still points at that run
([`src/events.ts:181`](src/events.ts:181)) — otherwise an `invalidate` that replaced the
running fetch would be clobbered by its completion. The comment in `retain()`
([`src/events.ts:137`](src/events.ts:137)) was brought in line with reality (finding 12).

---

# Part II. Findings 11–14

## Finding 11. The dashboard opens narrowed for any context with a declared namespace

### Where

[`defaultNamespace()`](src/panel.ts:1014), called from [`bootstrap()`](src/panel.ts:920).

### Problem

With the default setting (`kubeconfig`), any context with a namespace declared in kubeconfig
opens filtered to it. And it almost always is declared: `default`, `kube-system`, or whatever
the last `kubectl -n` left there.

Failure scenario: the user has full rights to the cluster, the context says
`namespace: default`. The dashboard opens on `default`, which holds two pods, and looks
empty. The user concludes the cluster is empty and never touches the picker.

### Fix

Always start at `ALL_NAMESPACES`, and take the declared namespace only when the account
really cannot read at the cluster scope. The check is one call to
`kubectl auth can-i list pods --all-namespaces`: a restricted ServiceAccount prints `no` and
exits with code 1, a fully privileged one prints `yes` and 0. This is a
SelfSubjectAccessReview — one round trip, no listing.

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

No memoization needed: `defaultNamespace()` is only called when `!this.namespace`, and
`this.namespace` is written to `workspaceState` at the first pick — one call per context for
the whole installation lifetime.

**`src/panel.ts`** — [`defaultNamespace()`](src/panel.ts:1014) becomes async:

```ts
private async defaultNamespace(): Promise<string> {
  const declared = this.contextInfo?.namespace;
  if (!k.scopeEnabled() || !declared) {
    return k.ALL_NAMESPACES;
  }
  return (await k.canListAllNamespaces(this.contextName)) ? k.ALL_NAMESPACES : declared;
}
```

The call in [`bootstrap()`](src/panel.ts:920):

```ts
if (!this.namespace) {
  this.namespace = await this.defaultNamespace();
}
```

### Why not "catch Forbidden and retry"

Starting wide, catching a cluster-scope Forbidden on the first load, narrowing and reloading
looks cheaper, but it requires suppressing the error in [`loadKind()`](src/panel.ts:1506) —
otherwise the user sees a banner and a [`notifyError()`](src/panel.ts:618) toast before
everything works. Suppressing an error by regex on stderr text is more fragile than one
explicit question to the cluster.

### Files

- [`src/kubectl.ts`](src/kubectl.ts:65) — new export.
- [`src/panel.ts`](src/panel.ts:1014) — `defaultNamespace()` and its call in `bootstrap()`.
- [`CHANGELOG.md`](CHANGELOG.md) — the `kubi.namespaceScope` entry in the 1.5.0 block.

### Risk

- One extra kubectl call per context, and only for contexts with a declared namespace.
  Repeats only if the user never picked a namespace in the picker.
- The user's saved choice (`workspaceState`) still wins: the check runs only at
  `!this.namespace`, i.e. on the context's first open.
- An unreachable cluster counts as "no" — the dashboard opens narrowed and shows a load
  error anyway. Not worse than the current behaviour.
- `bootstrap()` now awaits this call before the first load. Timeout 8 s, and only on the
  context's first open; on an unreachable cluster this adds up to 8 s to the error appearing.
  If unacceptable, lower the timeout to 3 s: a SelfSubjectAccessReview answer arrives in one
  round trip.

### Verification

```sh
kubectl auth can-i list pods --all-namespaces   # restricted account: no, exit 1
kubectl auth can-i list pods -n <ns>            # same account: yes, exit 0
```

1. A context with `namespace: default` and full rights → the dashboard opens on
   **All namespaces**, the Nodes/Pods tables are filled.
2. A restricted ServiceAccount context with a declared namespace → opens on that namespace,
   no Forbidden banner.
3. The same restricted context without a declared namespace → opens on All namespaces and
   fails with Forbidden, as before (there is nothing to narrow to).

---

## Finding 12. `inFlight` clearing in `retain()` and a wrong comment

### Where

[`retain()`](src/events.ts:123), lines [137–139](src/events.ts:137).

### Problem

The old comment claimed that without the `inFlight` reset the next dashboard would join a
dead promise. Not true: the aborted `run` rejects, and its own `.finally` already clears
`inFlight` if it still points at that run.

The lines are harmless, though. Between `abort()` and the `.finally` running, at least one
microtask tick passes; if a panel managed to open in that tick, its first `poll()` would see
the old `inFlight` and join a rejecting promise. In practice this is unreachable (closing and
opening a dashboard are separate tasks), but the guard is correct and costs two lines.

### Fix

The fix is the comment only. Removing the lines would be a behaviour change for a two-line
saving, and the finding complains about the misleading text:

```ts
this.abort.abort();
// The abort's rejection lands a tick later; a dashboard opened in that
// tick would otherwise join it and skip its first poll.
this.inFlight = undefined;
```

### Files

- [`src/events.ts:137`](src/events.ts:137) — the comment.

### Risk

None. No behaviour change.

### Verification

Reading the diff. Needs no separate check.

---

## Finding 13. A namespace switch reloads a cluster-scoped tab

### Where

The `setNamespace` handler — [`src/panel.ts:768`](src/panel.ts:768), and the symmetric
settings handler — [`src/panel.ts:517`](src/panel.ts:517).

### Problem

`this.load(this.activeKind)` ran for whatever page was open. With a Nodes tab open (or
Namespaces, CRDs, ClusterRoles — any cluster-scoped kind), a namespace switch cannot change
its rows: [`loadKind()`](src/panel.ts:1506) passes `undefined` for non-namespaced kinds and
`readScope` returns an empty flag list. That is an extra kubectl call, an extra spinner and an
extra table repaint on every picker press.

`cancelLoad()` there also killed a load the scope change does not touch.

### Fix

One helper answering "does this page's payload depend on the namespace scope". Finding 14
needs it too, so it is introduced once.

**`src/panel.ts`**, next to [`cacheKey()`](src/panel.ts:1037) —
[`scopeSensitive()`](src/panel.ts:1027):

```ts
private scopeSensitive(kindId: string): boolean {
  return kindId === 'overview' || kindId === 'notifications' || Boolean(this.kind(kindId)?.namespaced);
}
```

`this.kind()` ([`src/panel.ts:544`](src/panel.ts:544)), not `kindById()`, so custom kinds
declared by the cluster count too.

The `setNamespace` handler ([`src/panel.ts:768`](src/panel.ts:768)):

```ts
if (k.scopeEnabled() && previous !== message.namespace) {
  this.events.invalidate();
  if (this.scopeSensitive(this.activeKind)) {
    this.cancelLoad();
    await this.load(this.activeKind);
  }
}
```

The settings handler ([`src/panel.ts:517`](src/panel.ts:517)):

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

`this.events.invalidate()` stays outside the condition: the bell reads events, which is a
namespaced kind, regardless of what is on screen.

`this.cache.clearContext(...)` was removed from both handlers — finding 14 replaces it.

### Files

- [`src/panel.ts`](src/panel.ts:1027) — the new `scopeSensitive()`, two handlers.

### Risk

- Overview stays in the "depends" list: [`loadOverview()`](src/panel.ts:1697) reads pods
  under the scope.
- If a load of a kind other than `activeKind` is in flight, it is not cancelled. That state
  does not exist: [`load()`](src/panel.ts:1254) supersedes the previous load on a kind
  switch.

### Verification

A temporary wrapper on `kubi.kubectlPath` that logs argv:

```sh
#!/bin/sh
echo "$@" >> /tmp/kubi-calls.log
exec kubectl "$@"
```

1. Open Nodes, switch the namespace in the picker → **no** new lines in the log, no spinner.
2. Open Pods, switch the namespace → exactly one `get pods -n <new>`, spinner present.
3. Open Overview, switch the namespace → the Overview load happens.
4. Open About, switch the namespace → no load.

---

## Finding 14. A namespace switch wipes the whole context cache

### Where

[`cacheKey()`](src/panel.ts:1037) and the old `clearContext` calls in both handlers.

### Problem

The cache key did not include the namespace, so rows read under one scope sat under the same
key as another's. To avoid serving them as someone else's, both handlers called
`clearContext()` — wiping **everything** for the context: rows of all kinds, the namespace
list, the CRD kind list.

Failure scenario: the user looks at pods in `prod`, switches to `staging`, then back to
`prod`. The second return is a full load from scratch and an empty table for the duration of
the request, though the `prod` data was cached a minute ago.

Side effect: `customkinds` was wiped too, so the rail lost its custom kinds until the next
`discoverCustomKinds()`.

### Fix

Put the scope into the key. Switching the namespace then reads a different entry instead of
someone else's, and nothing needs wiping.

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

All call sites stay unchanged: `scopeSensitive` decides whether the scope enters the key.
This matters for `customkinds` ([`src/panel.ts:1653`](src/panel.ts:1653)) and `about`
([`src/panel.ts:1842`](src/panel.ts:1842)) — they are shared across scopes, otherwise the
rail would lose its custom kinds on every switch.

The `describe` and `events` keys ([`src/panel.ts:1899`](src/panel.ts:1899),
[`1929`](src/panel.ts:1929)) are built directly through `DashboardCache.key` with the
object's namespace, not through `cacheKey()`, and the fix does not touch them. The picker's
namespace list is the same ([`src/panel.ts:979`](src/panel.ts:979)).

**`src/cache.ts`** — the `clearContext()` method was removed entirely; the comment on
[`key()`](src/cache.ts:133) was rewritten:

```ts
/**
 * Namespace is part of the key for entries that are scoped to one — a
 * namespaced kind's rows under a namespace scope, a describe or events
 * payload. Entries that span every namespace pass undefined.
 */
```

### What changes in behaviour

- Switching the namespace no longer wipes the cache: returning to the previous namespace
  paints the rows immediately, marked `stale`, and refreshes them in the background — like
  any other cached open ([`postCached()`](src/panel.ts:1047)).
- `events.invalidate()` stays: the events store is one per context and holds issues read
  under the old scope (see Part I).
- Entries sitting under the old `''` key become unreachable for scope-sensitive kinds. They
  are not deleted explicitly but cleaned up the usual way: `MAX_AGE_MS` (7 days,
  [`src/cache.ts:47`](src/cache.ts:47)) or `MAX_ENTRIES` (240,
  [`src/cache.ts:50`](src/cache.ts:50)) in [`prune()`](src/cache.ts:199). No migration
  needed.
- `metrics.seed()` ([`src/panel.ts:473`](src/panel.ts:473)) on the very first open of a
  context gets a key without a scope (`this.namespace` is not set yet), i.e. seeds nothing.
  There is no cache on the first open anyway; on later ones `this.namespace` is already read
  from `workspaceState` — the initialization order is correct.

### The mandatory part of the fix: order in `bootstrap()`

[`postNotifications()`](src/panel.ts:1070) was called **before** `bootstrap()` determined
`this.namespace`. With a scope-dependent key, that would write the bell snapshot under a key
without a namespace, and the next poll would write under a key with one. Two entries instead
of one, the first dead forever.

The fix — move the call inside the `try`, right after publishing the namespace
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

The order relative to the first load is unchanged: `postNotifications()` still runs before
`await this.load(...)`.

### Risk

- The cache grows: every namespace viewed adds up to ~15 entries. `MAX_ENTRIES = 240` caps
  it, evicting the oldest entries — including those of other contexts. Acceptable: the cost
  is a reload, not an error.
- `scopeSensitive()` runs on every `cacheKey()`, i.e. every load and every `postCached`.
  That is a lookup in a ~40-element array — invisible against a kubectl launch.

### Verification

1. Open Pods in namespace A, wait for rows. Switch to B, wait for rows. Return to A → rows
   appear **before** kubectl answers (no empty table with a spinner), then quietly refresh.
2. Same for Overview.
3. Open Nodes, switch the namespace → rows do not flash or reload (the key is unchanged).
4. Open About, switch the namespace → the page does not reload.
5. Toggle `kubi.namespaceScope` off and back on → the table reloads once per toggle, the
   cache is not wiped.
6. The rail: custom kinds do not disappear on a namespace switch.

---

# Part III. Fixes outside the original review

## Fix A. `kubectl edit` hangs on VS Code Server

### Where

The edit flow in the panel: [`runEdit()`](src/panel.ts:2009),
[`isRemoteEditor()`](src/panel.ts:2033), [`editInWorkspace()`](src/panel.ts:2047), the call —
`case 'edit'` in [`runAction()`](src/panel.ts:2139). In kubectl:
[`getYaml()`](src/kubectl.ts:626), [`applyFile()`](src/kubectl.ts:901),
[`applyText()`](src/kubectl.ts:913).

### Problem

`code --wait` blocks until the tab closes — the whole `kubectl edit` mechanism is built on
that. But in an extension host running inside VS Code Server (Remote SSH/WSL, dev containers,
code-server), `code --wait` **does not return after the tab closes**: the editor process
stays attached to the server window. kubectl waits for the editor,
[`edit()`](src/kubectl.ts:866) waits for kubectl, the promise hangs forever — the object is
marked "editing" forever, the button disabled.

In a web UI (code-server, vscode.dev) the local `code` binary may not exist at all.

### Fix

In a server environment `code --wait` is not launched: the object is read via
[`getYaml()`](src/kubectl.ts:626), written to a **real file** in the extension host's temp
directory (the machine kubectl runs on), and that file is opened in a tab beside the
dashboard. Every save applies the file through [`applyFile()`](src/kubectl.ts:901)
(`kubectl apply -f`, 60 s timeout). Closing the tab stands in for quitting the editor; the
file is removed on close. Closing without a landed save counts as cancelling the edit, as in
`kubectl edit`.

A file, not an untitled document: in code-server an untitled tab is not saved with plain
Ctrl+S — the editor only offers "Save as" into a browser-local directory, and the manifest
cannot be applied from there. A real file makes Ctrl+S an ordinary write to the disk of the
machine kubectl lives on ([`src/panel.ts:2054`](src/panel.ts:2054)).

Environment detection — [`isRemoteEditor()`](src/panel.ts:2033):

```ts
private isRemoteEditor(): boolean {
  return vscode.env.remoteName !== undefined || vscode.env.uiKind === vscode.UIKind.Web;
}
```

Desktop: `remoteName === undefined`, `uiKind === Desktop` — both branches false, the old
behaviour (`k.edit()` inside [`runEdit()`](src/panel.ts:2009)).

Path selection — [`runEdit()`](src/panel.ts:2009): server → `editInWorkspace()`, desktop →
the old `k.edit()`.

End of edit — two signals, because neither is guaranteed on its own:
`onDidCloseTextDocument` may never fire for a cached file document (an observed "Editing…"
button hang after the tab closed), and the tab-group event does not exist on very old hosts.
Whichever arrives first ends the edit; `done` silences the second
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
  // The reliable close signal: no tab with this URI in any group anymore.
  // Reacting only to removal keeps a moved tab from ending the edit.
  tabs.onDidChangeTabs(() => {
    if (!tabOpen()) finish(applied ? undefined : 'edit cancelled');
  })
);
```

where `tabOpen()` looks for a tab with `doc.uri` among `vscode.window.tabGroups.all`
([`src/panel.ts:2117`](src/panel.ts:2117)).

Applying — [`applyFile()`](src/kubectl.ts:901): the panel itself writes the YAML to a
`kubi-edit-<label>-<pid>.yaml` file in `os.tmpdir()` and calls `kubectl apply -f` on every
save; the file is removed in `finish()` when the tab closes. No namespace is passed
separately — the manifest carries its own. Repeated Ctrl+S presses are serialized by the
`applying` flag ([`src/panel.ts:2088`](src/panel.ts:2088)) — a second one cannot race the
first.

Next to it, [`src/kubectl.ts:913`](src/kubectl.ts:913) holds
[`applyText()`](src/kubectl.ts:913) — the text variant of the same application: a manifest
given as a string is written to a temp file and applied, the file removed in `finally` on any
outcome. The current server flow does not use it (the panel already has the file on disk and
calls `applyFile` directly) — it is an export for the case when the YAML exists only in
memory.

The semantics relative to `kubectl edit` are preserved:

| User action | `kubectl edit` (desktop) | Workspace edit (server) |
| --- | --- | --- |
| Saved and closed | applied | applied (apply on every save) |
| Saved, error, closed | apply refused, file in place | tab stays open, error toast; closing — "edit cancelled" |
| Closed without saving | edit cancelled | "edit cancelled" |

The difference: `kubectl edit` applies once on exit, the workspace edit applies on every
save, including retries after fixing an error.

### Files

- [`src/panel.ts`](src/panel.ts:2009) — `runEdit()`, `isRemoteEditor()`, `editInWorkspace()`,
  the call in `case 'edit'`.
- [`src/kubectl.ts`](src/kubectl.ts:901) — `applyFile()`, `applyText()`.
- [`package.json:120`](package.json:120), [`README.md`](README.md) — a note on
  `kubi.editorCommand` that the setting is ignored in server environments.
- [`CHANGELOG.md`](CHANGELOG.md) — an entry under `[Unreleased] / Fixed`.

### Out of scope

- Honoring `kubi.editorCommand` in a server environment: even a non-`code` editor (`vi`) is
  ignored there. The workspace path always.
- Tracking the "last applied text" for the closing message: closing counts as a cancel only
  if no apply landed; intermediate saves are not diffed against the original YAML.

### Risk

- The `onDidSaveTextDocument`/`onDidCloseTextDocument`/`onDidChangeTabs` subscriptions live
  while the tab is open; if the panel is disposed without the tab closing, the subscriptions
  remain in `this.disposables` and are removed by its cleanup. The promise, though, stays
  unresolved until the tab closes — the replayed "editing" state in the webview
  ([`src/panel.ts:960`](src/panel.ts:960)) reflects that correctly.
- A `kubi.editorCommand` setting with a non-`code` value in a server environment is silently
  ignored — documented, but not checked for the contradiction.

### Verification

1. Desktop VS Code: editing a secret opens `code --wait`, save+close applies, closing without
   saving — "edit cancelled". The `kubi.editorCommand` setting keeps working.
2. Remote SSH (or a dev container, or code-server): editing opens a YAML tab beside the
   dashboard. Save → "edited" toast. Closing without saving → "edit cancelled".
3. There: save a manifest with a syntax error → an apply-error toast, the tab stays open;
   fix and save again → "edited".
4. There: two dashboards on different contexts, editing in each — independently.

---

## Fix B. Output buffer overflow on cluster-wide lists

### Where

[`run()`](src/kubectl.ts:146), [`runWithStdin()`](src/kubectl.ts:663) and `edit` — all three
kubectl launch sites ([`src/kubectl.ts:161`](src/kubectl.ts:161),
[`666`](src/kubectl.ts:666), [`876`](src/kubectl.ts:876)).

### Problem

A failure scenario reproduced by a user: `kubectl get secrets --all-namespaces -o json` on a
big cluster. Every Secret carries base64 certificates and tokens; the whole list exceeds
32 MB, `execFile` kills the output with "stdout maxBuffer length exceeded", and instead of a
table — a "kubectl get failed" message.

The threshold is cluster-dependent: the same ConfigMaps or CRDs with big schemas hit the same
failure earlier or later.

### Fix

The limit is raised to 256 MB and factored into the [`MAX_BUFFER`](src/kubectl.ts:132)
constant, read by all three launch sites. Three occurrences of `32 * 1024 * 1024` were
replaced with `MAX_BUFFER`; no other code is touched.

256 MB, not "as much as fits": the buffer is extension host memory, and the boundary must be
explicit. A real cluster-wide Secrets list stays well below it; a list above the boundary
still fails with the same error, but deliberately.

### Files

- [`src/kubectl.ts:132`](src/kubectl.ts:132) — the constant and three replacements.
- [`CHANGELOG.md`](CHANGELOG.md) — an entry under `[Unreleased] / Fixed`.

### Risk

- Up to 256 MB of extension host memory per call — only if the cluster really returns that
  much. Concurrent calls add up, but an ordinary page makes several sequential, not
  parallel, requests of that size.
- No check on a cluster with an actual >32 MB list was performed: the failure before the fix
  was reproduced by a user, after the fix it is verified by reading the code.

### Verification

1. A cluster where the Secrets list used to fail: Secrets → All namespaces → the table is
   filled.
2. Ordinary pages (Nodes, Pods, Overview) — unchanged.

---

## Fix C. Editing a Secret key's value from the drawer

### Where

The drawer's key flow: the keys on a Secret row are built by the drawer render at
[`media/dashboard.js:6570`](media/dashboard.js:6570), the store of keys being edited is
[`secretEdits`](media/dashboard.js:331), the box style — [`.secret-edit`](media/dashboard.css:2801).
Keeping an open box alive across a repaint — [`renderContentOnly()`](media/dashboard.js:2545),
the Save/Cancel buttons — [`media/dashboard.js:6590`](media/dashboard.js:6590). The save-reply
handling — [`media/dashboard.js:8421`](media/dashboard.js:8421). The panel handler —
[`secretSave()`](src/panel.ts:2797), the kubectl call —
[`patchSecretKeyValue()`](src/kubectl.ts:631).

Before the fix the Secret drawer was read-only: a key had only Reveal and Copy. Changing a
value meant `kubectl edit`/`kubectl patch` in a terminal — or editing the whole manifest,
where it is easy to touch the wrong key.

### Problem

There was no path for editing a Secret's value from the dashboard: Reveal shows the value,
Copy puts it on the clipboard, but no UI element could write a value back to the cluster. The
safe scaffolding already existed: the value is fetched one key per request
([`secretKeyValue()`](src/kubectl.ts:617)) and never reaches the table, and the mutation
(the namespace is passed explicitly through `scopeArgs`, never rewritten by the scope)
follows the Part I rule that "mutations are never rewritten".

Failure scenario: replace an expired token in one key of a five-key Secret. `kubectl edit
secret` means walking the whole manifest: one can change the wrong key, drop another key
with a typo, or get an apply refusal over fields unrelated to the change.

### Fix

An **Edit** button on each already revealed key opens a textarea with the decoded value;
**Save** encodes it to base64 on the panel side ([`src/panel.ts:2801`](src/panel.ts:2801))
and applies a single strategic-merge patch — `kubectl patch secret <name> -p
'{"data":{"<key>":"…"}}'` ([`patchSecretKeyValue()`](src/kubectl.ts:631), 60 s timeout). The
patch touches exactly one key and leaves the rest of the Secret alone — unlike editing the
manifest whole.

Details:

- **Editing requires Reveal.** The button appears only on a key whose value is already
  shown (`shown && entry.text !== undefined`). Binary values (those carrying `binary` but
  no `text`) are not editable: round-tripping base64-looking text through a textarea would
  produce an invalid result.
- **The text survives a repaint.** Polls and tab switches rebuild the DOM;
  [`secretEdits`](media/dashboard.js:331) holds the textarea element itself and the render
  puts it back. [`renderContentOnly()`](media/dashboard.js:2545) additionally records focus
  and caret position before replacing the DOM and restores them after — typing is not
  interrupted by a background poll.
- **The save reply updates the value in place.** Previously a `secretValue` reply was
  handled only when the value was not shown; the [`else if (entry)`](media/dashboard.js:8421)
  branch now refreshes an already shown value, keeping its auto-mask timer. After a
  successful save the user immediately sees in the drawer what landed in the cluster.
- **Errors go to the drawer.** A refused patch (an RBAC deny, an Immutable Secret) arrives
  as a `secretValue` reply with `error` and is drawn red where the value sits — the same
  path as Reveal errors. No toast needed.
- **One key, one entry.** Hiding the key (Hide) or closing the drawer also discards the
  open box ([`media/dashboard.js:322`](media/dashboard.js:322)); unfinished typing is lost,
  exactly like leaving `kubectl edit` without saving.
- **A mutation, not a read.** `patchSecretKeyValue` takes the namespace explicitly through
  `scopeArgs`, like every mutation — the picker's scope does not affect it.

### Files

- [`src/kubectl.ts`](src/kubectl.ts:631) — the new `patchSecretKeyValue()` export.
- [`src/panel.ts`](src/panel.ts:2797) — the `secretSave` type in `Inbound`, the case in
  `onMessage`, the `secretSave()` handler.
- [`media/dashboard.js`](media/dashboard.js:6570) — `secretEdits`, Edit/Cancel/Save buttons,
  repaint survival, the post-save refresh branch.
- [`media/dashboard.css`](media/dashboard.css:2801) — the `.secret-edit` style.
- [`CHANGELOG.md`](CHANGELOG.md) — an entry under `[Unreleased] / Added`.

### Risk

- The third mutation from the drawer (after delete/scale) — but the first that changes an
  object's content piecewise. The patch is atomic at the API level; there is no partially
  applied state.
- The edited key's value lives in the DOM textarea while the box is open — longer than with
  an ordinary Reveal (where the value hides on a timer). The shown value's auto-mask timer
  keeps running on its own schedule meanwhile.
- An edit conflict (the Secret changed in the cluster between Reveal and Save) is not
  detected: last save wins, as in `kubectl edit`. In practice a one-key patch narrows the
  conflict window to the contents of a single key.
- Base64 encoding happens on the panel side; the decoded text travels between webview and
  panel in the clear. The same trust level the existing Reveal already had.

### Verification

1. Secrets → a row with several keys → Reveal a key → the **Edit** button → change the text
   → **Save** → a `Kubi: saved <key>` status-bar toast, the drawer's value refreshed.
2. Same: Hide before saving → the box closed, the text lost, the cluster untouched.
3. Same: edit on a restricted account without `patch secrets` permission → the apply error
   is drawn red where the value sits, the box stays open for a retry.
4. While typing, wait for a background table poll → focus and caret in the textarea are
   kept, the typed text is intact.
5. A binary Secret (a certificate): the key has Copy base64, no Edit button.
6. An immutable Secret → Save reports the API error, the value unchanged.

---

# Work order (completed)

1. **Part I** — the scope mechanism: the setting, the registry, `readScope`, three
   application sites, publishing from the panel, `events.invalidate()`.
2. **Finding 12** — one comment line, depends on nothing.
3. **Findings 13 and 14 together** — both rely on `scopeSensitive()`; splitting them means
   introducing the helper twice. Order within the step:
   1. `scopeSensitive()` next to `cacheKey()`.
   2. `cacheKey()` with the namespace in the key.
   3. Moving `postNotifications()` into `bootstrap()` — otherwise the first bell snapshot
      lands under a key without a scope.
   4. Removing `clearContext()` from `cache.ts` and both of its calls.
   5. The `scopeSensitive()` condition around the reload in both handlers.
4. **Finding 11** — independent, but touches `bootstrap()` and `kubectl.ts`; after the cache
   fixes, so their checks are not mixed.
5. **Fix A** — [`src/kubectl.ts`](src/kubectl.ts:901) (`applyFile`, `applyText`), then
   [`src/panel.ts`](src/panel.ts:2009) (`runEdit`, `isRemoteEditor`, `editInWorkspace`, the
   call), then documentation.
6. **Fix B** — one constant and three replacements in [`src/kubectl.ts:132`](src/kubectl.ts:132),
   a changelog entry.
7. **Fix C** — [`src/kubectl.ts`](src/kubectl.ts:631) (`patchSecretKeyValue`), then
   [`src/panel.ts`](src/panel.ts:2797) (the type, the case, the handler), then the webview
   ([`media/dashboard.js`](media/dashboard.js:6570), [`media/dashboard.css`](media/dashboard.css:2801)).
   Added last, because it builds only on the drawer's existing reads and crosses nothing in
   fixes A–B.

After all fixes: `npm run compile`, then `npm run package`.

# Out of scope

- Mutations (`delete`, `scale`, `restart`) — the scope does not touch them and must not. The
  `edit` mutation is changed separately (fix A), but only in the launch method choice, not in
  its relation to the scope.
- A new setting or a new `kubi.namespaceScope` value beyond the existing two.
- Migrating existing cache entries.
- There are no automated tests in the repository (neither a `test` script nor a test
  directory), so verification is manual, per the lists above.
