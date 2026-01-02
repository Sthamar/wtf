<script lang="ts">
	import { onMount, type Snippet } from 'svelte';
	import gsap from 'gsap';

	let { children, scrollChaos = true }: { children: Snippet; scrollChaos?: boolean } = $props();
	let container: HTMLDivElement;

	onMount(() => {
		if (!scrollChaos) return;

		// Direct scroll-to-chaos mapping
		const handleScroll = () => {
			const scrollY = window.scrollY;
			const rotation = scrollY / 10;
			const scale = Math.max(0.3, 1 - scrollY / 5000);
			const blur = Math.min(10, scrollY / 500);

			// Keep rotation centered on the viewport
			const viewportCenter = scrollY + window.innerHeight / 2;

			gsap.to(container, {
				rotation: rotation,
				scale: scale,
				transformOrigin: `50% ${viewportCenter}px`,
				filter: `blur(${blur}px) contrast(${100 + scrollY / 10}%)`,
				duration: 0.8,
				ease: 'power2.out'
			});
		};

		window.addEventListener('scroll', handleScroll);

		// Constant "breathing" glitch
		gsap.to(container, {
			skewX: 1,
			skewY: 0.5,
			duration: 3,
			repeat: -1,
			yoyo: true,
			ease: 'sine.inOut'
		});

		return () => window.removeEventListener('scroll', handleScroll);
	});

	export const applyChaos = (level: number) => {
		gsap.to(container, {
			scale: Math.max(0.2, 1 - level * 0.05),
			duration: 1.5,
			ease: 'elastic.out(1, 0.3)'
		});
	};

	export const triggerFinalChaos = () => {
		const viewportCenter = window.scrollY + window.innerHeight / 2;

		gsap.to(container, {
			x: 'random(-50, 50)',
			y: 'random(-50, 50)',
			rotation: 'random(-20, 20)',
			scale: 0.5,
			transformOrigin: `50% ${viewportCenter}px`,
			repeat: 20,
			yoyo: true,
			duration: 0.03,
			onComplete: () => {
				gsap.to(container, {
					rotation: 360,
					scale: 0.2,
					x: 0,
					y: 0,
					duration: 3,
					ease: 'power4.inOut'
				});
			}
		});
	};
</script>

<div
	bind:this={container}
	class="relative flex flex-col items-center justify-start min-h-screen px-4 will-change-transform"
>
	{@render children()}
</div>
