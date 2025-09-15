<script lang="ts">
	import bcelOneLogo from '$lib/assets/bcel-one-logo.png';
	import {goto} from "$app/navigation"

	let collapseCalendar = $state(true);
	let enteredPassword = $state(false);

	// Calendar functionality
	const today = new Date();
	const currentDay = today.getDate();
	const currentMonth = today.getMonth();
	const currentYear = today.getFullYear();

	// Get month name in Lao
	const monthNames = [
		'ມັງກອນ', 'ກຸມພາ', 'ມີນາ', 'ເມສາ', 'ພຶດສະພາ', 'ມິຖຸນາ',
		'ກໍລະກົດ', 'ສິງຫາ', 'ກັນຍາ', 'ຕຸລາ', 'ພະຈິກ', 'ທັນວາ'
	];

	// Get day names in Lao (Sun, Mon, Tue, Wed, Thu, Fri, Sat)
	const dayNames = ['ອາ', 'ຈ', 'ອ', 'ພ', 'ພຫ', 'ສ', 'ສ'];


	function getCalendarDays(year: number, month: number) {
		const firstDay = new Date(year, month, 1);
		const lastDay = new Date(year, month + 1, 0);
		const startDate = new Date(firstDay);
		startDate.setDate(startDate.getDate() - firstDay.getDay()); // Start from Sunday

		const days = [];
		const current = new Date(startDate);

		for (let i = 0; i < 42; i++) { // 6 weeks * 7 days
			days.push({
				date: current.getDate(),
				month: current.getMonth(),
				year: current.getFullYear(),
				isCurrentMonth: current.getMonth() === month,
				isToday: current.getDate() === currentDay &&
					current.getMonth() === currentMonth &&
					current.getFullYear() === currentYear
			});
			current.setDate(current.getDate() + 1);
		}

		return days;
	}

	const calendarDays = getCalendarDays(currentYear, currentMonth);
</script>

