<script lang="ts">
  import { onMount, tick } from 'svelte';
  import { activeEntry, duration, elapsed, todayElapsed, type Action, type WatchState } from '#lib/timer.ts';
  import { browserMode, browserStorage, getStorage } from '#lib/storage/index.ts';
  import { validate, StoreError } from '#lib/engine.ts';
  import type { Storage } from '#lib/storage/types.ts';
  import '#lib/app.css';
  import Face from '#lib/Face.svelte';
  import Footer from '#lib/Footer.svelte';
  import StopAt from '#lib/StopAt.svelte';
  import Weekly from '#lib/Weekly.svelte';
  import { sessionFamilies } from '#lib/sessions.ts';
  import { timeRange } from '#lib/display.ts';
  import { recentStarts } from '#lib/recent.ts';
  import { tooltip } from '#lib/tooltip.ts';

  let storage: Storage | undefined;
  let timerCard: HTMLElement;
  let pendingImport = $state<{ name: string; state: WatchState } | null>(null);

  let watch = $state<WatchState>({ version: 1, revision: 0, entries: [] });
  // The public page has no server round trip. Prerender the idle stopwatch, then read this browser's history on mount.
  let ready = $state(browserMode);
  let busy = $state(false);
  let message = $state('');
  let readError = $state('');
  let nameHint = $state(false);
  let searchField = $state<HTMLInputElement>();
  let label = $state('');
  let recentOpen = $state(false);
  let nameField = $state<HTMLInputElement>();
  let suggestions = $state<HTMLDivElement>();
  let search = $state('');
  let historyView = $state<'sessions' | 'week'>('sessions');
  const families = $derived(sessionFamilies(watch.entries));
  let now = $state(Date.now());
  let offset = 0;
  let editing = $state<string | null>(null);
  let editLabel = $state('');
  let deleting = $state<string | null>(null);
  let lastSaved = $state<string | null>(null);
  const saved = $derived(lastSaved ? watch.entries.find(e => e.id === lastSaved) : undefined);
  const active = $derived(activeEntry(watch));
  const recent = $derived(recentOpen && !active ? recentStarts(watch.entries, families, label) : []);

  async function nextSuggestion(event: KeyboardEvent) {
    if (active) return;
    if (event.key === 'Escape') { recentOpen = false; return; }
    if (event.key !== 'ArrowDown') return;
    if (!watch.entries.length) return;
    event.preventDefault(); recentOpen = true; await tick();
    suggestions?.querySelector('button')?.focus();
  }
  function navigateRecent(event: KeyboardEvent, index: number) {
    if (event.key === 'Escape') { nameField?.focus(); recentOpen = false; }
    else if (event.key === 'ArrowDown' || event.key === 'ArrowUp') {
      event.preventDefault();
      const next = index + (event.key === 'ArrowDown' ? 1 : -1);
      if (next < 0) nameField?.focus(); else suggestions?.querySelectorAll('button')[Math.min(next, recent.length - 1)]?.focus();
    }
  }
  const running = $derived(active?.segments.at(-1)?.stoppedAt === null);
  const completed = $derived(watch.entries.filter((entry) => entry.stoppedAt !== null));
  const filtered = $derived(completed.filter((entry) => entry.label.toLowerCase().includes(search.toLowerCase())));
  const totalToday = $derived(todayElapsed(watch.entries, now));

  function apply(payload: { state: WatchState; serverNow: number }, reset = false) {
    if (!reset && payload.state.revision < watch.revision) return;
    const previousId = active?.id;
    const previousLabel = active?.label;
    watch = payload.state;
    offset = payload.serverNow - Date.now();
    now = Date.now() + offset;
    if (active?.id !== previousId || (active && label === previousLabel)) label = active?.label ?? '';
    readError = ''; ready = true;
  }

  async function refresh(reset = false) {
    try {
      storage ??= await getStorage();
      apply(await storage.read(), reset);
    } catch (error) {
      readError = error instanceof Error ? error.message : 'Could not read your history.';
      ready = false;
    }
  }

  async function act(action: Action, extra: { label?: string; id?: string; data?: WatchState; stoppedAt?: string } = {}) {
    if (busy || (!ready && !(browserMode && action === 'import')) || !storage) return;
    busy = true;
    message = '';
    try {
      const payload = await storage.mutate({ action, revision: watch.revision, ...extra });
      nameHint = false;
      lastSaved = action === 'stop' || action === 'stopAt' ? active?.id ?? null : null;
      apply(payload);
      editing = null;
      deleting = null;
      pendingImport = null;
      if (action === 'repeat' || action === 'stopAt' || action === 'stop') {
        await tick();
        timerCard.focus({ preventScroll: true });
        if (action === 'repeat') timerCard.scrollIntoView({ block: 'center', behavior: window.matchMedia('(prefers-reduced-motion: reduce)').matches ? 'instant' : 'smooth' });
      }
    } catch (error) {
      if (error instanceof StoreError && error.status === 409) await refresh(true);
      message = error instanceof Error ? error.message : 'Could not save. Please try again.';
      return message;
    }
    finally { busy = false; }
  }

  /** Start is always live. With no name yet, it asks for one instead of doing nothing. */
  function start() {
    if (label.trim()) { void act('start', { label }); return; }
    nameHint = true;
    nameField?.focus();
  }

  async function exportHistory() {
    try {
      storage ??= await getStorage();
      const link = document.createElement('a');
      const url = URL.createObjectURL(new Blob([await storage.export()], { type: 'application/json' }));
      link.href = url;
      link.download = 'taskwatch.json';
      link.click();
      setTimeout(() => URL.revokeObjectURL(url), 1000);
    } catch (error) { message = error instanceof Error ? error.message : 'Could not export your history.'; }
  }

  async function selectImport(event: Event) {
    const input = event.currentTarget as HTMLInputElement;
    const file = input.files?.[0];
    input.value = '';
    if (!file) return;
    try {
      if (file.size > 1_000_000) throw new Error('Import files must be smaller than 1 MB.');
      const imported = validate(JSON.parse(await file.text()));
      pendingImport = { name: file.name, state: imported };
      message = '';
    } catch (error) { message = error instanceof Error ? `Import failed: ${error.message}` : 'Could not read that file.'; }
  }

  const date = (value: string) => new Date(value).toLocaleDateString(undefined, { month: 'short', day: 'numeric', year: 'numeric' });
  const time = (value: string) => new Date(value).toLocaleTimeString(undefined, { hour: '2-digit', minute: '2-digit', second: '2-digit' });

  onMount(() => {
    let disposed = false;
    let unsubscribe = () => {};
    if (browserMode) {
      // Keep the browser store in this bundle so the first read does not wait on another chunk.
      try { storage = browserStorage(); }
      catch (error) {
        readError = error instanceof Error ? error.message : 'Could not read your history.';
        ready = false;
      }
    }
    void refresh().then(() => { if (!disposed && storage) unsubscribe = storage.subscribe(() => { void refresh(true); }); });
    const tick = setInterval(() => { now = Date.now() + offset; }, 200);
    const poll = setInterval(() => { if (!busy) void refresh(); }, 5000);
    const focus = () => { if (!busy) void refresh(); };
    window.addEventListener('focus', focus);
    return () => { disposed = true; unsubscribe(); clearInterval(tick); clearInterval(poll); window.removeEventListener('focus', focus); };
  });
