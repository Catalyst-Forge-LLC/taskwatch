<script lang="ts">
  import type { Snippet } from 'svelte';
  let { ms, running, children }: { ms: number; running: boolean; children: Snippet } = $props();
  const seconds = $derived(Math.floor(ms / 1000));
  const ticks = Array.from({ length: 60 }, (_, i) => ({ turn: i * 6, long: i % 5 === 0 }));
</script>

<!-- The picture follows the clock below. The digits inside it are the real readout. -->
<div class="face">
  <svg viewBox="0 -90 500 610" aria-hidden="true">
    <defs>
      <linearGradient id="steel" x1="0" x2="1" y1="0" y2="1"><stop offset="0" stop-color="#fbfdf7"/><stop offset=".35" stop-color="#aab7ae"/><stop offset=".6" stop-color="#eef3ee"/><stop offset="1" stop-color="#6f7f75"/></linearGradient>
      <linearGradient id="knob" x1="0" x2="1"><stop offset="0" stop-color="#6f7f75"/><stop offset=".3" stop-color="#fbfdf7"/><stop offset=".7" stop-color="#aab7ae"/><stop offset="1" stop-color="#5a6a60"/></linearGradient>
      <radialGradient id="dial" cx=".5" cy=".38"><stop offset="0" stop-color="#256247"/><stop offset="1" stop-color="#0d2b1e"/></radialGradient>
    </defs>
    <ellipse cx="258" cy="516" rx="190" ry="14" fill="#143c2b" opacity=".28"/>
    <rect x="226" y="-38" width="48" height="50" fill="url(#knob)"/>
    <rect class="crown" class:pressed={running} x="205" y="-74" width="90" height="46" rx="9" fill="url(#knob)"/>
    <g transform="rotate(43 250 250)"><rect x="236" y="-22" width="28" height="34" fill="url(#knob)"/><rect x="226" y="-36" width="48" height="24" rx="6" fill="url(#knob)"/></g>
    <circle cx="250" cy="250" r="250" fill="url(#steel)"/>
    <circle cx="250" cy="250" r="226" fill="#0a2117"/>
    <circle cx="250" cy="250" r="220" fill="url(#dial)"/>
    <g stroke="#d9ffa0">{#each ticks as { turn, long } (turn)}<path d={long ? 'M250 38V72' : 'M250 38V52'} stroke-width={long ? 9 : 3} transform="rotate({turn} 250 250)"/>{/each}</g>
    <g class="numbers"><text x="250" y="119">60</text><text x="390" y="265">15</text><text x="250" y="411">30</text><text x="110" y="265">45</text></g>
    <path d="M243 250 246 128h8l3 122Z" fill="#fff" transform="rotate({seconds / 10} 250 250)"/>
    <g transform="rotate({seconds * 6} 250 250)"><path d="m247 290 1.6-238h2.8L253 290Z" fill="#ff5a2b"/><circle cx="250" cy="250" r="13" fill="#ff5a2b"/></g>
    <circle cx="250" cy="250" r="5" fill="#0d2b1e"/>
    <path d="M92 150A190 190 0 0 1 300 62 260 260 0 0 0 92 150Z" fill="#fff" opacity=".1"/>
  </svg>
  <div class="readout">{@render children()}</div>
</div>

<style>
  .face { position: relative; container-type: inline-size; }
  svg { display: block; width: 100%; height: auto; overflow: visible; }
  .crown { transition: transform .15s; }
  .crown.pressed { transform: translateY(14px); }
  .numbers { fill: #d9ffa0; font-size: 42px; font-weight: 800; text-anchor: middle; }
  .readout { position: absolute; left: 50%; top: 69.7%; transform: translate(-50%, -50%); padding: 1.3cqw 3.4cqw; border: 3px solid #d9ffa0; border-radius: 12px; background: #061a11; color: #fff; }
  @media (prefers-reduced-motion: reduce) { .crown { transition: none; } }
</style>
