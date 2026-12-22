<script lang="ts">
  import '#lib/app.css';
  import Footer from '#lib/Footer.svelte';
  import { featureFacts } from '#lib/facts.ts';
</script>
<svelte:head><title>FeatureFacts · Taskwatch</title><meta name="description" content="Taskwatch's declared capabilities and verification limits."/></svelte:head>
<main>
  <a class="back" href="/">Back to Taskwatch</a>
  <p class="eyebrow">xFacts label · FeatureFacts</p>
  <h1>Taskwatch</h1>
  <p class="intro">What can this product do?</p>
  <div class="label"><div class="label-title">Capabilities <span>Released · Experimental</span></div>
    {#each featureFacts.features as feature}
      <section><h2>{feature.name}</h2><p>{feature.conditions[0].value}</p><span>Declared · Docs & tests partially assessed</span></section>
    {/each}
  </div>
  <p class="limits">{featureFacts.verification_limits}</p>
  <p class="sources">Declaration by {featureFacts.declaration.actor} · {featureFacts.generated.date}<br/><a href="/facts/features.md">Read label source</a> · <a href="/facts/features.json">JSON</a> · <a href="https://featurefacts.dev" target="_blank" rel="noopener noreferrer">About FeatureFacts ↗</a></p>
  <Footer />
</main>
<style>
  main { max-width: 820px; margin: 0 auto; padding: 32px 24px 0; }
  main > a:first-child { display: inline-block; padding: 8px 0; font-weight: 700; text-underline-offset: 4px; }
  h1 { margin: 28px 0 24px; font-size: clamp(44px, 8vw, 84px); font-weight: 900; line-height: .92; letter-spacing: -.055em; text-wrap: balance; }

  .eyebrow { margin: 24px 0 0; font-size: 18px; font-weight: 700; }
  h1 { margin-top: 4px; margin-bottom: 8px; }
  .intro { margin: 0 0 26px; font-size: 22px; }
  .label { border: 5px solid #111; background: #fff; color: #111; }
  .label-title { display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: 4px 16px; padding: 16px 22px; border-bottom: 14px solid #111; font-size: 30px; font-weight: 900; letter-spacing: -.035em; }
  .label-title span { font-size: 17px; font-weight: 600; letter-spacing: 0; }
  section { padding: 16px 22px; border-bottom: 2px solid #111; }
  section:last-child { border: 0; }
  h2 { margin: 0 0 4px; font-size: 22px; font-weight: 800; line-height: 1.2; }
  section p { margin: 0 0 4px; }
  section > span { font-size: 16px; }
  .limits { margin-top: 24px; }
</style>
