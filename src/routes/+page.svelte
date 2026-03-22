<script lang="ts">
  const included = [
    {title: "Routing", description: "File-based routing. No config. No magic strings."},
    {title: "Data Loading", description: "Load server-side or client-side. Type-safe by default."},
    {title: "Forms", description: "Progressive enhancement. Works without JavaScript."},
    {title: "API Routes", description: "Build your backend in the same codebase."},
    {title: "Remote Functions", description: "Type-safe RPC between client and server."},
    {title: "SSR & Prerendering", description: "Fast initial loads. SEO that actually works."},
    {title: "Animations", description: "Built-in transitions. No extra libraries."},
    {title: "Service Workers", description: "Offline support and PWAs out of the box."},
    {title: "Image Optimization", description: "Automatic optimization and responsive images."},
  ];

  const benefits = [
    {title: "Zero Configuration", description: "Sensible defaults. Start building immediately."},
    {title: "Deploy Anywhere", description: "Cloudflare, Vercel, Netlify, Node, static, and more. One codebase, platform independent."},
    {title: "Web Standards", description: "Built on fetch, FormData, and real web APIs."},
    {title: "TypeScript First", description: "Automatic type inference for everything."},
    {title: "Fast as Hell", description: "Minimal JS shipped. Instant page loads."},
    {title: "Actually Good DX", description: "HMR that works. Errors that make sense."},
  ];

  let copied = $state(false);

  async function copyToClipboard() {
    try {
      await navigator.clipboard.writeText("npx sv create my-app");
      copied = true;

      setTimeout(() => {
        copied = false;
      }, 2000);
    } catch (err) {
      console.error("Failed to copy:", err);
    }
  }
</script>

<svelte:head>
  <title>Just Fucking Use SvelteKit - Stop Framework Hopping</title>
  <meta name="description" content="Stop overthinking. Stop framework hopping. Just use SvelteKit." />
</svelte:head>

