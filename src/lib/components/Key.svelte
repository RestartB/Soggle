<script lang="ts">
	let { key, className = '', status = -1 } = $props();

	function simulateKeyPress(key: string) {
		return () => {
			const event = new KeyboardEvent('keydown', { key });
			document.dispatchEvent(event);
		};
	}
</script>

<button
	class={`flex h-12 min-w-fit flex-1 cursor-pointer items-center justify-center rounded-lg border-2 border-zinc-300 text-xl font-bold transition-all hover:brightness-120 dark:border-zinc-700 ${className}`}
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
	<span class="text-center">{key}</span>
</button>
