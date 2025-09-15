<script lang="ts">
	import { page } from '$app/stores';

	const pathname = $derived($page.url.pathname);

	let { children } = $props();

	// Tab state
	let activeTab = $state('BCEL One');

	const tabs = [
		{ label: 'BCEL One', value: 'BCEL One' },
		{ label: 'OneBank Kid', value: 'OneBank Kid' },
		{ label: 'OneBank X', value: 'OneBank X' }
	];

	// SVG icon snippets
	const cardIcon = `<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="20" height="14" x="2" y="5" rx="2"/><line x1="2" x2="22" y1="10" y2="10"/></svg>`;

	const messageIcon = `<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m22 7-8.991 5.727a2 2 0 0 1-2.009 0L2 7"/><rect x="2" y="4" width="20" height="16" rx="2"/></svg>`;

	const settingsIcon = `<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9.671 4.136a2.34 2.34 0 0 1 4.659 0 2.34 2.34 0 0 0 3.319 1.915 2.34 2.34 0 0 1 2.33 4.033 2.34 2.34 0 0 0 0 3.831 2.34 2.34 0 0 1-2.33 4.033 2.34 2.34 0 0 0-3.319 1.915 2.34 2.34 0 0 1-4.659 0 2.34 2.34 0 0 0-3.32-1.915 2.34 2.34 0 0 1-2.33-4.033 2.34 2.34 0 0 0 0-3.831A2.34 2.34 0 0 1 6.35 6.051a2.34 2.34 0 0 0 3.319-1.915"/><circle cx="12" cy="12" r="3"/></svg>`;

	const servicesIcon = `<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="1"/><circle cx="12" cy="5" r="1"/><circle cx="12" cy="19" r="1"/></svg>`;

	const menus = [
		{ label: 'ບັດ', href: '/main', icon: cardIcon },
		{ label: 'ຂໍ້ຄວາມ', href: '/main/messages', icon: messageIcon },
		{ label: 'ຕັ້ງຄ່າ', href: '/main/settings', icon: settingsIcon },
		{ label: 'ບໍລິການ', href: '/main/services', icon: servicesIcon }
	];
</script>

{#snippet footerMenuItem(label: string, href: string, icon: string)}
	<a
		{href}
		class="flex relative flex-col items-center w-full justify-center px-2 py-3 text-white"
	>
		{@html icon}
		<span class="text-xs mt-1">{label}</span>

		{#if pathname === href}
			<div class="absolute bottom-0 left-0 right-0 h-0.5 bg-white"></div>
		{/if}
	</a>
{/snippet}

<div class="relative flex h-screen flex-col overflow-hidden">
	<header class="bg-red-500 px-3 py-2 flex items-center justify-between gap-2">
		<div class="flex bg-red-600/30 rounded-lg p-1 flex-1">
			{#each tabs as tab (tab.value)}
				<button
					class="flex-1 px-3 py-1.5 text-[10px] font-medium text-red-500 rounded-md transition-colors {activeTab === tab.value
      ? 'bg-white shadow-sm'
      : 'hover:bg-white/10 text-white'}"
					onclick={() => activeTab = tab.value}
				>
					{tab.label}
				</button>
			{/each}
		</div>

		<div class="flex-shrink-0 bg-red-600/30 text-white">
			<button class="cursor-pointer flex items-center justify-center">
				<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-menu-icon lucide-menu"><path d="M4 5h16"/><path d="M4 12h16"/><path d="M4 19h16"/></svg>
			</button>
		</div>
	</header>

	<div class="flex-1 overflow-y-auto">
		{@render children()}
	</div>

	<footer class="bg-red-500 pb-safe">
		<nav class="flex w-full items-center justify-between">
			{#each menus as menu (menu.href)}
				{@render footerMenuItem(menu.label, menu.href, menu.icon)}
			{/each}
		</nav>
	</footer>
</div>
