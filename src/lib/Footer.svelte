<script lang="ts">
  import { appFactsUrl } from '#lib/facts.ts';
</script>

<footer>
  <div class="credit">Built by <a href="https://catalystforge.com/tools/" target="_blank" rel="noopener noreferrer">Catalyst Forge</a><span aria-hidden="true">·</span><a href="https://catalystforge.com/tools/" target="_blank" rel="noopener noreferrer">More tools ↗</a></div>
  <nav aria-label="Product information"><a href="/privacy">Privacy &amp; storage</a><span class="facts-name">xFacts</span><a href={appFactsUrl} target="_blank" rel="noopener noreferrer">AppFacts ↗</a><a href="/facts/features">FeatureFacts</a></nav>
</footer>

<style>
  footer { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px 24px; margin-top: 48px; padding: 24px 0 32px; border-top: 3px solid var(--ink); font-size: 17px; font-weight: 600; }
  .credit, nav { display: flex; align-items: center; flex-wrap: wrap; gap: 4px 18px; }
  .credit { gap: 4px 8px; }
  .credit > span { display: none; }
  a { padding: 8px 0; text-underline-offset: 4px; }
  a:hover { text-decoration-thickness: 3px; }
  .facts-name { font-weight: 800; }
</style>
