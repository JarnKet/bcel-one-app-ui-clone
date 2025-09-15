<script lang="ts">
	import '../app.css';
	import '$lib/fonts/fonts.css'
	// import favicon from '$lib/assets/favicon.svg';
	import favicon from '$lib/assets/favicon.ico'

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>
	BCEL One
</title>
</svelte:head>

<main class=" mx-auto max-w-md min-h-dvh overflow-hidden">
	{@render children?.()}
</main>
