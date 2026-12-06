<script lang="ts">
	import type { MusicEntry } from '#lib';
	import Logo from '#lib/Logo.svelte';
	import Search from '#lib/Search.svelte';
	import Info from '#lib/homepage/Info.svelte';
	import Intro from '#lib/homepage/Intro.svelte';
	import MusicIndex from '#lib/homepage/MusicIndex.svelte';
	import fuzzysort from 'fuzzysort';

	const { data } = $props();
	let search = $state('');
	let tags: string[] = $state([]);
	const allMusic: MusicEntry[] = $derived(data.music);
	const filteredMusic = $derived.by(() => {
		if (tags.length === 0) return allMusic;
		return allMusic.filter((ent) => tags.every((tag) => ent.tags.includes(tag)));
	});

	const music = $derived.by(() => {
		if (!search) return filteredMusic;

		const results = fuzzysort.go(search, filteredMusic, {
			keys: [(ent) => ent.name, (ent) => ent.tags.join(',')]
		});
		return results.map((r) => r.obj);
	});
</script>

<svelte:head>
	<title>FURRY MUSIC INDEX</title>
</svelte:head>

<div class="relative font-normal text-xl text-white">
	<div class="relative top-[156px] sm:top-[256px] flex justify-center pt-4 md:top-[396px] bg-darkbg">
		<div class="container max-w-5xl px-8 py-8 pt-4 md:pt-8">
			<div class="z-10 bg-darkbg">
				<Intro />
				<Search bind:search bind:tags allTags={data.allTags} />
				<MusicIndex {music} />
				<Info />
			</div>
		</div>
	</div>
	<div class="absolute top-14 -z-20 w-full overflow-hidden">
		<Logo />
	</div>
</div>
