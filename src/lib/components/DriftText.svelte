<script lang="ts">
	import { onMount } from 'svelte';
	import gsap from 'gsap';

	let {
		text,
		class: className = '',
		manualMelt = false
	}: { text: string; class?: string; manualMelt?: boolean } = $props();
	let container: HTMLSpanElement;

	// Split text into letters
	const letters = text.split('');

	const meltLetter = (el: HTMLElement) => {
		gsap.to(el, {
			y: 'random(50, 200)',
			x: 'random(-50, 50)',
			rotation: 'random(-90, 90)',
			opacity: 0.3,
			duration: 'random(2, 4)',
			ease: 'power1.inOut'
		});
	};

	const melt = (e: MouseEvent) => {
		const target = e.target as HTMLElement;
		if (target.classList.contains('letter')) {
			meltLetter(target);
		}
	};

	$effect(() => {
		if (manualMelt && container) {
			const elements = container.querySelectorAll('.letter');
			elements.forEach((el) => meltLetter(el as HTMLElement));
		}
	});
</script>

<span bind:this={container} class="inline-block {className}" onmouseover={melt}>
	{#each letters as letter}
		<span class="letter inline-block whitespace-pre transition-transform duration-1000">
			{letter}
		</span>
	{/each}
</span>

<style>
	.letter {
		display: inline-block;
	}
</style>
