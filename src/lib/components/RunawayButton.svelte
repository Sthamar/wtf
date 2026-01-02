<script lang="ts">
	import { onMount } from 'svelte';
	import gsap from 'gsap';

	let {
		onShatter,
		onChaosLevel
	}: { onShatter: () => void; onChaosLevel: (level: number) => void } = $props();

	let zenButton: HTMLButtonElement | undefined = $state();
	let shards: HTMLDivElement[] = $state([]);
	let isShattered = $state(false);
	let chaosLevel = 0;

	onMount(() => {
		if (zenButton) {
			gsap.to(zenButton, {
				scale: 1.05,
				duration: 2,
				repeat: -1,
				yoyo: true,
				ease: 'sine.inOut'
			});
		}
	});

	const runaway = () => {
		if (isShattered || !zenButton) return;
		const randomX = (Math.random() - 0.5) * 80;
		const randomY = (Math.random() - 0.5) * 60;

		gsap.to(zenButton, {
			xPercent: randomX * 10,
			yPercent: randomY * 10,
			duration: 0.1,
			ease: 'power4.out'
		});

		chaosLevel++;
		onChaosLevel(chaosLevel);
	};

	const breakButton = () => {
		if (isShattered) return;
		isShattered = true;
		onShatter();

		shards.forEach((shard, i) => {
			if (!shard) return;
			const angle = (i / 12) * Math.PI * 2;
			const distance = 200 + Math.random() * 300;
			const x = Math.cos(angle) * distance;
			const y = Math.sin(angle) * distance + 500;

			gsap.to(shard, {
				x: x,
				y: y,
				rotation: 'random(-720, 720)',
				duration: 1.5,
				ease: 'power2.out',
				opacity: 0,
				delay: Math.random() * 0.1
			});
		});
	};
</script>

<div class="flex flex-col items-center gap-4 relative h-32 w-full justify-center">
	{#if !isShattered}
		<button
			bind:this={zenButton}
			onmouseenter={runaway}
			onclick={breakButton}
			class="zen-btn px-8 py-4 md:px-16 md:py-6 border-2 border-primary text-primary font-black uppercase tracking-[0.3em] text-lg md:text-xl bg-transparent hover:bg-primary/5 transition-all duration-300 relative z-50 overflow-hidden whitespace-nowrap"
		>
			FACE THE ABYSS
		</button>
	{:else}
		<div class="absolute inset-0 flex items-center justify-center pointer-events-none">
			{#each Array(12) as _, i}
				<div
					bind:this={shards[i]}
					class="absolute w-8 h-8 bg-primary rounded-sm"
					style="clip-path: polygon({Math.random() * 100}% {Math.random() * 100}%, {Math.random() *
						100}% {Math.random() * 100}%, {Math.random() * 100}% {Math.random() * 100}%);"
				></div>
			{/each}
		</div>

		<div class="mt-20 flex flex-col items-center gap-6 animate-pulse">
			<span class="text-error font-mono text-xl font-bold uppercase">
				[ ERROR: COMPONENT_EXPLODED ]
			</span>
			<button
				onclick={() => window.location.reload()}
				class="btn btn-outline btn-sm rounded-none border-dashed opacity-70 hover:opacity-100"
			>
				Emergency Reset
			</button>
		</div>
	{/if}
</div>

<style>
	.shadow-soft {
		box-shadow: 0 20px 40px -15px rgba(45, 106, 79, 0.2);
	}
</style>
