<script lang="ts">
	import ChaosContainer from '$lib/components/ChaosContainer.svelte';
	import NatureBlobs from '$lib/components/NatureBlobs.svelte';
	import DriftText from '$lib/components/DriftText.svelte';
	import gsap from 'gsap';
	import { onMount } from 'svelte';

	let title: HTMLElement;
	let moveSpeed = $state(0);
	let isMelting = $derived(moveSpeed > 80);

	const createGhost = () => {
		const ghost = document.createElement('div');
		ghost.innerText = 'HELP';
		ghost.className =
			'fixed text-primary font-black pointer-events-none z-[1000] select-none uppercase italic';
		ghost.style.left = `${Math.random() * 100}%`;
		ghost.style.top = `${Math.random() * 100}%`;
		ghost.style.fontSize = `${Math.random() * 5 + 2}rem`;
		document.body.appendChild(ghost);

		gsap.to(ghost, {
			opacity: 0,
			scale: 2,
			rotation: 'random(-90, 90)',
			duration: 1.2,
			ease: 'power4.in',
			onComplete: () => ghost.remove()
		});
	};

	onMount(() => {
		// Start persistent popping
		const timer = setInterval(createGhost, 400);

		// Also add random burst on scroll
		const burst = () => {
			for (let i = 0; i < 3; i++) createGhost();
		};
		window.addEventListener('scroll', burst);

		return () => {
			clearInterval(timer);
			window.removeEventListener('scroll', burst);
		};
	});
</script>

<ChaosContainer>
	<NatureBlobs />
	<div
		class="text-center h-screen flex flex-col items-center justify-center bg-black/60 px-4 overflow-hidden"
	>
		<h1
			bind:this={title}
			class="text-6xl sm:text-8xl md:text-[14rem] font-black text-primary transition-all duration-75 select-none uppercase italic tracking-tighter break-all"
		>
			<DriftText text="Silence" manualMelt={isMelting} />
		</h1>
		<p
			class="mt-8 text-base md:text-2xl text-primary font-bold uppercase tracking-widest animate-pulse text-center"
		>
			The static is getting louder.
		</p>
	</div>
</ChaosContainer>
