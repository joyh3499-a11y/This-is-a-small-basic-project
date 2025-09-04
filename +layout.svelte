<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';
	
	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>


<nav class="flex flex-row gap-5  px-8 py-3">
    <a href="/" class="text-gray-700 font-medium hover:font-bold hover:text-blue-600 hover:drop-shadow-md transition-all duration-300">Home</a>
    <a href="/about" class="text-gray-700 font-medium hover:font-bold hover:text-blue-600 hover:drop-shadow-md transition-all duration-300">About</a>
    <a href="/contact" class="text-gray-700 font-medium hover:font-bold hover:text-blue-600 hover:drop-shadow-md transition-all duration-300">Contact</a>
</nav>

{@render children?.()}
