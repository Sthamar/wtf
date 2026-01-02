<script lang="ts">
	import { onMount } from 'svelte';
	import gsap from 'gsap';

	// Random types of "debris"
	const types = ['card', 'btn', 'profile', 'alert', 'progress'];
	const labels = [
		'User Data',
		'Security Alert',
		'Uploading...',
		'Peace.exe',
		'System Error',
		'Nature.zip',
		'Calmness Protocol',
		'Infinity'
	];

	let debrisList = $state<{ id: number; type: string; x: number; y: number; label: string }[]>([]);
	let counter = 0;
	const MAX_DEBRIS = 15;

	export const spawn = () => {
		if (debrisList.length >= MAX_DEBRIS) {
			// Remove the oldest non-consumed one to make room
			debrisList = debrisList.slice(1);
		}

		const id = counter++;
		const type = types[Math.floor(Math.random() * types.length)];
		const label = labels[Math.floor(Math.random() * labels.length)];
		const x = Math.random() * 90 + 5;
		const y = Math.random() * 90 + 5;

		debrisList = [...debrisList, { id, type, x, y, label }];
	};

	// Helper to remove consumed items from the state
	export const remove = (id: number) => {
		debrisList = debrisList.filter((item) => item.id !== id);
	};
</script>

<div class="fixed inset-0 pointer-events-none z-[500]">
	{#each debrisList as item (item.id)}
		<div
			class="consumable absolute p-3 bg-white/5 backdrop-blur-md border border-white/10 rounded-lg shadow-2xl transition-all duration-1000 overflow-hidden"
			style="left: {item.x}%; top: {item.y}%; min-width: 120px;"
			data-type={item.type}
			data-id={item.id}
		>
			{#if item.type === 'card'}
				<div class="flex flex-col gap-2">
					<div class="h-4 w-4 bg-primary/40 rounded-full"></div>
					<div class="h-2 w-full bg-primary/20 rounded"></div>
					<div class="h-2 w-2/3 bg-primary/10 rounded"></div>
				</div>
			{:else if item.type === 'profile'}
				<div class="flex items-center gap-3">
					<div class="w-8 h-8 bg-gradient-to-br from-primary/40 to-primary/10 rounded-full"></div>
					<div class="flex flex-col gap-1">
						<div class="h-2 w-12 bg-primary/30 rounded"></div>
						<div class="h-1 w-8 bg-primary/10 rounded"></div>
					</div>
				</div>
			{:else if item.type === 'alert'}
				<div class="flex items-center gap-2 text-warning">
					<div class="w-1 h-4 bg-warning rounded-full"></div>
					<span class="text-[10px] font-bold uppercase tracking-tighter">{item.label}</span>
				</div>
			{:else if item.type === 'progress'}
				<div class="flex flex-col gap-1">
					<span class="text-[8px] opacity-40">{item.label}</span>
					<div class="h-1.5 w-full bg-primary/5 rounded-full overflow-hidden">
						<div
							class="h-full bg-primary/30 animate-pulse"
							style="width: {Math.random() * 100}%"
						></div>
					</div>
				</div>
			{:else}
				<button class="btn btn-xs btn-ghost border border-white/20 text-[10px] w-full">
					{item.label}
				</button>
			{/if}
		</div>
	{/each}
</div>
