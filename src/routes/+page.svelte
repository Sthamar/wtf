<script lang="ts">
	import gsap from 'gsap';
	import ChaosContainer from '$lib/components/ChaosContainer.svelte';
	import IntrusiveShadows from '$lib/components/IntrusiveShadows.svelte';
	import FracturedHero from '$lib/components/FracturedHero.svelte';

	import RunawayButton from '$lib/components/RunawayButton.svelte';
	import ContentSection from '$lib/components/ContentSection.svelte';
	import BlackHole from '$lib/components/BlackHole.svelte';

	let container_ref: any;
	let isShattered = $state(false);
	let hasBlackHole = $state(false);
	let sarcasticMessage = $state('');

	const messages = [
		'Cognitive dissonance intensifying.',
		'Wait, what was I thinking?',
		'A short circuit in the logic gates.',
		'The monologue has been interrupted.',
		'Congratulations, you broke my concentration.'
	];

	function handleShatter() {
		isShattered = true;
		sarcasticMessage = messages[Math.floor(Math.random() * messages.length)];
		container_ref?.triggerFinalChaos();
		gsap.to('body', { backgroundColor: '#eef2ff', duration: 2 });

		setTimeout(() => {
			hasBlackHole = true;
		}, 3000);
	}

	function handleChaosLevel(level: number) {
		if (level > 5) {
			container_ref?.applyChaos(level);
		}
	}
</script>

<ChaosContainer bind:this={container_ref}>
	<IntrusiveShadows />
	<BlackHole active={hasBlackHole} />

	<div class="min-h-screen flex flex-col items-center justify-center pt-24">
		<FracturedHero {isShattered} {sarcasticMessage} />

		<RunawayButton onShatter={handleShatter} onChaosLevel={handleChaosLevel} />

		{#if !isShattered}
			<span class="text-xs uppercase tracking-[0.3em] text-primary/60 mt-12 font-bold">
				Pure Consciousness Streaming
			</span>
		{/if}
	</div>

	<ContentSection
		title="The Weight of the Fog"
		text="It starts as a mist, then turns into lead. The world becomes a grayscale memory where every limb feels heavier than the last. You aren't just tired; you are being swallowed by the gravity of your own exhaustion."
	/>

	<ContentSection
		title="Paranoia's Whisper"
		imageSide="left"
		text="The walls have ears, but the floor has teeth. Every shadow is a witness, every silence is an accusation. You look over your shoulder, only to find that the thing you're running from is already inside your head."
	/>

	<ContentSection
		title="Dissociative Static"
		text="You are watching your life through a broken television screen. The colors are wrong, the sound is lagging, and you aren't sure if the person in the mirror is a friend or a stranger. Everything is real, but nothing is true."
	/>

	<ContentSection
		title="The Infinite Spiral"
		imageSide="left"
		text="One thought leads to another, which leads back to the first, but sharper this time. A loop of logic that has no exit, a merry-go-round that only goes faster until the centrifugal force tears the identity apart."
	/>

	<footer class="py-24 text-center opacity-20 hover:opacity-100 transition-opacity duration-1000">
		<p class="text-primary/40 text-4xl font-serif italic mb-8">There is no exit from the void.</p>
		<div class="w-1 h-64 bg-gradient-to-b from-primary/20 to-transparent mx-auto"></div>
	</footer>
</ChaosContainer>

<style>
	:global(body) {
		font-family: 'Outfit', 'Inter', system-ui, sans-serif;
		background-color: #f8fafc;
		overflow-x: hidden;
	}
</style>
