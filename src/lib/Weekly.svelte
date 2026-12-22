<script lang="ts">
  import type { Entry } from './timer';
  import { timeRange, workingTime } from './display';
  import { weekStart, weeklyGroups } from './sessions';
  let { entries, families, now }: { entries: Entry[]; families: Map<string, string>; now: number } = $props();
  const second = $derived(Math.floor(now / 1000));
  const groups = $derived(weeklyGroups(entries, families, second * 1000));
  const total = $derived(groups.reduce((sum, group) => sum + group.total, 0));
  const start = $derived(weekStart(now));
  const range = $derived.by(() => {
    const first = new Date(start), last = new Date(start);
    last.setDate(first.getDate() + 6);
    return new Intl.DateTimeFormat(undefined, { weekday: 'short', month: 'short', day: 'numeric' }).formatRange(first, last);
  });
</script>
<section aria-label="Weekly task totals">
  <header><div><span>This week</span><h3>{range}</h3></div><div class="total"><span>Total work</span><strong>{workingTime(total)}</strong></div></header>
  {#each groups as group (group.name)}
    <details><summary>
      <div class="family"><b>{group.name}</b><span>{group.sessions.length} {group.sessions.length === 1 ? 'session' : 'sessions'}</span></div>
      <strong>{workingTime(group.total)}</strong>
    </summary>
      <ul>{#each group.sessions as item (item.entry.id)}
        <li><b>{item.entry.label}</b><span>{timeRange(item.entry.startedAt, item.entry.stoppedAt)}{#if !item.entry.stoppedAt} · {item.entry.segments.at(-1)?.stoppedAt ? 'Paused' : 'Running'}{/if}</span><strong>{workingTime(item.contribution)} this week</strong></li>
      {/each}</ul>
    </details>
  {:else}<p>No work recorded this week.</p>{/each}
</section>
<style>
  header { display: flex; justify-content: space-between; align-items: end; flex-wrap: wrap; gap: 8px 20px; padding: 4px 0 16px; }
  header span, .family span, li span { font-size: 17px; }
  header span { display: block; font-weight: 700; }
  h3 { margin: 0; font-size: 26px; font-weight: 800; letter-spacing: -.03em; }
  .total { text-align: right; }
  .total strong { font-size: 34px; font-weight: 900; line-height: 1; }
  details { border-top: 3px solid var(--ink); }
  summary { display: grid; grid-template-columns: 16px minmax(0, 1fr) auto; align-items: center; gap: 14px; padding: 14px 0; list-style: none; cursor: pointer; }
  summary::-webkit-details-marker { display: none; }
  summary::before { content: ''; width: 11px; height: 11px; border: solid var(--ink); border-width: 0 4px 4px 0; transform: rotate(-45deg); }
  details[open] > summary::before { transform: rotate(45deg); }
  .family { display: grid; }
  b { font-size: 22px; font-weight: 800; line-height: 1.2; overflow-wrap: anywhere; }
  strong { font-variant-numeric: tabular-nums; }
  summary strong { font-size: 25px; font-weight: 900; text-align: right; }
  ul { list-style: none; margin: 0; padding: 0 0 12px 30px; }
  li { display: grid; grid-template-columns: minmax(0, 1fr) auto; gap: 2px 16px; padding: 12px 0; border-top: 1px solid var(--ink); }
  li b { font-size: 19px; }
  li span { grid-column: 1; }
  li strong { grid-column: 2; grid-row: 1 / 3; align-self: center; font-size: 18px; }
  @media (max-width: 520px) { ul { padding-left: 0; } li { grid-template-columns: 1fr; } li strong { grid-column: 1; grid-row: auto; } }
</style>
