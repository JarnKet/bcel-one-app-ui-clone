<script lang="ts">
	import { goto } from '$app/navigation';
</script>

<!--Button Action-->
{#snippet actionButton(label: string, href: string, icon)}
	<button class="min-w-[200px] rounded-full bg-white p-4 shadow-xl">
		<a {href}>
			{#if icon}
				{@render icon()}
			{/if}
			{label}
		</a>
	</button>
{/snippet}

<section class="relative flex h-screen flex-col overflow-hidden">
	<nav class="sticky top-0 z-10 flex-shrink-0 bg-red-500 p-4">
		<div class="relative flex w-full items-center justify-center text-white">
			<button
				onclick={() => goto('/', { replaceState: true })}
				class="absolute left-2 cursor-pointer"
			>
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
					class="lucide lucide-x-icon lucide-x"
				>
					<path d="M18 6 6 18" />
					<path d="m6 6 12 12" />
				</svg>
			</button>
			<h2>ຕິດຕໍ່ຫາພະນັກງານ</h2>
		</div>
	</nav>
	<div class="gray-200 flex-1 gap-4 space-y-4 overflow-y-auto px-[10%] py-4">
		<!--	Icon Section-->
		<svg
			xmlns="http://www.w3.org/2000/svg"
			viewBox="0 0 24 24"
			fill="none"
			stroke="currentColor"
			stroke-width="2"
			stroke-linecap="round"
			stroke-linejoin="round"
			class="lucide lucide-headset mx-auto h-64 w-64 text-red-500"
		>
			<path
				d="M3 11h3a2 2 0 0 1 2 2v3a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-5Zm0 0a9 9 0 1 1 18 0m0 0v5a2 2 0 0 1-2 2h-1a2 2 0 0 1-2-2v-3a2 2 0 0 1 2-2h3Z"
			/>
			<path d="M21 16v2a4 4 0 0 1-4 4h-5" />
		</svg>

		<!--		Text Section-->
		<div class="text-center">
			<h1 class="text-4xl font-bold">BCEL One Care</h1>
			<p>ຊ່ວຍເປັນທີ່ປຶກສາໃນການແກ້ໄຂບັນຫາກ່ຽວກັບຜະລິດຕະພັນ ທຄຕລຕະຫຼອດ 24 ຊົ່ວໂມງ</p>
		</div>

		<div class="flex flex-col items-center justify-center gap-4">
			{@render actionButton('ແກ້ໄຂບັນຫາ BCEL One', '')}
			{@render actionButton('ແກ້ໄຂບັນຫາບັດ', '')}
			{@render actionButton('ແຊັດກັບພວກເຮົາ', '')}
			{@render actionButton('ແກ້ໄຂບັນຫາ BCEL One', '')}
			{@render actionButton('ແກ້ໄຂບັນຫາບັດ', '')}
			{@render actionButton('ແຊັດກັບພວກເຮົາ', '')}
			{@render actionButton('ແກ້ໄຂບັນຫາ BCEL One', '')}
			{@render actionButton('ແກ້ໄຂບັນຫາບັດ', '')}
			{@render actionButton('ແຊັດກັບພວກເຮົາ', '')}
		</div>
	</div>
</section>
