<script lang="ts">
	import type { MusicEntry } from '#lib';
	import type { Action } from 'svelte/action';

	interface Props {
		entry: MusicEntry;
		initialLoaded: boolean;
	}

	const { entry, initialLoaded = false }: Props = $props();
	// svelte-ignore state_referenced_locally
	let placeholder = $state(!initialLoaded);
	let refState = $state({ didObserve: false, at: 0 });

	const embedHeight = $derived.by(() => {
		if (entry.example.includes('apple')) {
			return '500px';
		} else if (entry.example.includes('soundcloud')) {
			return '500px';
		}
		return '120px'; // default
	});

	const lazy: Action<HTMLDivElement> = (el) => {
		let timeouts: ReturnType<typeof setTimeout>[] = [];
		const io = new IntersectionObserver(
			(ents) => {
				for (const ent of ents) {
					if (ent.target !== el) continue;

					refState.didObserve = ent.isIntersecting;
					refState.at = Date.now();
					const timeout = setTimeout(() => {
						timeouts = timeouts.filter((t) => t !== timeout);
						if (refState.at < 1000) return;
						placeholder = placeholder && !refState.didObserve;
					}, 1125);
					timeouts.push(timeout);
				}
			},
			{ threshold: [0] }
		);
		io.observe(el);
		return {
			destroy: () => {
				for (const timeout of timeouts) {
					clearTimeout(timeout);
				}
				io.disconnect();
			}
		};
	};
</script>

{#snippet loader(loading: boolean)}
	<div role="status" class="absolute top-0 right-0 bottom-0 left-0" class:animate-pulse={loading}>
		<div
			class="m-4 inline-flex w-max flex-col items-center justify-center rounded-2xl bg-neutral-700 p-4 font-bold text-neutral-400"
		>
			{#if loading}
				<div>Loading...</div>
				<div class="text-sm">(bandcamp can take a while)</div>
			{:else}
				<div>Waiting to load</div>
			{/if}
		</div>
	</div>
{/snippet}

<div class="my-8 flex w-full flex-col" use:lazy>
	{#if placeholder}
		<div class="relative mb-4 flex w-32 items-center pl-16" style="height: {embedHeight}">
			{@render loader(false)}
		</div>
	{:else}
		<div
			class="relative mb-4 flex w-full items-center justify-center"
			style="height: {embedHeight}"
		>
			{@render loader(true)}
			<iframe
				title="Example track from {entry.name}"
				style="border: 0; width: 100%; height: {embedHeight}; z-index: 10;"
				seamless
				src={entry.example}
			></iframe>
		</div>
	{/if}
	<div class="mb-4 text-2xl font-bold uppercase">
		<span>
			{entry.name}
		</span>
		{#if entry.note}
			<span class="text-xs font-light lowercase italic">
				({entry.note})
			</span>
		{/if}
	</div>
	<div class="text-xl uppercase">
		{entry.tags.join(', ')}
	</div>
</div>
