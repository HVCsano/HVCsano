<script>
	import { goto } from '$app/navigation';
	import { page } from '$app/state';
	import Github from '#lib/icons/github.svelte';
	import Twitch from '#lib/icons/twitch.svelte';
	import V4 from '#lib/icons/v4.svelte';
	import Youtube from '#lib/icons/youtube.svelte';

	import { onMount } from 'svelte';
	import { fade } from 'svelte/transition';
	let show = $state(false);
	let smalltitle = $state(false);
	let navbar = $state(false);
	let oldal = $state('home');

	let prepage = page.url.searchParams.get('page');

	onMount(async () => {
		if (prepage) {
			show = true;
			if (prepage === 'home') await homescreen(false);
			if (prepage === 'projects') await projects(false);
			if (prepage === 'contacts') await contacts(false);
		} else {
			setTimeout(() => {
				show = true;
			}, 50);
			setTimeout(() => {
				meta = false;
			}, 2000);
		}
	});
	let meta = $state(true);

	async function homescreen(go = true) {
		oldal = 'home';
		smalltitle = false;
		meta = true;
		navbar = true;
		if (go)
			await goto(`?page=${oldal}`, {
				refreshAll: true
			});
	}

	async function projects(go = true) {
		smalltitle = true;
		meta = true;
		navbar = true;
		oldal = 'projects';
		if (go)
			await goto(`?page=${oldal}`, {
				refreshAll: true
			});
	}

	async function contacts(go = true) {
		smalltitle = true;
		meta = true;
		navbar = true;
		oldal = 'contacts';
		if (go)
			await goto(`?page=${oldal}`, {
				refreshAll: true
			});
	}
</script>

<div class="pointer-events-none -z-40 bg-black select-none selection:opacity-0">
	<img src="/bg.jpg" class="-z-40 h-screen w-screen opacity-50" alt="" />
</div>
<div
	class="absolute top-0 left-0 z-40 flex h-full w-full flex-col items-center justify-center bg-black lg:hidden"
>
	<h1 class="text-csano text-center text-3xl font-light tracking-widest">
		Telefonon kérlek ne nézd meg az oldalt 🙏
	</h1>
	<h2 class="text-center text-2xl text-gray-400">Nyugi, egyszer majd az is eljön.</h2>
</div>

