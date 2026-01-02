<script lang="ts">
	import WhiteHole from '$lib/components/WhiteHole.svelte';
	import gsap from 'gsap';
	import { onMount } from 'svelte';

	let container: HTMLDivElement;

	onMount(() => {
		gsap.to(container, {
			backgroundColor: '#020617',
			duration: 0.1,
			repeat: -1,
			yoyo: true,
			ease: 'none'
		});
	});
</script>

<div
	bind:this={container}
	class="min-h-screen flex flex-col items-center justify-center overflow-hidden cursor-none bg-black"
>
	<div class="fixed inset-0 bg-black opacity-90"></div>

	<div class="absolute inset-0 z-0 pointer-events-none opacity-20 invert grayscale">
		<WhiteHole active={true} />
	</div>

	<div class="relative z-10 text-center px-4 w-full">
		<h1
			class="text-primary font-black italic text-4xl sm:text-6xl md:text-9xl mb-4 select-none tracking-tighter scale-125 md:scale-150 animate-pulse uppercase leading-none break-words"
		>
			THE SCREAMING STATIC
		</h1>
		<p
			class="text-primary/70 font-black text-lg sm:text-2xl md:text-4xl mb-12 tracking-widest animate-bounce px-4"
		>
			THE VOICES ARE JUST FEEDBACK. THE VOICES ARE JUST NOISE.
		</p>
		<a
			href="/"
			class="btn btn-secondary md:btn-lg rounded-none font-black tracking-widest hover:bg-primary transition-all duration-75 border-none shadow-[5px_5px_0px_#8b0000] md:shadow-[20px_20px_0px_#8b0000]"
		>
			SHUT IT DOWN
		</a>
	</div>
</div>
