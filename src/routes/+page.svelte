<script lang="ts">
  /* eslint-disable svelte/require-each-key */
  import { onMount } from 'svelte';

  import Key from '#lib/components/Key.svelte';
  import FullscreenOverlay from '#lib/components/FullscreenOverlay.svelte';
  import { LoaderCircle, Frown, PartyPopper } from '@lucide/svelte';

  import { Confetti } from 'svelte-confetti';
  import { Toaster, toast } from 'svelte-sonner';
  import { asset } from '$app/paths';
  import { fiveLetterWords } from '#lib/words.ts';

  const word = 'SOGGY';
  const alphabet = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ';

  let rows: string[][] = $state([]);
  let rowStatuses: number[][] = $state([]);

  let activeRow: number = $state(0);
  let pos: number = $state(0);

  let gameReady = $state(false);
  let gameActive = $state(false);
  let lossOverlayOpen = $state(false);
  let winOverlayOpen = $state(false);

  let letterStatuses: Record<string, number> = $state({});

  function startGame() {
    gameActive = false;
    gameReady = false;
    lossOverlayOpen = false;
    winOverlayOpen = false;

    rows = [];
    rowStatuses = [];
    alphabet.split('').forEach((letter) => {
      letterStatuses[letter] = -1; // -1 = not pressed
    });

    for (let step = 0; step < 6; step++) {
      rows.push(['', '', '', '', '']);
      rowStatuses.push([-1, -1, -1, -1, -1]);
    }

    activeRow = 0;
    gameActive = true;
    gameReady = true;
  }

  function calculateRow() {
    let i = 0;
    let greens = 0;

    if (!fiveLetterWords.includes(rows[activeRow].join('').toLowerCase())) {
      toast.error('Invalid word');
      return;
    }

    for (let tile in rows[activeRow]) {
      tile = rows[activeRow][tile];
      console.debug(tile);
      if (word.includes(tile) && word[i] == tile) {
        console.debug('green');
        rowStatuses[activeRow][i] = 2;
        greens += 1;

        if (letterStatuses[tile] < 2) {
          letterStatuses[tile] = 2;
        }
      } else if (word.includes(tile)) {
        console.debug('orange');
        rowStatuses[activeRow][i] = 1;

        if (letterStatuses[tile] < 1) {
          letterStatuses[tile] = 1;
        }
      } else {
        console.debug('grey');
        rowStatuses[activeRow][i] = 0;

        if (letterStatuses[tile] < 0) {
          letterStatuses[tile] = 0;
        }
      }
      i += 1;
    }

    if (greens === 5) {
      winOverlayOpen = true;
      gameActive = false;
    } else if (activeRow == 5 && greens !== 5) {
      lossOverlayOpen = true;
      gameActive = false;
    }

    activeRow += 1;
    pos = 0;
  }

  function onkeydown(event: KeyboardEvent) {
    console.debug(`pressed the ${event.key} key`);
    const value = event.key.toUpperCase();

    if (!gameReady) {
      return;
    }

    if (value == 'ENTER') {
      if (gameActive && pos !== 5) {
        console.debug('not at last pos');
        return;
      } else if (gameActive) {
        console.debug('calculating row');
        calculateRow();
      } else if (!lossOverlayOpen && !winOverlayOpen) {
        console.debug('starting new game');
        startGame();
      } else {
        return;
      }
    } else if (value === 'BACKSPACE' && gameActive) {
      rows[activeRow][pos - 1] = '';
      if (pos === 0) {
        console.debug('already at first pos');
        return;
      }
      pos -= 1;
    } else if (gameActive) {
      if (!alphabet.includes(value) || pos === 5) {
        console.debug('invalid / no other chars allowed');
        return;
      }

      rows[activeRow][pos] = value;
      pos += 1;
    }
  }

  onMount(() => {
    startGame();
  });
</script>

