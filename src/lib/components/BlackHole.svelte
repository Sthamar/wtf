<script lang="ts">
	import { onMount, tick } from 'svelte';
	import gsap from 'gsap';
	import DebrisSpawner from './DebrisSpawner.svelte';

	let { active = false }: { active: boolean } = $props();
	let hole: HTMLDivElement;
	let canvas: HTMLDivElement;
	let spawner: any;

	const consumeElement = (el: HTMLElement) => {
		if (!el || el.dataset.consumed === 'true' || el === hole || el.contains(hole)) return;

		el.dataset.consumed = 'true';
		const holeRect = hole.getBoundingClientRect();
		const elRect = el.getBoundingClientRect();

		// Target center of hole relative to viewport
		const dx = holeRect.left + holeRect.width / 2 - (elRect.left + elRect.width / 2);
		const dy = holeRect.top + holeRect.height / 2 - (elRect.top + elRect.height / 2);

		gsap.to(el, {
			x: `+=${dx}`,
			y: `+=${dy}`,
			rotation: 'random(360, 1080)',
			scale: 0.1,
			opacity: 0,
			duration: 1.2,
			ease: 'power2.in',
			onComplete: () => {
				const id = Number(el.dataset.id);
				if (!isNaN(id)) spawner?.remove(id);
				el.remove();
			}
		});
	};

	const startSuction = async () => {
		if (!active) return;

		const loop = async () => {
			if (!active) return;

			// Limit concurrent debris elements
			const currentDebris = document.querySelectorAll('.consumable').length;

			// Spawn fresh trash less aggressively
			if (currentDebris < 10 && Math.random() > 0.5) {
				spawner?.spawn();
				await tick();
			}

			// ONLY target debris (the dummy components)
			const targets = document.querySelectorAll('.consumable:not([data-consumed="true"])');

			if (targets.length > 0) {
				const next = targets[Math.floor(Math.random() * targets.length)] as HTMLElement;
				consumeElement(next);
			}

			// Slower loop for better performance
			setTimeout(loop, Math.random() * 800 + 400);
		};

		loop();
	};

	$effect(() => {
		if (active) {
			startSuction();
			gsap.to(hole, {
				scale: 1,
				opacity: 1,
				duration: 2,
				ease: 'elastic.out(1, 0.3)'
			});
		}
	});

	onMount(() => {
		gsap.to(canvas, {
			rotation: 360,
			duration: 10,
			repeat: -1,
			ease: 'none'
		});
	});
</script>

<DebrisSpawner bind:this={spawner} />

<div
	class="fixed top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 pointer-events-none z-[1000] flex items-center justify-center"
	style="transform: translate(-50%, -50%) scale({active ? 1 : 0}); opacity: {active
		? 1
		: 0}; transition: all 1s ease;"
>
	<div bind:this={hole} class="relative w-64 h-64">
		<div
			class="absolute inset-0 bg-black rounded-full shadow-[0_0_80px_40px_rgba(0,0,0,0.8)] z-20"
		></div>
		<div
			bind:this={canvas}
			class="absolute inset-[-40px] border-4 border-dashed border-primary/20 rounded-full animate-spin-slow scale-150 blur-sm"
		></div>
		<div
			class="absolute inset-[-20px] border-2 border-primary/40 rounded-full animate-pulse scale-110"
		></div>
		<div
			class="absolute inset-0 bg-gradient-to-tr from-primary/20 to-transparent rounded-full mix-blend-overlay"
		></div>
	</div>
</div>

<style>
	@keyframes spin-slow {
		from {
			transform: rotate(0deg);
		}
		to {
			transform: rotate(360deg);
		}
	}
	.animate-spin-slow {
		animation: spin-slow 15s linear infinite;
	}
</style>