<!--Component Snippets-->
{#snippet actionButton(label: string, href: string, icon)}
	<div class="flex flex-col items-center justify-center gap-1">
		<button class="rounded-full bg-gray-200 p-2 shadow-md transition-colors hover:bg-gray-300">
			<a href={href} class="text-red-500">
				{@render icon()}
			</a>
		</button>
		<p class="text-[10px] sm:text-xs">{label}</p>
	</div>
{/snippet}

{#snippet primaryRoundedButton(label: string, fn: () => void, icon)}
	<button onclick={fn}
					class="text-white transition-colors cursor-pointer rounded-full font-bold bg-red-500 flex items-center gap-2 p-2 text-sm">
		{@render icon()}
		<span>{label}</span>
	</button>
{/snippet}

<!--Icon Snippets-->
{#snippet headsetIcon()}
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
		class="lucide lucide-headset"
	>
		<path
			d="M3 11h3a2 2 0 0 1 2 2v3a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-5Zm0 0a9 9 0 1 1 18 0m0 0v5a2 2 0 0 1-2 2h-1a2 2 0 0 1-2-2v-3a2 2 0 0 1 2-2h3Z"
		/>
		<path d="M21 16v2a4 4 0 0 1-4 4h-5" />
	</svg>
{/snippet}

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

{#snippet threeDotsIcon()}
	<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor"
			 stroke-width="2" stroke-linecap="round" stroke-linejoin="round"
			 class="lucide lucide-ellipsis-vertical-icon lucide-ellipsis-vertical">
		<circle cx="12" cy="12" r="1" />
		<circle cx="12" cy="5" r="1" />
		<circle cx="12" cy="19" r="1" />
	</svg>
{/snippet}

{#snippet languageIcon()}
	<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor"
			 stroke-width="2" stroke-linecap="round" stroke-linejoin="round"
			 class="lucide lucide-languages-icon lucide-languages">
		<path d="m5 8 6 6" />
		<path d="m4 14 6-6 2-3" />
		<path d="M2 5h12" />
		<path d="M7 2h1" />
		<path d="m22 22-5-10-5 10" />
		<path d="M14 18h6" />
	</svg>
{/snippet}

{#snippet scanLineIcon()}
	<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor"
			 stroke-width="2" stroke-linecap="round" stroke-linejoin="round"
			 class="lucide lucide-scan-line-icon lucide-scan-line">
		<path d="M3 7V5a2 2 0 0 1 2-2h2" />
		<path d="M17 3h2a2 2 0 0 1 2 2v2" />
		<path d="M21 17v2a2 2 0 0 1-2 2h-2" />
		<path d="M7 21H5a2 2 0 0 1-2-2v-2" />
		<path d="M7 12h10" />
	</svg>
{/snippet}

{#snippet chatIcon()}
	<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none"
			 stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"
			 class="lucide lucide-message-circle-icon lucide-message-circle">
		<path
			d="M2.992 16.342a2 2 0 0 1 .094 1.167l-1.065 3.29a1 1 0 0 0 1.236 1.168l3.413-.998a2 2 0 0 1 1.099.092 10 10 0 1 0-4.777-4.719" />
	</svg>
{/snippet}

<!-- Main Container with fixed height -->
<div class="h-screen flex flex-col overflow-hidden">
	<!--Header Navigation - Fixed height-->
	<nav class="flex-shrink-0 flex w-full items-center justify-between gap-2 p-2">
		<img src={bcelOneLogo} alt="BCEL One Logo" class="h-12 w-12 sm:h-16 sm:w-16" />

		{@render actionButton('ຕິດຕໍ່ພະນັກງານ', '/contact', headsetIcon)}

		{@render actionButton('ລົງທະບຽນ', '/other-services/register', userPlusIcon)}

		{@render actionButton('ບໍລິການອື່ນໆ', '/other-services', threeDotsIcon)}

		{@render actionButton('ພາສາ', '/language', languageIcon)}
	</nav>

	<!--Profile Section - Flexible, can shrink-->
	<section class="flex-1 flex flex-col items-center justify-center gap-2 min-h-0 px-2">
		<div class="flex-1 flex items-center justify-center max-h-48">
			<img src="https://avatar.iran.liara.run/public/boy?username=Ash"
					 alt="avatar placeholder"
					 class="max-w-48 max-h-48  w-full h-full object-cover rounded-full">
		</div>

		<h1 class="font-bold text-lg sm:text-xl text-gray-700 text-center">
			Mr. John DOE
		</h1>

		<div class="flex items-center gap-2 sm:gap-4">
			{@render primaryRoundedButton("ສົນທະນາ", () => {
				console.log("Chat Click")
			}, chatIcon)}

			{@render primaryRoundedButton("ສະແກນ", () => {
				console.log("Scan Click")
			}, scanLineIcon)}
		</div>

		<a href="/forgot-password" class="text-sm">ລືມລະຫັດຜ່ານ</a>
	</section>

	<!--Calendar Section - Fixed height-->
	<section class="flex-shrink-0 relative p-2 flex items-center gap-2 shadow-xl">
		<!--Collapse Button-->
		<button onclick={() => collapseCalendar = !collapseCalendar} type="button"
						class="absolute top-0 left-2 cursor-pointer transition-transform z-10 {collapseCalendar ? 'rotate-180' : ''}">
			<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor"
					 stroke-width="2" stroke-linecap="round" stroke-linejoin="round"
					 class="lucide lucide-chevron-up-icon lucide-chevron-up">
				<path d="m18 15-6-6-6 6" />
			</svg>
		</button>

		<div class="w-2/5 flex flex-col items-center justify-center">
			<p class="text-green-500 text-4xl sm:text-6xl font-bold">{currentDay}</p>
			{#if collapseCalendar}
				<p class="text-xs text-center">ວັນນີ້</p>
			{:else}
				<p class="text-green-500 font-bold text-sm">{String(currentMonth + 1).padStart(2, '0')}/{currentYear}</p>
			{/if}
		</div>
		<div class="w-3/5">
			{#if collapseCalendar}
				<div class="w-full">
					<!-- Month/Year Header -->
					<div class="text-center mb-2">
						<h3 class="font-bold text-sm">{monthNames[currentMonth]} {currentYear}</h3>
					</div>

					<!-- Calendar Grid -->
					<div class="grid grid-cols-7 gap-1">
						<!-- Day headers -->
						{#each dayNames as dayName}
							<div class="text-center text-xs font-semibold text-gray-600 p-1">
								{dayName}
							</div>
						{/each}

						<!-- Calendar days -->
						{#each calendarDays as day}
							<div class="text-center text-xs p-1 rounded {day.isCurrentMonth ? (day.isToday ? 'bg-green-500 text-white font-bold' : 'text-gray-800') : 'text-gray-300'}">
								{day.date}
							</div>
						{/each}
					</div>
				</div>
			{:else}
				<p class="text-lg font-semibold">Calendar</p>
			{/if}
		</div>
	</section>

	<!--Auth Section - Fixed height-->
	<section class="flex-shrink-0 p-2 flex items-center gap-2 flex-col w-full">
		{#if enteredPassword}
			<div class="w-full rounded-xl border border-gray-300 flex items-center gap-2 p-2">
				<input type="password" placeholder="ລະຫັດຜ່ານ" class="text-center w-full border-none outline-none ring-0" />
				<button class="bg-red-500 p-2 text-white rounded-xl font-bold cursor-pointer">
					<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none"
							 stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"
							 class="lucide lucide-move-right-icon lucide-move-right">
						<path d="M18 8L22 12L18 16" />
						<path d="M2 12H22" />
					</svg>
				</button>
			</div>
		{/if}

		<div class="flex items-center gap-4 justify-between w-full">
			<button onclick={()=> goto("/main")} class="cursor-pointer p-3 bg-red-500 font-bold text-white rounded-xl w-full text-sm">
				ເຂົ້າດວ້ຍ
			</button>
			<button onclick={() => {
				enteredPassword = !enteredPassword
			}} class="cursor-pointer p-3 bg-red-500 font-bold text-white rounded-xl w-full text-sm">
				ເຂົ້າດວ້ຍລະຫັດ
			</button>
		</div>
	</section>
</div>