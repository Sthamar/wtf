<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';
	import '../app.css';
	import Navbar from '$lib/components/Navbar.svelte';
	import CursorBetrayal from '$lib/components/CursorBetrayal.svelte';
	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div data-theme="dysphoria" class="min-h-screen bg-base-100 transition-colors duration-1000">
	<CursorBetrayal />
	<Navbar />
	{@render children()}
</div>
