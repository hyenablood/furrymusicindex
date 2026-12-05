<script lang="ts">
	import logo_png from '#lib/assets/header.png';
	import logo_smol_png from '#lib/assets/header-smol.png';
	import logo_webp from '#lib/assets/header.webp';
	import logo_smol_webp from '#lib/assets/header-smol.webp';
	import logo_avif from '#lib/assets/header.avif';
	import logo_smol_avif from '#lib/assets/header-smol.avif';
</script>

<div class="pointer-events-none -z-10 h-[100px] sm:h-[200px] w-full md:h-[340px] fixed">
	<picture>
		<source type="image/avif" srcset="{logo_smol_avif} 750w {logo_avif} 2000w" />
		<source type="image/webp" srcset="{logo_smol_webp} 750w {logo_webp} 2000w" />
		<source type="image/png" srcset="{logo_smol_png} 750w {logo_png} 2000w" />
		<img
			src={logo_webp}
			class="h-full w-full object-cover object-center"
			alt="FURRY MUSIC INDEX (created by one person with ADHD that will probably struggle to maintain it well)"
		/>
	</picture>
</div>
