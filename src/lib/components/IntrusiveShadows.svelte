<script lang="ts">
	import { onMount } from 'svelte';
	import gsap from 'gsap';

	let shadows: HTMLDivElement[] = [];

	onMount(() => {
		shadows.forEach((shadow, i) => {
			if (!shadow) return;

			// Constant rhythmic pulse - oppressive and slow
			gsap.to(shadow, {
				scale: 'random(0.8, 2.5)',
				opacity: 'random(0.05, 0.25)',
				duration: 'random(4, 10)',
				repeat: -1,
				yoyo: true,
				ease: 'sine.inOut',
				delay: Math.random() * 2
			});

			// Random rapid jitter / intrusive flicker
			const jitter = () => {
				gsap.to(shadow, {
					x: (Math.random() - 0.5) * 60,
					y: (Math.random() - 0.5) * 60,
					scale: 1.1,
					opacity: 0.4,
					duration: 0.05,
					yoyo: true,
					repeat: 3,
					ease: 'none',
					onComplete: () => {
						setTimeout(jitter, Math.random() * 6000 + 2000);
					}
				});
			};

			setTimeout(jitter, Math.random() * 4000);
		});
	});
</script>

<div class="fixed inset-0 overflow-hidden pointer-events-none z-[-1] bg-black/20">
	{#each Array(12) as _, i}
		<div
			bind:this={shadows[i]}
			class="absolute rounded-full opacity-10 blur-[80px]"
			class:bg-neutral={i % 3 === 0}
			class:bg-secondary={i % 3 === 1}
			class:bg-primary={i % 3 === 2}
			style="
				width: {400 + Math.random() * 500}px; 
				height: {400 + Math.random() * 500}px; 
				top: {Math.random() * 100}%; 
				left: {Math.random() * 100}%;
			"
		></div>
	{/each}
</div>
