<script lang="ts">
	const menus = [
		{
			label: 'ສ່ວນຫຼຸດຈາກຮ້ານຄ້າ',
			desc: 'ບໍລິການພິເສດ',
			href: '/'
		},
		{
			label: 'ສ່ວນຫຼຸດຈາກຮ້ານຄ້າ',
			desc: 'ບໍລິການພິເສດ',
			href: '/'
		},
		{
			label: 'ສ່ວນຫຼຸດຈາກຮ້ານຄ້າ',
			desc: 'ບໍລິການພິເສດ',
			href: '/'
		},
		{
			label: 'ສ່ວນຫຼຸດຈາກຮ້ານຄ້າ',
			desc: 'ບໍລິການພິເສດ',
			href: '/'
		},
		{
			label: 'ສ່ວນຫຼຸດຈາກຮ້ານຄ້າ',
			desc: 'ບໍລິການພິເສດ',
			href: '/'
		},
		{
			label: 'ສ່ວນຫຼຸດຈາກຮ້ານຄ້າ',
			desc: 'ບໍລິການພິເສດ',
			href: '/'
		},
		{
			label: 'ສ່ວນຫຼຸດຈາກຮ້ານຄ້າ',
			desc: 'ບໍລິການພິເສດ',
			href: '/'
		}
	];
</script>

{#snippet threeDotsIcon()}
	<svg
		xmlns="http://www.w3.org/2000/svg"
		viewBox="0 0 24 24"
		fill="none"
		stroke="currentColor"
		stroke-width="2"
		stroke-linecap="round"
		stroke-linejoin="round"
		class="lucide lucide-ellipsis-vertical-icon lucide-ellipsis-vertical h-16 w-16 text-red-500"
	>
		<circle cx="12" cy="12" r="1" />
		<circle cx="12" cy="5" r="1" />
		<circle cx="12" cy="19" r="1" />
	</svg>
{/snippet}

{#snippet menuItem(label: string, desc: string, href: string, icon)}
	<a {href} class="flex w-full items-center border-b border-gray-300 p-4">
		<div>
			<!--			Icon-->
			{@render icon()}
		</div>
		<div>
			<h3>{label}</h3>
			<small class="text-gray-600">
				{desc}
			</small>
		</div>
	</a>
{/snippet}

<section class="relative flex h-[90vh] flex-col overflow-hidden">
	<nav class="sticky top-0 z-10 flex-shrink-0 bg-red-500 p-4">
		<div class="relative flex w-full items-center justify-center text-white">
			<h2>ບໍລິການ</h2>
		</div>
	</nav>
	<div class="gray-200 flex-1 gap-4 space-y-4 overflow-y-auto">
		{#each menus as menu}
			{@render menuItem(menu.label, menu.desc, menu.href, threeDotsIcon)}
		{/each}
	</div>
</section>