{#if show}
	<div
		transition:fade={{ duration: 300 }}
		class={`absolute left-1/2 -translate-x-1/2 content-center items-center justify-center text-center transition-all duration-700 select-none ${meta && !smalltitle ? 'top-1/2 -translate-y-1/2' : 'top-8'}`}
	>
		<h1
			class={`text-csano pointer-events-none mb-0 transition-all duration-700 ${smalltitle ? 'text-xl font-bold' : 'text-5xl font-thin tracking-widest md:text-9xl'}`}
		>
			HVCsano
		</h1>
		{#if !smalltitle}
			<h2 class="pointer-events-none text-xl text-white transition-all duration-300 md:text-3xl">
				- Csanó (t͡ʃɒnoː) -
			</h2>
		{/if}
	</div>
{/if}

{#if !meta}
	<div
		in:fade={{ duration: 500, delay: 700 }}
		class="absolute top-1/2 left-1/2 -translate-1/2 content-center items-center justify-center text-center text-white transition-all"
	>
		<h1 class="text-csano text-4xl font-bold">Minőségi weboldalak és alkalmazások</h1>
		<h2 class="text-3xl font-light tracking-widest" in:fade={{ duration: 500, delay: 1300 }}>
			Kézzel, hús-vér munkával, nem AI által.
		</h2>
		<button
			in:fade={{ duration: 700, delay: 1900 }}
			onclick={async () => await projects()}
			class="bg-csano hover:bg-csano-dark mt-6 animate-pulse cursor-pointer rounded-2xl px-4 py-2 text-3xl font-medium text-black transition-all duration-300"
		>
			Projektjeim
		</button>
		<button
			in:fade={{ duration: 700, delay: 1900 }}
			onclick={async () => await contacts()}
			class="bg-csano hover:bg-csano-dark mt-6 animate-pulse cursor-pointer rounded-2xl px-4 py-2 text-3xl font-medium text-black transition-all duration-300"
		>
			Elérhetőségeim
		</button>
	</div>
{/if}

{#if navbar}
	<div
		transition:fade={{ duration: 700, delay: 700 }}
		class="absolute top-8 left-10 content-center items-center justify-center text-center text-white transition-all"
	>
		<button
			onclick={async () => await homescreen()}
			class={`${oldal === 'home' ? 'bg-csano' : 'bg-csano-dark'} cursor-pointer rounded-lg px-2 py-1 text-xl font-medium text-black transition-all duration-300 hover:animate-pulse`}
		>
			Kezdőlap
		</button>
		<button
			onclick={async () => await projects()}
			class={`${oldal === 'projects' ? 'bg-csano' : 'bg-csano-dark'} cursor-pointer rounded-lg px-2 py-1 text-xl font-medium text-black transition-all duration-300 hover:animate-pulse`}
		>
			Projektjeim
		</button>
		<button
			onclick={async () => await contacts()}
			class={`${oldal === 'contacts' ? 'bg-csano' : 'bg-csano-dark'} cursor-pointer rounded-lg px-2 py-1 text-xl font-medium text-black transition-all duration-300 hover:animate-pulse`}
		>
			Elérhetőségeim
		</button>
	</div>
{/if}

{#if oldal === 'projects'}
	<div
		in:fade={{ duration: 500, delay: 200 }}
		class="absolute top-1/2 left-1/2 -translate-1/2 content-center items-center justify-center text-center text-white transition-all"
	>
		<h1 class="text-csano text-4xl font-bold">Projektjeim</h1>
		<h2>Kattintással az összesnek elérhető a GitHubja vagy a weboldala.</h2>
		<div
			class="scrollbar-thumb-csano mt-6 grid max-h-[60dvh] grid-cols-2 gap-10 overflow-y-auto rounded-xl bg-black/75 p-6"
		>
			<a
				href="https://github.com/HVCsano/SzimatLauncher"
				class="flex flex-col justify-between"
				target="_blank"
			>
				<img src="/projects/szimatlauncher.png" alt="SzimatLauncher logo" class="m-auto h-40" />
				<h1 class="text-csano text-xl font-bold">SzimatLauncher</h1>
				<p class="font-bold text-gray-400">2026</p>
				<h2>SeeLauncher+ elődje, Steam óraszámláláshoz.</h2>
			</a>
			<a
				href="https://github.com/HVCsano/SeeLauncherPlus"
				class="flex flex-col justify-between"
				target="_blank"
			>
				<img src="/projects/seelauncherplus.png" alt="SeeLauncher+ logo" class="m-auto h-40" />
				<h1 class="text-csano text-xl font-bold">SeeLauncher+</h1>
				<p class="font-bold text-gray-400">2026</p>
				<h2>Gyorsabb alkalmazás az eredeti Launcher mellé sok extrával.</h2>
			</a>
			<a href="https://sckk.hu" class="flex flex-col justify-between" target="_blank">
				<img src="/projects/sckk.png" alt="SCKK logo" class="m-auto h-40" />
				<h1 class="text-csano text-xl font-bold">SCKK v4</h1>
				<p class="font-bold text-gray-400">2024 - 2026</p>
				<h2>Teljes frakciókezelés weboldalon, Discordos szinkronizációval.</h2>
			</a>
			<a
				href="https://github.com/HVCsano/APMS"
				class="flex flex-col justify-between"
				target="_blank"
			>
				<img src="/projects/apms.png" alt="APMS kerék logo" class="m-auto h-40" />
				<h1 class="text-csano text-xl font-bold">APMS születésnapi szerencsekerék</h1>
				<p class="font-bold text-gray-400">2025</p>
				<h2>Nyeremények pörgetése második évfordulójuk alkalmából.</h2>
			</a>
		</div>
	</div>
{/if}

{#if oldal === 'contacts'}
	<div
		in:fade={{ duration: 500, delay: 200 }}
		class="absolute top-1/2 left-1/2 -translate-1/2 content-center items-center justify-center text-center text-white transition-all"
	>
		<h1 class="text-csano text-4xl font-bold">Elérhetőségeim</h1>
		<div class="mt-5 flex items-center justify-center gap-2 sm:gap-4 md:gap-8">
			<a href="https://github.com/HVCsano" target="_blank">
				<Github stilus="group" pstilus="group-hover:fill-[#76FF7A] duration-300 transition-all" />
			</a>
			<a href="https://youtube.com/@HVCsano" target="_blank">
				<Youtube stilus="group" pstilus="group-hover:fill-[#76FF7A] duration-300 transition-all" />
			</a>
			<a href="https://twitch.tv/HVCsano" target="_blank">
				<Twitch stilus="group" pstilus="group-hover:fill-[#76FF7A] duration-300 transition-all" />
			</a>
			<a href="https://forum.see-game.com/members/10990/" target="_blank">
				<V4 stilus="group" pstilus="group-hover:fill-[#76FF7A] duration-300 transition-all" />
			</a>
		</div>
	</div>
{/if}
