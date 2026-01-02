<script lang="ts">
	import ChaosContainer from '$lib/components/ChaosContainer.svelte';
	import NatureBlobs from '$lib/components/NatureBlobs.svelte';
	import DriftText from '$lib/components/DriftText.svelte';
	import gsap from 'gsap';
	import { onMount } from 'svelte';

	let moveSpeed = $state(0);
	let circle: HTMLDivElement;
	let isMelting = $derived(moveSpeed > 80);

	onMount(() => {
		let lastX = 0;
		let lastY = 0;

		const track = (e: MouseEvent) => {
			moveSpeed = Math.abs(e.clientX - lastX) + Math.abs(e.clientY - lastY);
			lastX = e.clientX;
			lastY = e.clientY;

			// Move the circle ONLY when the speed is low
			if (moveSpeed < 5) {
				gsap.to(circle, {
					x: 'random(-500, 500)',
					y: 'random(-300, 300)',
					// backgroundColor: `hsl(${Math.random() * 360}, 70%, 50%)`,
					duration: 3,
					ease: 'none'
				});
			}
		};

		window.addEventListener('mousemove', track);

		// Constant crazy shake with speed multiplier
		let shakeTween = gsap.to(circle, {
			x: () => (Math.random() - 0.5) * (20 + moveSpeed * 0.5),
			y: () => (Math.random() - 0.5) * (20 + moveSpeed * 0.5),
			rotation: () => (Math.random() - 0.5) * (10 + moveSpeed * 0.2),
			duration: 0.05,
			repeat: -1,
			yoyo: true,
			ease: 'none',
			modifiers: {
				x: (val) => val, // Force update
				y: (val) => val
			}
		});

		return () => {
			window.removeEventListener('mousemove', track);
			shakeTween.kill();
		};
	});
</script>

<ChaosContainer scrollChaos={false}>
	<NatureBlobs />
	<div class="text-center h-screen flex flex-col items-center justify-center overflow-hidden">
		<h1
			class="text-6xl md:text-9xl font-black text-primary mb-4 transition-all uppercase italic"
			style="filter: blur({20 + moveSpeed / 5}px)"
		>
			<DriftText text="PARALYSIS" manualMelt={isMelting} />
		</h1>
		<p class="text-lg md:text-2xl text-primary/40 italic mb-12 font-light px-4">
			<DriftText text="The weight of existence is too heavy to move." manualMelt={isMelting} />
		</p>

		<div
			bind:this={circle}
			class="w-64 h-64 md:w-80 md:h-80 border-[10px] md:border-[20px] border-primary/20 rounded-none flex items-center justify-center relative bg-black/40"
		>
			<span
				class="text-primary font-black text-2xl md:text-4xl uppercase tracking-[0.3em] md:tracking-[0.5em]"
			>
				{moveSpeed > 80 ? 'CRACK' : 'LOCKED'}
			</span>
		</div>
	</div>
</ChaosContainer>
