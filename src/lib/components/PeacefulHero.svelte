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

<div class="text-center max-w-2xl mt-[-50vh]">
	<h1
		bind:this={heroText}
		class="text-7xl font-serif text-primary mb-6 tracking-tight drop-shadow-sm transition-all duration-1000"
		class:opacity-50={isShattered}
		class:blur-sm={isShattered}
	>
		{isShattered ? 'Complete System Failure' : 'Embrace the Wild'}
	</h1>

	<p
		bind:this={subText}
		class="text-2xl text-base-content mb-12 leading-relaxed font-medium transition-all duration-1000"
		class:line-through={isShattered}
	>
		{isShattered
			? sarcasticMessage
			: 'Nature is perfectly balanced. Sit back, relax, and let the harmony wash over you.'}
	</p>
</div>
