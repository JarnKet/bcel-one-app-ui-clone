<script lang="ts">
		import { onDestroy, onMount } from 'svelte';

	const navigationItems = [
		{
			href: '/main',
			label: 'ບັດ',
			icon: `<rect width="20" height="14" x="2" y="5" rx="2" />
				   <line x1="2" x2="22" y1="10" y2="10" />`
		},
		{
			href: '/main/messages',
			label: 'ຂໍ້ຄວາມ',
			icon: `<path d="m22 7-8.991 5.727a2 2 0 0 1-2.009 0L2 7" />
				   <rect x="2" y="4" width="20" height="16" rx="2" />`
		},
		{
			href: '/main/settings',
			label: 'ຕັ້ງຄ່າ',
			icon: `<circle cx="12" cy="12" r="3" />
				   <path d="M9.671 4.136a2.34 2.34 0 0 1 4.659 0 2.34 2.34 0 0 0 3.319 1.915 2.34 2.34 0 0 1 2.33 4.033 2.34 2.34 0 0 0 0 3.831 2.34 2.34 0 0 1-2.33 4.033 2.34 2.34 0 0 0-3.319 1.915 2.34 2.34 0 0 1-4.659 0 2.34 2.34 0 0 0-3.32-1.915 2.34 2.34 0 0 1-2.33-4.033 2.34 2.34 0 0 0 0-3.831A2.34 2.34 0 0 1 6.35 6.051a2.34 2.34 0 0 0 3.319-1.915" />`
		},
		{
			href: '/main/services',
			label: 'ບໍລິການ',
			icon: `<circle cx="12" cy="12" r="1" />
				   <circle cx="12" cy="5" r="1" />
				   <circle cx="12" cy="19" r="1" />`
		}
	];

	// Carousel data and state
	const carouselImages = [
		{
			id: 1,
			src: "https://picsum.photos/400/200?random=1",
			alt: "Advertisement 1",
			title: "Special Offer 1"
		},
		{
			id: 2,
			src: "https://picsum.photos/400/200?random=2",
			alt: "Advertisement 2",
			title: "Special Offer 2"
		},
		{
			id: 3,
			src: "https://picsum.photos/400/200?random=3",
			alt: "Advertisement 3",
			title: "Special Offer 3"
		}
	];

	let currentSlide = $state(0);
	let isCarouselVisible = $state(true);
	let autoplayInterval: ReturnType<typeof setInterval>;

	const nextSlide = () => {
		currentSlide = (currentSlide + 1) % carouselImages.length;
	};

	const startAutoplay = () => {
		autoplayInterval = setInterval(nextSlide, 3000);
	};

	const stopAutoplay = () => {
		if (autoplayInterval) {
			clearInterval(autoplayInterval);
		}
	};

	const closeCarousel = () => {
		isCarouselVisible = false;
		stopAutoplay();
	};

	onMount(() => {
		if (isCarouselVisible) {
			startAutoplay();
		}
	});

	onDestroy(() => {
		stopAutoplay();
	});

</script>

{#snippet cardItem(label: string, cardNumber: string, owner: string)}
	<a href="/" class="flex items-center gap-3 border-b border-b-gray-200">
		<svg
			xmlns="http://www.w3.org/2000/svg"
			viewBox="0 0 24 24"
			fill="none"
			stroke="currentColor"
			stroke-width="2"
			stroke-linecap="round"
			stroke-linejoin="round"
			class="h-24 w-24 text-red-500"
		>
			<rect width="20" height="14" x="2" y="5" rx="2" />
			<line x1="2" x2="22" y1="10" y2="10" />
		</svg>

		<div>
			<h4>{label}</h4>
			<small>{cardNumber}</small>
			<small>{owner}</small>
		</div>
	</a>
{/snippet}

<section class="relative flex h-[84vh] flex-col overflow-hidden">
	<nav class="sticky top-0 z-10 flex-shrink-0 bg-red-500 p-4">
		<div class="relative flex w-full items-center justify-center text-white">
			<h2 class="font-bold">BCEL One</h2>
		</div>
	</nav>

	<div class="flex items-center gap-4 bg-gray-200 p-4">
		<img
			class="h-20 w-20 rounded-full"
			src="https://avatar.iran.liara.run/public/boy?username=Ash"
		/>
		<div>
			<h3 class="font-bold">John Doe</h3>
			<p class="text-sm text-gray-600">+856 20 1234 5678</p>
		</div>
	</div>

	<!--	Content-->
	<div class="gray-200 flex-1 gap-4 space-y-4 overflow-y-auto">
		{#each Array.from({ length: 10 }) as _, index}
			{@render cardItem(`Card ${index + 1}`, '123456', 'John Doe')}
		{/each}
	</div>

	{#if isCarouselVisible}
		<div class="relative  mb-4 overflow-hidden  bg-white shadow-md">
			<div class="relative h-14">
				{#each carouselImages as image, index (image.id)}
					<div
						class="absolute inset-0 transition-transform duration-500 ease-in-out"
						style="transform: translateX({(index - currentSlide) * 100}%)"
					>
						<img
							src={image.src}
							alt={image.alt}
							class="h-full w-full object-cover"
						/>
						<div class="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-black/60 to-transparent p-4">
							<h3 class="text-white font-semibold">{image.title}</h3>
						</div>
					</div>
				{/each}

				<!-- Close button -->
				<button
					onclick={closeCarousel}
					class="absolute top-2 right-2 rounded-full bg-black/50 p-1 text-white hover:bg-black/70 transition-colors"
				>
					<svg
						xmlns="http://www.w3.org/2000/svg"
						width="16"
						height="16"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
					>
						<line x1="18" y1="6" x2="6" y2="18" />
						<line x1="6" y1="6" x2="18" y2="18" />
					</svg>
				</button>

				<!-- Slide indicators -->
				<div class="absolute bottom-2 left-1/2 flex -translate-x-1/2 gap-2">
					{#each carouselImages as _, index (index)}
						<button
							onclick={() => currentSlide = index}
							class="h-2 w-2 rounded-full transition-colors {currentSlide === index ? 'bg-white' : 'bg-white/50'}"
						/>
					{/each}
				</div>
			</div>
		</div>
	{/if}


	<!-- Footer Menu	-->

	<div class="flex w-full items-center justify-between p-2">
		<nav class="flex flex-1 items-center justify-around">
			{#each navigationItems as item}
				<a href={item.href} class="flex flex-col items-center p-2 text-black">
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
						class="text-red-500"
					>
						<rect width="20" height="14" x="2" y="5" rx="2" />
						<line x1="2" x2="22" y1="10" y2="10" />
					</svg>
					<span class="mt-1 text-xs">{item.label}</span>
				</a>
			{/each}
		</nav>

		<div class="ml-2 flex-shrink-0">
			<button class="cursor-pointer rounded-full bg-red-500 p-3 text-white shadow-lg">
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
				>
					<path d="M9 12l2 2 4-4" />
					<path d="M21 12c.552 0 1-.448 1-1s-.448-1-1-1-1 .448-1 1 .448 1 1 1" />
					<path d="M3 12c.552 0 1-.448 1-1s-.448-1-1-1-1 .448-1 1 .448 1 1 1" />
					<path d="M12 21c.552 0 1-.448 1-1s-.448-1-1-1-1 .448-1 1 .448 1 1 1" />
					<path d="M12 3c.552 0 1-.448 1-1s-.448-1-1-1-1 .448-1 1 .448 1 1 1" />
				</svg>
			</button>
		</div>
	</div>
</section>