<div class="container">
  <header>
    <h1>Just Fucking Use <span class="highlight">SvelteKit</span></h1>
    <p class="tagline">Stop overthinking. Stop framework hopping. Just build.</p>
  </header>

  <section class="included">
    <h2 class="emphasis">What's Included</h2>
    <section class="intro">
      <p>Everything under the fucking sun. Stop stitching together libraries and get shit done.</p>
    </section>

    <div class="grid">
      {#each included as item (item.title)}
        <div class="card">
          <h3>{item.title}</h3>
          <p>{item.description}</p>
        </div>
      {/each}
    </div>
  </section>

  <section class="benefits">
    <h2 class="emphasis">Why It's Better</h2>
    <section class="intro">
      <p>You're treated as an adult that has a fucking life.</p>
    </section>

    <div class="grid">
      {#each benefits as benefit (benefit.title)}
        <div class="card">
          <h3>{benefit.title}</h3>
          <p>{benefit.description}</p>
        </div>
      {/each}
    </div>
  </section>

  <section class="cta">
    <h2>Get Fucking Started</h2>
    <button class="code-wrapper" onclick={copyToClipboard} aria-label="Copy to clipboard">
      <pre><code>npx sv create my-app</code></pre>
      <div class="copy-btn-icon">
        {#if copied}
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor">
            <polyline points="20 6 9 17 4 12"></polyline>
          </svg>
        {:else}
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor">
            <rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect>
            <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path>
          </svg>
        {/if}
      </div>
    </button>
    <p class="small">That's it. You're done. Get to work you fucktard.</p>
  </section>

  <footer>
    <p>
      Inspired by <a href="https://justfuckinguse.com/" target="_blank" rel="noopener noreferrer">justfuckinguse.com</a>
    </p>
    <p>
      Made by <a href="https://noahdunbar.com" target="_blank" rel="noopener">Noah Dunbar</a> (<a href="https://github.com/The-Noah" target="_blank" rel="noopener noreferrer">GitHub</a>) in
      appreciation SvelteKit
    </p>
    <p class="docs-link">
      View the <a href="https://svelte.dev/docs/kit/introduction" target="_blank" rel="noopener noreferrer">docs</a> or
      <a href="https://svelte.dev/tutorial/svelte/welcome-to-svelte" target="_blank" rel="noopener noreferrer">tutorial</a>
    </p>
  </footer>
</div>

<style>
  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 2rem;
  }

  header {
    text-align: center;
    padding: 4rem 0 2rem;
  }

  h1 {
    font-size: clamp(2.5rem, 8vw, 5rem);
    font-weight: 900;
    margin: 0;
    background: linear-gradient(135deg, #ff3e00 0%, #ff8a00 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .highlight {
    display: inline-block;
  }

  .tagline {
    font-size: clamp(1.2rem, 3vw, 1.8rem);
    margin-top: 1rem;
    opacity: 0.9;
    font-weight: 300;
  }

  .intro {
    text-align: center;
    max-width: 800px;
    margin: 4rem auto;
    font-size: clamp(1.1rem, 2.5vw, 1.3rem);
    line-height: 1.8;
  }

  .intro p {
    margin: 1.5rem 0;
  }

  .emphasis {
    background: linear-gradient(135deg, #ff3e00 0%, #ff8a00 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .included {
    margin: 6rem 0;
  }

  .benefits {
    margin: 6rem 0;
  }

  h2 {
    text-align: center;
    font-size: clamp(2rem, 5vw, 3rem);
    margin-bottom: 3rem;
    font-weight: 800;
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 2rem;
    margin-top: 3rem;
  }

  .card {
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 12px;
    padding: 2rem;
    transition: all 150ms ease-in-out;
    backdrop-filter: blur(10px);
  }

  .card:hover {
    background: rgba(255, 255, 255, 0.06);
    border-color: rgba(255, 62, 0, 0.3);
    transform: translateY(-4px);
    box-shadow: 0 8px 32px rgba(255, 62, 0, 0.15);
  }

  .card h3 {
    font-size: 1.5rem;
    margin: 0 0 1rem;
    color: #ff6b35;
    font-weight: 700;
  }

  .card p {
    margin: 0;
    line-height: 1.7;
    opacity: 0.9;
    font-size: 1rem;
  }

  .cta {
    text-align: center;
    margin: 6rem 0;
    padding: 4rem 2rem;
    background: rgba(255, 255, 255, 0.02);
    border-radius: 16px;
    border: 1px solid rgba(255, 255, 255, 0.08);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 4rem;
  }

  .cta h2,
  .cta p {
    margin: 0;
  }

  .code-wrapper {
    padding: 1rem;
    background: rgba(0, 0, 0, 0.4);
    font: inherit;
    color: inherit;
    border-radius: 8px;
    border: 1px solid rgba(255, 62, 0, 0.3);
    display: flex;
    gap: 2rem;
    align-items: center;
    cursor: pointer;
    transition: transform 150ms ease-in-out;
  }

  .code-wrapper:hover {
    border-color: rgba(255, 62, 0, 0.6);
    background: rgba(0, 0, 0, 0.6);
    transform: scale(1.02);
  }

  .copy-btn-icon {
    padding: 0.5rem;
    background: rgba(255, 255, 255, 0.1);
    border: 1px solid rgba(255, 62, 0, 0.3);
    border-radius: 4px;
    cursor: pointer;
    color: #ff6b35;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 150ms ease-in-out;
    z-index: 1;
  }

  .copy-btn-icon:hover {
    background: rgba(255, 62, 0, 0.2);
    border-color: rgba(255, 62, 0, 0.6);
  }

  .copy-btn-icon svg {
    stroke-width: 2px;
    stroke-linecap: round;
    stroke-linejoin: round;
  }

  pre {
    margin: 0;
    padding-left: 1rem;
    font-size: clamp(1rem, 2vw, 1.3rem);
    transition: all 150ms ease-in-out;
  }

  code {
    color: #ff6b35;
    font-family: "Courier New", monospace;
    font-weight: 600;
  }

  .small {
    font-size: 1.1rem;
    opacity: 0.8;
  }

  footer {
    text-align: center;
    padding: 3rem 0 2rem;
    margin-top: 4rem;
    border-top: 1px solid rgba(255, 255, 255, 0.1);
    opacity: 0.8;
  }

  footer p {
    margin: 0.75rem 0;
    font-size: 0.95rem;
  }

  footer .docs-link {
    margin-top: 1.5rem;
    opacity: 0.7;
  }

  footer a {
    color: #ff6b35;
    text-decoration: none;
    font-weight: 600;
    transition: opacity 150ms ease-in-out;
  }

  footer a:hover {
    opacity: 0.8;
    text-decoration: underline;
  }

  @media (max-width: 768px) {
    .container {
      padding: 1rem;
    }

    header {
      padding: 2rem 0 1rem;
    }

    .grid {
      grid-template-columns: 1fr;
      gap: 1.5rem;
    }

    .card {
      padding: 1.5rem;
    }

    .cta {
      padding: 3rem 1.5rem;
    }
  }
</style>
