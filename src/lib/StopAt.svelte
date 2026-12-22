<script lang="ts">
  import { finishAt } from './engine';
  import { duration, type Entry } from './timer';

  let { entry, now, busy, onfinish }: {
    entry: Entry; now: number; busy: boolean; onfinish: (stamp: string) => Promise<string | undefined>
  } = $props();
  let dialog: HTMLDialogElement;
  let value = $state('');
  let initial = $state({ ms: 0, local: '' });
  let failure = $state('');
  function localTime(ms: number) {
    const d = new Date(ms);
    return new Date(ms - d.getTimezoneOffset() * 60_000).toISOString().slice(0, -1).replace(/\.000$/, '');
  }
  const preview = $derived.by(() => {
    if (!value) return { error: 'Choose a finish date and time.' };
    // Keep the actual instant for the default, including a repeated DST hour.
    const ms = value === initial.local ? initial.ms : new Date(value).getTime();
    try {
      if (Number.isFinite(ms) && localTime(ms).slice(0, value.length) !== value)
        throw new Error('That time does not exist in your local time zone.');
      const finished = finishAt(entry, ms, now);
      return { total: duration(finished.elapsedMs), stamp: finished.stoppedAt!, error: '' };
    } catch (e) { return { error: e instanceof Error ? e.message : 'Invalid finish time.' }; }
  });
  function show() {
    const paused = entry.segments.at(-1)?.stoppedAt;
    const ms = paused ? Date.parse(paused) : Math.max(Math.floor(now / 1000) * 1000, Date.parse(entry.startedAt));
    initial = { ms, local: localTime(ms) };
    value = initial.local; failure = '';
    dialog.showModal();
  }
  async function save(e: SubmitEvent) {
    e.preventDefault();
    if (busy || !preview.stamp) return;
    failure = await onfinish(preview.stamp) ?? '';
  }
</script>
<button type="button" class="trigger" onclick={show} aria-haspopup="dialog" disabled={busy}>Stop at…</button>
<dialog bind:this={dialog} aria-labelledby="finish-title" aria-describedby="finish-help" oncancel={e => { if (busy) e.preventDefault(); }}>
  <form onsubmit={save}>
    <header><h2 id="finish-title">Choose a finish time</h2><p>{entry.label}</p></header>
    <label for="finish-time">Finish time (local)</label>
    <input id="finish-time" type="datetime-local" step="any" bind:value disabled={busy} required
      aria-invalid={!!preview.error} aria-describedby="finish-preview finish-help" oninput={() => failure = ''}/>
    <div id="finish-preview" class:invalid={!!preview.error} aria-live="polite">
      {#if preview.error}{preview.error}{:else}<span>Working time to save</span><strong>{preview.total}</strong>{/if}
    </div>
    <small id="finish-help">Breaks are excluded. Work after the finish time will be removed.</small>
    {#if failure}<p class="invalid" role="alert">{failure}</p>{/if}
    <div class="actions"><button type="button" onclick={() => dialog.close()} disabled={busy}>Cancel</button>
      <button class="save" disabled={busy || !preview.stamp}>Stop at this time</button></div>
  </form>
</dialog>
<style>
  .trigger { min-height: 44px; padding: 0; border: 0; background: transparent; font-size: 18px; font-weight: 700; text-decoration: underline; text-underline-offset: 4px; white-space: nowrap; }
  dialog { width: min(480px, calc(100% - 32px)); max-height: 90dvh; overflow: auto; padding: 0; border: 0; border-radius: 18px; background: #fff; color: var(--ink); box-shadow: 0 30px 80px rgba(10, 33, 23, .5); }
  dialog::backdrop { background: rgba(10, 33, 23, .65); }
  form { padding: 28px; }
  h2 { margin: 0; font-size: 32px; font-weight: 900; line-height: 1.05; letter-spacing: -.04em; }
  header p { margin: 8px 0 22px; font-size: 19px; font-weight: 600; overflow-wrap: anywhere; }
  label { display: block; margin-bottom: 6px; font-weight: 700; }
  input { width: 100%; min-width: 0; padding: 12px; border: 3px solid var(--ink); border-radius: 10px; background: #fff; font-size: 18px; font-weight: 600; }
  #finish-preview { display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: 8px; margin: 16px 0 10px; padding: 14px 16px; border-radius: 10px; background: var(--lime); font-weight: 600; }
  #finish-preview strong { font-size: 26px; font-weight: 900; font-variant-numeric: tabular-nums; }
  .invalid, #finish-preview.invalid { background: #ffe6dc; color: #8d2406; }
  small { display: block; font-size: 16px; }
  .actions { display: flex; justify-content: flex-end; flex-wrap: wrap; gap: 10px; margin-top: 22px; }
  .actions button { min-height: 52px; padding: 0 20px; border: 3px solid var(--ink); border-radius: 10px; background: transparent; font-size: 18px; font-weight: 800; }
  .actions .save { background: var(--ink); color: #fff; }
</style>
