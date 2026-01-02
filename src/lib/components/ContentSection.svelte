<script lang="ts">
	import { onMount } from 'svelte';
	import gsap from 'gsap';
	import DriftText from './DriftText.svelte';

	let {
		title,
		text,
		imageSide = 'right'
	}: { title: string; text: string; imageSide?: 'left' | 'right' } = $props();
	let section: HTMLElement;

	onMount(() => {
		gsap.from(section, {
			scrollTrigger: {
				trigger: section,
				start: 'top 80%'
			},
			opacity: 0,
			y: 50,
			duration: 1,
			ease: 'power2.out'
		});
	});

	const floatOff = () => {
		if (Math.random() > 0.8) {
			gsap.to(section, {
				y: -100,
				rotation: 5,
				duration: 5,
				ease: 'sine.inOut',
				yoyo: true,
				repeat: 1
			});
		}
	};
</script>

<section
	bind:this={section}
	onmouseenter={floatOff}
	class="w-full max-w-6xl mx-auto py-12 px-4 md:py-24 md:px-8 flex flex-col md:flex-row items-center gap-8 md:gap-16"
	class:md:flex-row-reverse={imageSide === 'left'}
>
	<div class="flex-1">
		<h2 class="text-5xl font-serif text-primary mb-6">
			<DriftText text={title} />
		</h2>
		<p class="text-xl text-base-content/80 leading-relaxed font-light">
			<DriftText {text} />
		</p>
	</div>
	<div
		class="flex-1 aspect-square bg-primary/10 rounded-[3rem] overflow-hidden flex items-center justify-center relative group"
	>
		<div
			class="absolute inset-0 bg-primary/5 transition-transform duration-700 group-hover:scale-110"
		></div>
		<span class="text-primary/20 font-serif italic text-2xl">Visual Calm</span>
	</div>
</section>
