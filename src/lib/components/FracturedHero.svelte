<script lang="ts">
	import { onMount } from 'svelte';
	import gsap from 'gsap';

	let { isShattered, sarcasticMessage }: { isShattered: boolean; sarcasticMessage: string } =
		$props();

	let heroText: HTMLElement;
	let subText: HTMLElement;

	onMount(() => {
		gsap.fromTo(
			[heroText, subText],
			{ opacity: 0, y: 30 },
			{ opacity: 1, y: 0, duration: 2, stagger: 0.5, ease: 'power2.out' }
		);
	});
</script>

<div class="text-center max-w-2xl mt-[-30vh] md:mt-[-50vh] relative z-20 px-4">
	<h1
		bind:this={heroText}
		class="text-5xl md:text-8xl font-black text-primary mb-6 tracking-tighter drop-shadow-2xl transition-all duration-1000 uppercase italic leading-none"
		class:opacity-30={isShattered}
		class:blur-xl={isShattered}
	>
		{isShattered ? 'TOTAL DISSOCIATION' : 'THE FRACTURED REALITY'}
	</h1>

	<p
		bind:this={subText}
		class="text-lg md:text-2xl text-base-content/60 mb-12 leading-tight font-light transition-all duration-1000 max-w-xl mx-auto italic"
		class:line-through={isShattered}
		class:opacity-20={isShattered}
	>
		{isShattered
			? sarcasticMessage
			: 'There is a weight in the silence that cannot be ignored. Every thought is a splinter, every memory a ghost. You are not alone in the static.'}
	</p>

	{#if !isShattered}
		<div class="flex justify-center gap-2 opacity-30 animate-pulse">
			<span class="w-2 h-2 rounded-full bg-accent"></span>
			<span class="w-2 h-2 rounded-full bg-accent"></span>
			<span class="w-2 h-2 rounded-full bg-accent"></span>
		</div>
	{/if}
</div>
