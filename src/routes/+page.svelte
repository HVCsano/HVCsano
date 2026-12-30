<script>
	import { goto } from '$app/navigation';
	import { page } from '$app/state';
	import Github from '#lib/icons/github.svelte';
	import Twitch from '#lib/icons/twitch.svelte';
	import V4 from '#lib/icons/v4.svelte';
	import Youtube from '#lib/icons/youtube.svelte';
	import Discord from '#lib/icons/discord.svelte';
	import Email from '#lib/icons/email.svelte';

	import { onMount } from 'svelte';
	import { fade } from 'svelte/transition';

	let show = $state(true);
	let smalltitle = $state(true);
	let navbar = $state(false);
	let oldal = $state('home');

	onMount(() => {
		setTimeout(() => {
			smalltitle = false;
			navbar = true;
			setTimeout(() => {
				meta = false;
			}, 500);
		}, 200);
	});
	let meta = $state(true);

	async function homescreen() {
		oldal = 'home';
		smalltitle = false;
		navbar = true;
		setTimeout(() => {
			meta = false;
		}, 500);
	}

	async function projects() {
		smalltitle = true;
		meta = true;
		navbar = true;
		oldal = 'projects';
	}

	async function contacts() {
		smalltitle = true;
		meta = true;
		navbar = true;
		oldal = 'contacts';
	}
</script>

<div class="pointer-events-none -z-40 bg-black select-none selection:opacity-0">
	<img src="/bg.jpg" class="-z-40 h-screen w-screen opacity-50" alt="" />
</div>

{#if show}
	<div
		transition:fade={{ duration: 300 }}
		class={`absolute left-1/2 w-full -translate-x-1/2 content-center items-center justify-center px-4 text-center transition-all duration-700 select-none ${meta && !smalltitle ? 'top-1/2 -translate-y-1/2' : smalltitle ? 'top-1 lg:top-8' : 'top-1/2 -translate-y-1/2'}`}
	>
		<h1
			class={`text-csano pointer-events-none mb-0 transition-all duration-700 ${smalltitle ? 'text-xl font-bold' : 'text-5xl font-extralight tracking-widest md:text-9xl lg:font-thin'}`}
		>
			HVCsano
		</h1>
		{#if !smalltitle}
			<h2 class="pointer-events-none text-xl text-white transition-all duration-300 md:text-3xl">
				- Csanó (t͡ʃɒnoː) -
			</h2>
		{/if}
		<div
			class={`${meta ? 'opacity-0' : 'opacity-100'} mt-8 flex flex-col content-center items-center justify-center text-center text-white transition-all duration-500`}
		>
			<h1 class="text-csano text-2xl font-bold lg:text-4xl">Minőségi weboldalak és alkalmazások</h1>
			<h2
				class="text-lg font-light tracking-widest lg:text-3xl"
				in:fade={{ duration: 500, delay: 1300 }}
			>
				Kézzel, hús-vér munkával, nem AI által.
			</h2>
		</div>
	</div>
{/if}

{#if navbar}
	<div
		transition:fade={{ duration: 700, delay: 700 }}
		class="absolute top-8 left-1/2 flex -translate-x-1/2 content-center items-center justify-center gap-2 text-center text-white transition-all lg:left-10 lg:translate-0"
	>
		<button
			onclick={async () => await homescreen()}
			class={`${oldal === 'home' ? 'bg-csano' : 'bg-csano-dark'} cursor-pointer rounded-lg px-1 font-medium text-black transition-all duration-300 hover:animate-pulse lg:px-2 lg:py-1 lg:text-xl`}
		>
			Kezdőlap
		</button>
		<button
			onclick={async () => await projects()}
			class={`${oldal === 'projects' ? 'bg-csano' : 'bg-csano-dark'} cursor-pointer rounded-lg px-1 font-medium text-black transition-all duration-300 hover:animate-pulse lg:px-2 lg:py-1 lg:text-xl`}
		>
			Projektjeim
		</button>
		<button
			onclick={async () => await contacts()}
			class={`${oldal === 'contacts' ? 'bg-csano' : 'bg-csano-dark'} cursor-pointer rounded-lg px-1 font-medium text-black transition-all duration-300 hover:animate-pulse lg:px-2 lg:py-1 lg:text-xl`}
		>
			Elérhetőségeim
		</button>
	</div>
{/if}

{#if oldal === 'projects'}
	<div
		in:fade={{ duration: 500, delay: 200 }}
		class="absolute bottom-4 left-1/2 w-full -translate-x-1/2 content-center items-center justify-center px-4 text-center text-white transition-all lg:top-1/2 lg:bottom-auto lg:-translate-y-1/2 xl:w-[60dvw]"
	>
		<h1 class="text-csano text-2xl font-bold lg:text-4xl">Projektjeim</h1>
		<h2>Kattintással az összesnek elérhető a GitHubja vagy a weboldala.</h2>
		<div
			class="scrollbar-thumb-csano mt-6 grid max-h-[70dvh] grid-cols-1 gap-10 overflow-y-auto rounded-xl bg-black/75 p-6 lg:max-h-[60dvh] lg:grid-cols-2"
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
		<h2>Choose your poison</h2>
		<div class="mt-5 flex flex-wrap items-center justify-center gap-2 sm:gap-4 md:gap-8">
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
			<a href="https://discord.com/users/440489260345458690" target="_blank">
				<Discord stilus="group" pstilus="group-hover:fill-[#76FF7A] duration-300 transition-all" />
			</a>
			<a href="mailto:me@csano.hu">
				<Email stilus="group" pstilus="group-hover:fill-[#76FF7A] duration-300 transition-all" />
			</a>
		</div>
	</div>
{/if}
