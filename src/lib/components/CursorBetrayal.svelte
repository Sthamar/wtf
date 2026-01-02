<script lang="ts">
	import { onMount } from 'svelte';
	import gsap from 'gsap';

	let cursorDot: HTMLDivElement;
	let cursorCircle: HTMLDivElement;

	onMount(() => {
		const moveCursor = (e: MouseEvent) => {
			// The dot follows with significant lag and random overshoot
			gsap.to(cursorDot, {
				x: e.clientX + (Math.random() * 40 - 20),
				y: e.clientY + (Math.random() * 40 - 20),
				duration: 0.8,
				ease: 'power2.out'
			});

			// The circle follows even slower and with a "drunken" sway
			gsap.to(cursorCircle, {
				x: e.clientX,
				y: e.clientY,
				duration: 1.5,
				ease: 'elastic.out(1, 0.3)'
			});
		};

		window.addEventListener('mousemove', moveCursor);
		return () => window.removeEventListener('mousemove', moveCursor);
	});
</script>

<div
	bind:this={cursorDot}
	class="fixed top-0 left-0 w-3 h-3 bg-primary rounded-full pointer-events-none z-[9999] mix-blend-difference"
></div>
<div
	bind:this={cursorCircle}
	class="fixed top-0 left-0 w-10 h-10 border border-primary rounded-full pointer-events-none z-[9999] -ml-5 -mt-5 mix-blend-difference"
></div>

<style>
	:global(body) {
		cursor: none; /* Hide real cursor to sell the betrayal */
	}
</style>
