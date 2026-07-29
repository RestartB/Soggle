<script lang="ts">
  import { asset } from '$app/paths';
  import './layout.css';
  let { children } = $props();
</script>

<svelte:head>
  <title>Soggle</title>
  <link rel="icon" href={asset('/icon.webp')} />

  <meta property="og:title" content="Soggle" />
  <meta property="og:description" content="How many guesses will it take for you to guess Soggy?" />
  <meta property="og:url" content="https://soggle.restartb.xyz" />
  <meta property="og:image" content="https://soggle.restartb.xyz/icon.webp" />
  <meta name="description" content="How many guesses will it take for you to guess Soggy?" />
</svelte:head>

{@render children()}
