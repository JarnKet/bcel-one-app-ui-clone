<script lang="ts">
	import { page } from '$app/state';

	const pathname = page.url.pathname;

	let { children } = $props();

	console.log("Pathname", pathname);
</script>

<!--Component Snippets-->
{#snippet footerMenuItem(label: string, href: string, icon)}
	<a
		{href}
		class="flex flex-col items-center justify-center px-4 py-2 {pathname === href
			? 'bg-red-400 text-white'
			: 'text-gray-300'}"
	>
		{@render icon()}
		<span>{label}</span>
	</a>
{/snippet}

<!--Icon Snippets-->
{#snippet userPlusIcon()}
	<svg
		xmlns="http://www.w3.org/2000/svg"
		width="20"
		height="20"
		viewBox="0 0 24 24"
		fill="none"
		stroke="currentColor"
		stroke-width="2"
		stroke-linecap="round"
		stroke-linejoin="round"
		class="lucide lucide-user-plus"
	>
		<path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2" />
		<circle cx="9" cy="7" r="4" />
		<line x1="19" x2="19" y1="8" y2="14" />
		<line x1="22" x2="16" y1="11" y2="11" />
	</svg>
{/snippet}

{#snippet loginIcon()}
	<svg
		xmlns="http://www.w3.org/2000/svg"
		width="24"
		height="24"
		viewBox="0 0 24 24"
		fill="none"
		stroke="currentColor"
		stroke-width="2"
		stroke-linecap="round"
		stroke-linejoin="round"
		class="lucide lucide-log-in-icon lucide-log-in"
		><path d="m10 17 5-5-5-5" /><path d="M15 12H3" /><path
			d="M15 3h4a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2h-4"
		/></svg
	>
{/snippet}

{#snippet threeDotsIcon()}
	<svg
		xmlns="http://www.w3.org/2000/svg"
		width="20"
		height="20"
		viewBox="0 0 24 24"
		fill="none"
		stroke="currentColor"
		stroke-width="2"
		stroke-linecap="round"
		stroke-linejoin="round"
		class="lucide lucide-ellipsis-vertical-icon lucide-ellipsis-vertical"
	>
		<circle cx="12" cy="12" r="1" />
		<circle cx="12" cy="5" r="1" />
		<circle cx="12" cy="19" r="1" />
	</svg>
{/snippet}

<div class="relative flex h-screen flex-col overflow-hidden">
	<div class="flex-1 overflow-y-auto">
		{@render children()}
	</div>
	<footer class="bg-red-500">
		<nav class="flex w-full items-center justify-around px-2">
			{@render footerMenuItem('ລົງທະບຽນ', '/other-services/register', userPlusIcon)}

			{@render footerMenuItem('ເຂົ້າສູ່ລະບົບ', '/', loginIcon)}

			{@render footerMenuItem('ບໍລິການອື່ນໆ', '/other-services', threeDotsIcon)}
		</nav>
	</footer>
</div>