{#snippet buttons()}
  <div class="flex w-full flex-wrap items-center justify-center gap-2">
    <!-- <button
      class="flex cursor-pointer items-center justify-center rounded-lg border-2 border-zinc-300 bg-zinc-200 p-1 px-2 transition-colors hover:bg-zinc-100 dark:border-zinc-600 dark:bg-zinc-700 hover:dark:bg-zinc-500"
      onclick={async () => {
        let resultStr = `Soggle ${winOverlayOpen ? activeRow : 'X'}/6 - https://soggle.restartb.xyz`;
        for (let row of rowStatuses) {
          row = row.slice(0, 5);
          let rowStr = '';

          for (const tile of row) {
            if (tile === 0) {
              rowStr += '⬜';
            } else if (tile === 1) {
              rowStr += '🟧';
            } else if (tile === 2) {
              rowStr += '🟩';
            }
          }

          if (rowStr) {
            resultStr += `\n${rowStr}`;
          }
        }

        try {
          await navigator.clipboard.writeText(resultStr);
          toast.success('Copied to clipboard');
        } catch (error) {
          console.error(error);
          toast.error('Failed to copy to clipboard, check the console for more info');
        }
      }}
    >
      Copy result to clipboard
    </button> -->
    <button
      class="flex cursor-pointer items-center justify-center rounded-lg border-2 border-zinc-300 bg-zinc-200 p-1 px-2 transition-colors hover:bg-zinc-100 dark:border-zinc-600 dark:bg-zinc-700 hover:dark:bg-zinc-500"
      onclick={() => {
        startGame();
      }}
    >
      Play again
    </button>
  </div>
{/snippet}

{#if lossOverlayOpen}
  <FullscreenOverlay
    title="Sorry..."
    Icon={Frown}
    class="text-center"
    gap={16}
    onClose={() => toast.info('To start a new game, press enter')}
    bind:overlayOpen={lossOverlayOpen}
  >
    <p>It took too many tries for you to guess <b>SOGGY.</b> Maybe try again?</p>
    <hr class="text-zinc-300 dark:text-zinc-700" />
    {@render buttons()}
  </FullscreenOverlay>
{/if}

{#if winOverlayOpen}
  <div
    class="pointer-events-none fixed -top-12.5 left-0 z-60 flex h-screen w-screen justify-center overflow-hidden"
    aria-hidden="true"
  >
    <Confetti
      x={[-5, 5]}
      y={[0, 0.1]}
      delay={[500, 2000]}
      duration={5000}
      amount={200}
      fallDistance="100vh"
      disableForReducedMotion
    />
  </div>

  <FullscreenOverlay
    title="Congratulations!"
    Icon={PartyPopper}
    class="text-center"
    gap={16}
    onClose={() => toast.info('To start a new game, press enter')}
    bind:overlayOpen={winOverlayOpen}
  >
    <p>You managed to guess <b>SOGGY</b> in <b>{activeRow} attempts!</b></p>
    <hr class="text-zinc-300 dark:text-zinc-700" />
    {@render buttons()}
  </FullscreenOverlay>
{/if}

<svelte:window {onkeydown} />
<Toaster position="bottom-center" richColors closeButton />

{#snippet block(value: string, result: number)}
  <span
    class="flex h-12 w-12 items-center justify-center rounded-lg border-2 border-zinc-200 text-center font-semibold transition-colors dark:border-zinc-800"
    class:bg-zinc-200={result === 0}
    class:dark:bg-zinc-800={result === 0}
    class:bg-orange-200={result === 1}
    class:dark:bg-orange-800={result === 1}
    class:bg-green-200={result === 2}
    class:dark:bg-green-800={result === 2}
  >
    {value}
  </span>
{/snippet}

<div
  class="flex h-full max-h-screen min-h-screen w-full flex-col items-center justify-center gap-2 overflow-auto p-4 text-center"
>
  <div class="flex items-center justify-center gap-2">
    <img src={asset('icon.webp')} class="h-10 w-10 rounded-lg" alt="Soggy Cat" />

    <h1 class="mb-2 text-4xl font-bold [@media(min-height:701px)]:mb-0">Soggle</h1>
  </div>

  <p class="mb-2 hidden [@media(min-height:701px)]:block">
    How many guesses will it take for you to guess <b>SOGGY?</b>
  </p>

  {#if gameReady}
    {#each rows as row, i}
      <div class="flex items-center justify-center gap-1">
        {#each row as tile, x}
          {@render block(tile, rowStatuses[i][x])}
        {/each}
      </div>
    {/each}

    <div class="mt-2 flex h-fit w-full max-w-xl flex-col items-center justify-center gap-2">
      <div class="flex w-full flex-nowrap items-center justify-center gap-1">
        <Key key="Q" status={letterStatuses['Q']} />
        <Key key="W" status={letterStatuses['W']} />
        <Key key="E" status={letterStatuses['E']} />
        <Key key="R" status={letterStatuses['R']} />
        <Key key="T" status={letterStatuses['T']} />
        <Key key="Y" status={letterStatuses['Y']} />
        <Key key="U" status={letterStatuses['U']} />
        <Key key="I" status={letterStatuses['I']} />
        <Key key="O" status={letterStatuses['O']} />
        <Key key="P" status={letterStatuses['P']} />
      </div>
      <div class="flex w-full flex-nowrap items-center justify-center gap-1">
        <Key key="A" status={letterStatuses['A']} />
        <Key key="S" status={letterStatuses['S']} />
        <Key key="D" status={letterStatuses['D']} />
        <Key key="F" status={letterStatuses['F']} />
        <Key key="G" status={letterStatuses['G']} />
        <Key key="H" status={letterStatuses['H']} />
        <Key key="J" status={letterStatuses['J']} />
        <Key key="K" status={letterStatuses['K']} />
        <Key key="L" status={letterStatuses['L']} />
      </div>
      <div class="flex w-full flex-nowrap items-center justify-center gap-1">
        <Key key="ENTER" status={-1} />
        <Key key="Z" status={letterStatuses['Z']} />
        <Key key="X" status={letterStatuses['X']} />
        <Key key="C" status={letterStatuses['C']} />
        <Key key="V" status={letterStatuses['V']} />
        <Key key="B" status={letterStatuses['B']} />
        <Key key="N" status={letterStatuses['N']} />
        <Key key="M" status={letterStatuses['M']} />
        <Key key="BACK" status={-1} />
      </div>
    </div>
  {:else}
    <div class="flex items-center justify-center gap-2">
      <LoaderCircle class="animate-spin" />
      <p>Loading...</p>
    </div>
  {/if}

  <footer class="font-sm mt-2 text-zinc-900/30 dark:text-zinc-100/30">
    <b>2026,</b>
    <a
      href="https://restartb.xyz"
      target="_blank"
      class="transition-colors hover:font-semibold hover:text-zinc-900 dark:hover:text-zinc-100"
    >
      Restart
    </a>
    - approved by case
  </footer>
</div>