</script>

<svelte:head>
  <title>{active ? `${duration(elapsed(active, now))} · Taskwatch` : 'Taskwatch · Make time visible'}</title>
  <meta name="description" content={browserMode
    ? 'A private task stopwatch. Your history stays in this browser.'
    : 'A simple local task stopwatch. Track your work, keep your time.'} />
</svelte:head>

{#snippet icon(kind: string, size = 20)}
  <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
    {#if kind === 'watch'}<circle cx="12" cy="14" r="8"/><path d="M12 10v4l3 2M9 2h6M12 2v4M19 6l2-2"/>
    {:else if kind === 'play'}<path d="m8 5 11 7-11 7Z" fill="currentColor" stroke="none"/>
    {:else if kind === 'pause'}<path d="M9 5v14M15 5v14" stroke-width="3"/>
    {:else if kind === 'stop'}<rect x="6" y="6" width="12" height="12" rx="2" fill="currentColor" stroke="none"/>
    {:else if kind === 'download'}<path d="M12 3v12m-5-5 5 5 5-5M4 16v5h16v-5"/>
    {:else if kind === 'search'}<circle cx="10" cy="10" r="6"/><path d="m15 15 5 5"/>
    {:else if kind === 'edit'}<path d="m15 4 5 5M4 20l5-1L21 7a2 2 0 0 0-5-5L4 14Z"/>
    {:else if kind === 'trash'}<path d="M4 6h16M9 6V3h6v3M6 6l1 15h10l1-15M10 10v7M14 10v7"/>
    {:else if kind === 'arrow'}<path d="M4 12h16m-6-6 6 6-6 6"/>{/if}
  </svg>
{/snippet}

<div class="shell">
  <header>
    <a class="brand" href="/" aria-label="Taskwatch home">taskwatch</a>
    <div class="today"><span>Today</span><strong>{duration(totalToday)}</strong></div>
  </header>

  <main>
    <h1 class="sr-only">Task stopwatch</h1>


    {#if message || readError}
      <div class="error" role="alert"><span>{message || readError}</span>
        {#if message}<button onclick={() => message = ''}>Dismiss</button>{:else}<button onclick={() => refresh(true)}>Retry loading history</button>{/if}
      </div>
    {/if}

    <section class="timer-card" aria-label="Task stopwatch" tabindex="-1" bind:this={timerCard}>
      <div class="dial"><Face ms={active ? elapsed(active, now) : 0} {running}>
        <div class="digits" class:muted={active && !running} class:running role="timer" aria-label="Elapsed working time">{#each (active ? duration(elapsed(active, now)) : '00:00:00').split(':') as part, index}{#if index}<span class="colon">:</span>{/if}<span>{part}</span>{/each}</div>
      </Face></div>
      <div class="panel">
      <div class="timer-top"><span class:running class:paused={active && !running} class="status" aria-live="polite"><span></span>{readError ? 'History unavailable' : busy ? 'Saving' : !ready ? 'Loading' : running ? 'Running' : active ? 'Paused' : 'Ready'}</span></div>
      <form class="label-form" onfocusout={e => { if (!e.currentTarget.contains(e.relatedTarget as Node | null)) recentOpen = false; }} onsubmit={(event) => { event.preventDefault(); if (!label.trim()) { nameHint = true; recentOpen = false; nameField?.focus(); return; } if (active) void act('rename', { id: active.id, label }); else void act('start', { label }); }}>
        <label for="task-label">What are you working on?</label>
        <div class="label-row"><input id="task-label" bind:this={nameField} bind:value={label} onfocus={() => recentOpen = true} onclick={() => recentOpen = true} oninput={() => { recentOpen = true; nameHint = false; }} aria-invalid={nameHint && !label.trim()} aria-describedby={nameHint && !label.trim() ? 'name-hint' : undefined} onkeydown={nextSuggestion} maxlength="160" placeholder="Name your task" autocomplete="off" disabled={busy || !ready} />{#if active && label.trim() !== active.label}<button class="small-button" disabled={busy || !label.trim()} type="submit">Save</button>{/if}</div>
        {#if nameHint && !label.trim()}<p id="name-hint" role="alert">Enter a task name to {active ? 'save it' : 'start timing'}.</p>{/if}
        {#if recent.length}
          <div class="recent" bind:this={suggestions} role="group" aria-label="Start a recent task">
            <span>Start a recent task</span>
            {#each recent as choice, i (choice.id)}
              <button type="button" disabled={busy || !ready} onpointerdown={e => { if (e.pointerType === 'mouse') e.preventDefault(); }}
                onkeydown={e => navigateRecent(e, i)} onclick={() => { recentOpen = false; void act('repeat', { id: choice.id }); }}>
                {@render icon('play', 15)} Start {choice.label}
              </button>
            {/each}
          </div>
        {/if}
      </form>
      <div class="controls">
        {#if !active}
          <span class="start-trigger" role="group" aria-label="Start stopwatch" use:tooltip={!label.trim() ? 'Name your task first, then start.' : 'Start timing this task.'}><button class="primary" onclick={start} disabled={busy || !ready} aria-describedby={!label.trim() ? 'start-hint' : undefined}>{@render icon('play', 24)} Start</button></span>
          <span id="start-hint" class="sr-only">Enter a task name first.</span>
        {:else}
          <button class="primary" use:tooltip={running ? 'Pause without counting your break.' : 'Continue this task. Paused time stays excluded.'} onclick={() => act(running ? 'pause' : 'resume')} disabled={busy}>{@render icon(running ? 'pause' : 'play', 24)} {running ? 'Pause' : 'Resume'}</button>
          <button class="secondary" use:tooltip={'Finish this task and save it to history.'} onclick={() => act('stop')} disabled={busy}>{@render icon('stop', 22)} Stop</button>
        {/if}
      </div>
      <div class="timer-meta">
        {#if active}
          <span>Started {time(active.startedAt)} · {date(active.startedAt)}</span>
          {#key active.id}<StopAt entry={active} {now} {busy} onfinish={stoppedAt => act('stopAt', { id: active!.id, stoppedAt })}/>{/key}
        {/if}
        <span class="receipt" role="status">{#if !active && saved}<b>Saved</b> {saved.label} · {duration(saved.elapsedMs)}{/if}</span>
      </div>
      </div>
    </section>

    <section class="history" aria-label="Task history">
      <div class="history-heading"><h2>History</h2><div class="history-tools"><label class="export import-button" use:tooltip={'Restore a JSON backup. Review it before replacing your history.'}>Import<input aria-label="Import JSON" type="file" accept=".json,application/json" onchange={selectImport} disabled={busy || (!ready && !browserMode)}/></label><button class="export" use:tooltip={'Download your history as a JSON backup.'} onclick={exportHistory} disabled={busy}>{@render icon('download', 17)} Export</button></div></div>
      {#if pendingImport}
        <div class="import-preview" role="region" aria-label="Confirm history import">
          <h3>Replace your history?</h3>
          <p><strong>{pendingImport.name}</strong> contains {pendingImport.state.entries.length} tasks{activeEntry(pendingImport.state) ? ', including an unfinished timer' : ''}. This replaces all {watch.entries.length} current tasks{active ? ' and your current timer' : ''}.</p>
          <p>Running timers continue from their saved start time. Export your current history first if you want to keep it.</p>
          {#if !ready}<p>The saved history could not be read. Replacing it will discard the unreadable data.</p>{/if}
          <div><button class="small-button" onclick={exportHistory} disabled={busy}>Export current history</button><button class="small-button" onclick={() => act('import', { data: $state.snapshot(pendingImport!.state) })} disabled={busy}>Replace history</button><button class="text-button" onclick={() => { pendingImport = null; }}>Cancel</button></div>
        </div>
      {/if}
      {#if watch.entries.length}
        <div class="history-bar"><div class="views" role="group" aria-label="History view">
          <button aria-pressed={historyView === 'sessions'} onclick={() => historyView = 'sessions'}>Sessions <span class="count">{completed.length}</span></button>
          <button aria-pressed={historyView === 'week'} onclick={() => historyView = 'week'}>This week</button>
        </div>
        {#if historyView === 'sessions' && completed.length}
          <div class="search">{@render icon('search', 16)}<input bind:this={searchField} aria-label="Search task history" placeholder="Find a session…" bind:value={search}/>
            {#if search}<button aria-label="Clear session search" onclick={() => { search = ''; searchField?.focus(); }}>Clear</button>{/if}
          </div>
        {/if}
        </div>
      {/if}
      {#if historyView === 'week' && watch.entries.length}
        <Weekly entries={watch.entries} {families} {now}/>
      {:else if completed.length > 0}
        <div class="table-wrap"><table><thead><tr><th>Task</th><th>Date & start</th><th>Stopped</th><th class="elapsed-col">Elapsed</th><th><span class="sr-only">Actions</span></th></tr></thead><tbody>
          {#each filtered as entry (entry.id)}
            <tr class:just-saved={entry.id === lastSaved}><td class="task-cell">
              {#if editing === entry.id}<form class="edit-form" onsubmit={(event) => { event.preventDefault(); void act('rename', { id: entry.id, label: editLabel }); }}><input aria-label="New task label" bind:value={editLabel} maxlength="160"/><button class="small-button" disabled={busy || !editLabel.trim()}>Save</button><button class="text-button" type="button" onclick={() => { editing = null; }}>Cancel</button></form>
              {:else}
                {@const singleSpan = entry.segments.length === 1 && entry.segments[0].stoppedAt === entry.stoppedAt}
                <strong>{entry.label}</strong>
                <details><summary><span class="phone-only">{date(entry.startedAt)} · Details</span><span class="desktop-only">{entry.segments.length} work {entry.segments.length === 1 ? 'interval' : 'intervals'}</span></summary>
                  <div class="phone-only"><p>Started: {date(entry.startedAt)} · {time(entry.startedAt)}</p><p>Stopped: {date(entry.stoppedAt!)} · {time(entry.stoppedAt!)}</p>{#if singleSpan}<b>1 work interval</b>{:else}<b>Work intervals</b>{/if}</div>
                  {#each entry.segments as segment}<p class:duplicate-span={singleSpan}>{timeRange(segment.startedAt, segment.stoppedAt)}</p>{/each}
                </details>
              {/if}
            </td><td class="stamp-cell"><span>{date(entry.startedAt)}</span><small>{time(entry.startedAt)}</small></td><td class="stamp-cell"><span>{date(entry.stoppedAt!)}</span><small>{time(entry.stoppedAt!)}</small></td><td class="elapsed-col"><span class="duration">{duration(entry.elapsedMs)}</span></td><td class="row-actions">
              {#if deleting === entry.id}<div class="delete-confirm"><span>Delete this task?</span><button class="danger" disabled={busy} onclick={() => act('delete', { id: entry.id })}>Delete</button><button class="text-button" onclick={() => { deleting = null; }}>Cancel</button></div>
              {:else}
                <!-- Keep the reason accessible while Start again is disabled. -->
                <!-- svelte-ignore a11y_no_noninteractive_tabindex -->
                <span class="repeat-trigger" role="group" aria-label={`Repeat ${entry.label}`} tabindex={active && !busy ? 0 : -1} use:tooltip={active ? 'Stop the current task before starting another session.' : 'Start a new session now with the next number, such as Writing #2. The original stays in history.'}><button class="repeat-button" aria-label={`Start again: ${entry.label}`} disabled={busy || !ready || !!active} onclick={() => act('repeat', { id: entry.id })}>{@render icon('play', 14)} Start again</button></span>
                <button class="icon-button" aria-label={`Rename ${entry.label}`} use:tooltip={'Rename task'} disabled={busy} onclick={() => { editing = entry.id; editLabel = entry.label; deleting = null; }}>{@render icon('edit', 16)}</button><button class="icon-button" aria-label={`Delete ${entry.label}`} use:tooltip={'Delete task — confirmation required'} disabled={busy} onclick={() => { deleting = entry.id; editing = null; }}>{@render icon('trash', 16)}</button>{/if}
            </td></tr>
          {/each}
        </tbody></table>{#if !filtered.length}<p class="no-results">No sessions match “{search}”.</p>{/if}</div>
      {:else}
        <div class="empty">{@render icon('watch', 22)}<p>{active ? 'Stop the timer to add this session to history.' : 'Name a task and start the timer. Finished sessions appear here.'}</p></div>
      {/if}
    </section>
    <Footer />
  </main>
</div>

<style>
  .shell { max-width: 1440px; margin: auto; padding: 0 clamp(20px, 4.4vw, 64px); }
  header { min-height: 92px; display: flex; align-items: center; justify-content: space-between; gap: 24px; }
  .brand { font-size: 33px; font-weight: 900; letter-spacing: -.04em; text-decoration: none; }
  .today { display: flex; align-items: baseline; gap: 12px; font-size: 20px; font-weight: 700; }
  .today strong { font-size: 25px; font-weight: 900; font-variant-numeric: tabular-nums; }

  .timer-card { display: flex; flex-wrap: wrap; align-items: center; gap: 24px 70px; outline: 0; }
  .dial { flex: 0 1 auto; width: min(650px, 47vw); margin: -20px 0 0 -16px; }
  .panel { flex: 1 1 380px; min-width: 0; }
  .timer-top { min-height: 40px; }
  .status { display: inline-flex; align-items: center; gap: 10px; font-size: 20px; font-weight: 700; }
  .status > span { width: 14px; height: 14px; border-radius: 50%; background: var(--ink); }
  .status.running > span { background: var(--go); }
  .status.paused > span { background: transparent; border: 4px solid var(--ink); }
  .label-form { position: relative; }
  .label-form > label { font-size: 22px; font-weight: 700; }
  .label-row { display: flex; align-items: center; gap: 14px; border-bottom: 6px solid var(--ink); }
  .label-row input { width: 100%; min-width: 0; padding: 4px 0 10px; border: 0; border-radius: 0; background: transparent; font-size: clamp(38px, 4.6vw, 66px); font-weight: 900; line-height: 1.1; letter-spacing: -.045em; }
  .label-row input::placeholder { color: #3c6a3a; opacity: 1; }
  .label-row input:focus-visible { outline: 0; }
  .label-row:focus-within { border-color: var(--go); }
  #name-hint { margin: 10px 0 0; font-size: 19px; font-weight: 700; color: #8d2406; }
  .recent { position: absolute; z-index: 2; inset: 100% 0 auto; display: grid; padding: 10px; border-radius: 0 0 16px 16px; background: var(--deep); color: #fff; box-shadow: 0 18px 34px rgba(10, 33, 23, .4); }
  .recent > span { padding: 6px 12px; font-size: 17px; color: #d9ffa0; }
  .recent button { display: flex; align-items: center; gap: 12px; min-height: 48px; padding: 10px 12px; border: 0; border-radius: 8px; background: transparent; font-size: 20px; font-weight: 700; text-align: left; overflow-wrap: anywhere; }
  .recent button:hover, .recent button:focus-visible { background: #256247; outline-color: #d9ffa0; }
  .recent button :global(svg) { flex: none; }

  .digits { font-size: 11.2cqw; font-weight: 900; font-variant-numeric: tabular-nums; line-height: 1; white-space: nowrap; }
  .digits.muted { color: #b7c9bd; }
  .controls { display: flex; flex-wrap: wrap; gap: 14px; margin-top: 26px; }
  .start-trigger { display: flex; flex: 1; border-radius: 16px; }
  .primary, .secondary { display: inline-flex; align-items: center; justify-content: center; gap: 14px; min-height: 104px; padding: 0 20px; border-radius: 16px; font-weight: 900; letter-spacing: -.02em; }
  .primary { flex: 2 1 220px; border: 0; background: var(--ink); color: #fff; box-shadow: 0 9px 0 #06190f; font-size: 42px; }
  .primary:has(+ .secondary) { background: var(--go); box-shadow: 0 9px 0 #96290a; }
  .primary:hover:not(:disabled) { filter: brightness(1.18); }
  .primary:active:not(:disabled) { transform: translateY(6px); box-shadow: 0 3px 0 #06190f; }
  .secondary { flex: 1 1 130px; border: 5px solid var(--ink); background: transparent; font-size: 30px; }
  .secondary:hover:not(:disabled) { background: var(--ink); color: #fff; }
  .timer-meta { display: flex; align-items: center; flex-wrap: wrap; gap: 4px 20px; min-height: 48px; margin-top: 20px; font-size: 18px; font-weight: 600; font-variant-numeric: tabular-nums; }
  .receipt { max-width: 100%; overflow-wrap: anywhere; }
  .receipt:empty { display: none; }
  .receipt b { font-weight: 900; }

  .history { margin-top: 44px; }
  .history-heading { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 10px 20px; margin-bottom: 14px; }
  h2 { margin: 0; font-size: 44px; font-weight: 900; line-height: 1; letter-spacing: -.045em; }
  .history-tools { display: flex; gap: 10px; }
  .export { position: relative; display: inline-flex; align-items: center; justify-content: center; gap: 8px; min-height: 48px; padding: 0 18px; border: 3px solid var(--ink); border-radius: 10px; background: transparent; font-size: 18px; font-weight: 700; white-space: nowrap; }
  .export:hover { background: var(--ink); color: #fff; }
  .import-button { overflow: hidden; cursor: pointer; }
  .import-button:focus-within { outline: 4px solid var(--ink); outline-offset: 4px; }
  .import-button input { position: absolute; inset: 0; width: 100%; opacity: 0; cursor: pointer; }
  .import-preview { margin: 16px 0 24px; padding: 22px 26px 26px; border-radius: 16px; background: #fff; }
  .import-preview h3 { margin: 0 0 8px; font-size: 26px; font-weight: 900; letter-spacing: -.03em; }
  .import-preview p { margin: 8px 0; max-width: 70ch; overflow-wrap: anywhere; }
  .import-preview > div { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 16px; }
  .small-button, .repeat-button { min-height: 46px; padding: 0 16px; border: 3px solid var(--ink); border-radius: 10px; background: transparent; font-size: 17px; font-weight: 700; white-space: nowrap; }
  .small-button:hover:not(:disabled), .repeat-button:hover:not(:disabled) { background: var(--ink); color: #fff; }
  .text-button { min-height: 46px; padding: 0 12px; border: 0; background: transparent; font-size: 17px; font-weight: 700; text-decoration: underline; text-underline-offset: 4px; }
  .history-bar { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 10px 20px; margin-bottom: 14px; }
  .views { display: inline-flex; }
  .views button { min-height: 48px; padding: 0 18px; border: 3px solid var(--ink); background: transparent; font-size: 18px; font-weight: 700; }
  .views button:first-child { border-radius: 10px 0 0 10px; }
  .views button:last-child { border-left: 0; border-radius: 0 10px 10px 0; }
  .views [aria-pressed='true'] { background: var(--ink); color: #fff; }
  .count { margin-left: 4px; font-variant-numeric: tabular-nums; }
  .search { display: flex; align-items: center; gap: 10px; min-width: 0; max-width: 100%; border-bottom: 3px solid var(--ink); }
  .search input { width: 220px; min-width: 0; padding: 10px 0; border: 0; background: transparent; font-size: 18px; font-weight: 600; }
  .search input::placeholder { color: #2f5a35; opacity: 1; }
  .search input:focus-visible { outline: 0; }
  .search:focus-within { border-color: var(--go); }
  .search button { min-height: 44px; border: 0; background: transparent; font-size: 17px; font-weight: 700; text-decoration: underline; }
  .empty { display: flex; align-items: center; gap: 14px; padding: 24px 0 28px; border-top: 3px solid var(--ink); font-size: 20px; font-weight: 600; }
  .empty p { margin: 0; }

  .table-wrap { overflow-x: auto; }
  .phone-only { display: none; }
  table { width: 100%; border-collapse: collapse; text-align: left; }
  th { padding: 10px 24px 10px 0; font-size: 17px; font-weight: 700; }
  td { padding: 16px 24px 16px 0; border-top: 3px solid var(--ink); vertical-align: top; white-space: nowrap; font-variant-numeric: tabular-nums; }
  td:last-child, th:last-child { padding-right: 0; }
  td.task-cell { min-width: 200px; max-width: 380px; white-space: normal; }
  td strong { font-size: 23px; font-weight: 800; line-height: 1.2; letter-spacing: -.02em; overflow-wrap: anywhere; }
  td small { display: block; font-size: 16px; }
  .elapsed-col { text-align: right; }
  .duration { font-size: 27px; font-weight: 900; line-height: 1.1; }
  .row-actions { text-align: right; }
  .repeat-trigger { display: inline-flex; border-radius: 10px; vertical-align: middle; }
  .repeat-trigger:focus-visible { outline: 4px solid var(--ink); outline-offset: 4px; }
  .repeat-button { display: inline-flex; align-items: center; gap: 8px; }
  .repeat-button:disabled { pointer-events: none; }
  .icon-button { display: inline-grid; place-items: center; width: 46px; height: 46px; margin-left: 4px; border: 0; border-radius: 10px; background: transparent; vertical-align: middle; }
  .icon-button:hover { background: var(--ink); color: #fff; }
  details { margin-top: 4px; font-size: 16px; }
  summary { cursor: pointer; }
  details p { margin: 6px 0; overflow-wrap: anywhere; }
  .edit-form { display: flex; flex-wrap: wrap; gap: 8px; }
  .edit-form input { width: 100%; min-width: 0; padding: 10px 12px; border: 3px solid var(--ink); border-radius: 10px; background: #fff; font-size: 19px; font-weight: 600; }
  .delete-confirm { display: flex; flex-wrap: wrap; align-items: center; justify-content: flex-end; gap: 8px; }
  .delete-confirm span { width: 100%; font-weight: 700; }
  .danger { min-height: 46px; padding: 0 18px; border: 0; border-radius: 10px; background: #a62a0b; color: #fff; font-size: 17px; font-weight: 800; }
  .no-results { padding: 18px 0; border-top: 3px solid var(--ink); margin: 0; font-size: 19px; }
  .error { display: flex; align-items: center; justify-content: space-between; gap: 16px; margin-bottom: 18px; padding: 16px 20px; border-radius: 12px; background: #a62a0b; color: #fff; font-size: 18px; font-weight: 600; }
  .error button { min-height: 44px; padding: 0 16px; border: 2px solid #fff; border-radius: 8px; background: transparent; white-space: nowrap; }
  .error button:focus-visible { outline-color: #fff; }
  :global(.tippy-box[data-theme~='taskwatch']) { border-radius: 10px; background: var(--deep); color: #fff; font: 600 17px/1.4 'Red Hat Display', 'Segoe UI', sans-serif; }
  :global(.tippy-box[data-theme~='taskwatch'] .tippy-content) { padding: 10px 14px; }
  :global(.tippy-box[data-theme~='taskwatch'] .tippy-arrow) { color: var(--deep); }
  .just-saved { animation: saved-flash 1.4s ease-out both; }
  @keyframes saved-flash { from { background: #fff; } to { background: transparent; } }
  .sr-only { position: absolute; top: 0; left: 0; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; border: 0; }

  @media (max-width: 900px) {
    header { min-height: 72px; }
    .brand { font-size: 28px; }
    .today { font-size: 17px; gap: 8px; }
    .today strong { font-size: 20px; }
    .dial { width: min(440px, 84vw); margin: 0 auto; }
    .panel { flex-basis: 100%; }
    .primary, .secondary { min-height: 84px; }
    .primary { font-size: 34px; }
    .secondary { font-size: 25px; }
  }
  @media (max-width: 860px) {
    h2 { font-size: 36px; }
    .search { flex: 1 1 200px; }
    .search input { flex: 1; width: 100%; }
    .table-wrap { overflow: visible; }
    table, tbody { display: block; }
    thead, .stamp-cell, .desktop-only, .duplicate-span { display: none; }
    tbody tr { display: grid; grid-template-columns: minmax(0, 1fr) auto; gap: 6px 14px; padding: 16px 0; border-top: 3px solid var(--ink); }
    td, td.task-cell, td.row-actions { min-width: 0; max-width: none; padding: 0; border: 0; }
    td.task-cell { grid-column: 1; }
    td.elapsed-col { grid-column: 2; }
    .phone-only { display: initial; }
    div.phone-only { display: block; }
    summary { padding: 9px 0; }
    details { margin-top: 0; }
    .row-actions { grid-column: 1 / -1; display: flex; align-items: center; gap: 4px; }
    .repeat-trigger { margin-right: auto; }
    .delete-confirm { width: 100%; }
    .error { align-items: flex-start; flex-direction: column; }
  }
  /* Phones: the watch shrinks with the screen, so the task name and the buttons stay in view. */
  @media (max-width: 600px) {
    header { min-height: 56px; }
    .brand { font-size: 25px; }
    .timer-card { gap: 8px 0; }
    .dial { width: clamp(150px, min(80vw, 100svh - 372px), 360px); margin-top: 2px; }
    .timer-top { min-height: 30px; }
    .status { font-size: 18px; }
    .label-form > label { font-size: 18px; }
    .label-row { border-bottom-width: 5px; }
    .label-row input { padding: 0 0 6px; font-size: 32px; }
    #name-hint { margin-top: 6px; font-size: 17px; }
    .controls { gap: 10px; margin-top: 16px; }
    .primary, .secondary { min-height: 68px; border-radius: 14px; }
    .primary { flex-basis: 150px; box-shadow: 0 6px 0 #06190f; font-size: 29px; }
    .primary:has(+ .secondary) { box-shadow: 0 6px 0 #96290a; }
    .secondary { flex-basis: 110px; border-width: 4px; font-size: 22px; }
    .timer-meta { min-height: 44px; margin-top: 14px; font-size: 17px; }
    .history { margin-top: 24px; }
  }
  @media (prefers-reduced-motion: reduce) { .just-saved { animation: none; } }
</style>
