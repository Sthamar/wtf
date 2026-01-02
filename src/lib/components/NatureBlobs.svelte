<script lang="ts">
	import { onMount } from 'svelte';
	import gsap from 'gsap';

	let floatingCircles: HTMLDivElement[] = [];

	onMount(() => {
		floatingCircles.forEach((circle, i) => {
			if (!circle) return;
			gsap.to(circle, {
				x: 'random(-100, 100)',
				y: 'random(-100, 100)',
				duration: 'random(15, 25)',
				repeat: -1,
				yoyo: true,
				ease: 'sine.inOut'
			});
		});
	});
</script>

{#each Array(6) as _, i}
	<div
		bind:this={floatingCircles[i]}
		class="absolute rounded-full opacity-30 blur-3xl pointer-events-none"
		class:bg-primary={i % 2 === 0}
		class:bg-secondary={i % 2 !== 0}
		style="
      width: {300 + i * 50}px; 
      height: {300 + i * 50}px; 
      top: {10 + i * 15}%; 
      left: {5 + i * 20}%;
      z-index: -1;
    "
	></div>
{/each}
