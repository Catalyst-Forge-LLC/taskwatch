<svelte:head><title>Privacy · Taskwatch</title><meta name="description" content="How Taskwatch stores your tasks and protects your history."/></svelte:head>
<script lang="ts">import '#lib/app.css'; import Footer from '#lib/Footer.svelte';</script>
<main>
  <a href="/">Back to Taskwatch</a>
  <h1>Your time belongs to you.</h1>
  <p>The public Taskwatch app stores labels, timestamps, and task history in this browser on this device. Taskwatch does not upload your task content. There are no accounts, cloud sync, ads, or application analytics.</p>
  <h2>Keep a backup</h2>
  <p>Clearing site data, switching browsers, or using a private browsing session can remove or separate your history. Export JSON to keep a backup. Import JSON lets you restore it or move it between devices. An import replaces the current history only after you confirm.</p>
  <p>An unfinished task keeps accruing working time while the tab is closed. Pause or stop before leaving. If you forget, use <strong>Stop at…</strong> and choose when you actually finished; you can review the working time before saving.</p>
  <h2>Each address is separate</h2>
  <p>Your local app, the workers.dev address, and any custom domain have separate browser storage. Export from the old address and import at the new one when moving. Two devices do not sync.</p>
  <h2>Hosting</h2>
  <p>Cloudflare serves the public site's static files and may process ordinary request metadata such as your IP address and requested path. We do not include a performance beacon or other third-party scripts. The public build's security policy blocks external analytics connections. Task labels are not put in URLs or page titles.</p>
  <h2>Local file mode</h2>
  <p>The optional local Node app saves history to a JSON file on the computer running it. In that mode your browser sends timer actions to your own local server. It is a separate storage mode from this public browser-only app.</p>
  <Footer />
</main>
<style>
  main { max-width: 820px; margin: 0 auto; padding: 32px 24px 0; }
  main > a:first-child { display: inline-block; padding: 8px 0; font-weight: 700; text-underline-offset: 4px; }
  h1 { margin: 28px 0 24px; font-size: clamp(44px, 8vw, 84px); font-weight: 900; line-height: .92; letter-spacing: -.055em; text-wrap: balance; }

  h2 { margin: 36px 0 8px; font-size: 30px; font-weight: 900; line-height: 1.1; letter-spacing: -.035em; }
  p { margin: 0 0 14px; font-size: 20px; line-height: 1.55; }
</style>
