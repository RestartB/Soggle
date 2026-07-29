<script lang="ts">
  import { Delete, CornerDownLeft } from '@lucide/svelte';
  let { key, className = '', status = -1 } = $props();

  function simulateKeyPress(key: string) {
    return () => {
      console.debug('Virtual key pressed: ', key);
      const event = new KeyboardEvent('keydown', { key });
      window.dispatchEvent(event);
      console.debug('Dispatched');
    };
  }
</script>

<button
  class={`flex h-12 min-w-fit flex-1 cursor-pointer touch-manipulation items-center justify-center rounded-lg border-2 border-zinc-300 text-xl font-bold transition-all hover:brightness-120 active:scale-95 dark:border-zinc-700 ${className}`}
  class:bg-zinc-200={status === -1}
  class:dark:bg-zinc-800={status === -1}
  class:bg-zinc-400={status === 0}
  class:dark:bg-zinc-500={status === 0}
  class:bg-orange-400={status === 1}
  class:dark:bg-orange-600={status === 1}
  class:bg-green-400={status === 2}
  class:dark:bg-green-600={status === 2}
  onclick={simulateKeyPress(key === 'BACK' ? 'BACKSPACE' : key)}
>
  {#if key === 'BACK'}
    <Delete />
  {:else if key === 'ENTER'}
    <CornerDownLeft />
  {:else}
    <span class="text-center">{key}</span>
  {/if}
</button>
