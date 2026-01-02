<script lang="ts">
	import { onMount } from 'svelte';
	import gsap from 'gsap';

	let navElement: HTMLElement;
	let links = $state([
		{ name: 'VOIDED', href: '/silence' },
		{ name: 'PARALYSIS', href: '/stillness' },
		{ name: 'STATIC', href: '/void' }
	]);

	const avoidMouse = (e: MouseEvent) => {
		// Avoid mouse by moving slightly, keeping center alignment via xPercent
		gsap.to(navElement, {
			y: Math.random() * 20 - 10,
			x: Math.random() * 40 - 20,
			xPercent: -50,
			rotation: 'random(-5, 5)',
			duration: 0.05
		});

		// Occasionally swap link names or glitch scale
		if (Math.random() > 0.9) {
			if (Math.random() > 0.5) {
				const i = Math.floor(Math.random() * links.length);
				const j = Math.floor(Math.random() * links.length);
				const temp = links[i].name;
				links[i].name = links[j].name;
				links[j].name = temp;
			} else {
				gsap.to(navElement, {
					scale: 1.2,
					color: '#8b0000',
					duration: 0.05,
					yoyo: true,
					repeat: 1
				});
			}
		}
	};

	const resetNav = () => {
		gsap.to(navElement, { x: 0, y: 0, xPercent: -50, duration: 0.5 });
	};
</script>

<nav
	bind:this={navElement}
	onmousemove={avoidMouse}
	onmouseleave={resetNav}
	class="fixed top-6 left-1/2 -translate-x-1/2 z-[100] bg-black border border-primary/40 px-8 py-3 rounded-none flex gap-8 shadow-[10px_10px_0px_#8b0000]"
>
	<a
		href="/"
		class="font-black italic text-primary hover:text-secondary transition-colors uppercase tracking-tighter"
		>DYSPHORIA</a
	>
	<div class="h-6 w-[1px] bg-primary/40"></div>
	{#each links as link}
		<a
			href={link.href}
			class="text-xs font-black uppercase tracking-widest text-primary/60 hover:text-primary transition-colors duration-75"
		>
			{link.name}
		</a>
	{/each}
</nav>
