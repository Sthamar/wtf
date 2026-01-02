<script lang="ts">
	import { onMount, tick } from 'svelte';
	import gsap from 'gsap';
	import DebrisSpawner from './DebrisSpawner.svelte';

	let { active = false }: { active: boolean } = $props();
	let hole: HTMLDivElement;
	let canvas: HTMLDivElement;
	let spawner: any;

	let stopped = false;

	const emitElement = (el: HTMLElement) => {
		if (!el || el.dataset.emitted === 'true' || stopped) return;

		el.dataset.emitted = 'true';

		// Start at center
		gsap.set(el, {
			x: window.innerWidth / 2 - (el.offsetWidth || 100) / 2,
			y: window.innerHeight / 2 - (el.offsetHeight || 50) / 2,
			scale: 0,
			opacity: 1,
			rotation: 0
		});

		// Fly outwards
		const angle = Math.random() * Math.PI * 2;
		const distance = Math.max(window.innerWidth, window.innerHeight);
		const tx = Math.cos(angle) * distance;
		const ty = Math.sin(angle) * distance;

		gsap.to(el, {
			x: `+=${tx}`,
			y: `+=${ty}`,
			rotation: 'random(360, 720)',
			scale: 'random(1, 2)',
			duration: 'random(2, 4)',
			ease: 'power1.out',
			onComplete: () => {
				el.remove();
			}
		});
	};

	const startEmission = async () => {
		if (!active) return;

		const loop = async () => {
			if (!active || stopped) return;

			const currentDebris = document.querySelectorAll('.consumable').length;

			// Limit concurrent emissions for perf
			if (currentDebris < 10) {
				spawner?.spawn();
				await tick();

				const targets = document.querySelectorAll('.consumable:not([data-emitted="true"])');
				if (targets.length > 0) {
					const next = targets[targets.length - 1] as HTMLElement;
					emitElement(next);
				}
			}

			// Slower loop
			setTimeout(loop, Math.random() * 800 + 400);
		};

		loop();
	};

	$effect(() => {
		if (active) {
			startEmission();
		}
	});

	onMount(() => {
		gsap.to(canvas, {
			rotation: -360,
			duration: 5,
			repeat: -1,
			ease: 'none'
		});
		return () => {
			stopped = true;
		};
	});
</script>

<DebrisSpawner bind:this={spawner} />

<div
	class="fixed top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 pointer-events-none z-[1000] flex items-center justify-center transform scale-150"
>
	<div bind:this={hole} class="relative w-32 h-32">
		<!-- Visual White Hole Core -->
		<div
			class="absolute inset-0 bg-white rounded-full shadow-[0_0_100px_50px_rgba(255,255,255,0.9)] z-20"
		></div>

		<!-- Swirling Glow -->
		<div
			bind:this={canvas}
			class="absolute inset-[-60px] border-8 border-double border-white/50 rounded-full blur-md"
		></div>
		<div
			class="absolute inset-[-30px] bg-gradient-to-tr from-yellow-200 via-white to-cyan-200 rounded-full animate-pulse opacity-50"
		></div>
	</div>
</div>
