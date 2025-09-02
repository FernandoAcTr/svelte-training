<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<nav class="flex space-x-4 bg-gray-800 p-4 text-white">
	<a href="/ejercicio-1">Ejercicio 1</a>
	<a href="/ejercicio-2">Ejercicio 2</a>
	<a href="/ejercicio-3">Ejercicio 3</a>
	<a href="/ejercicio-4">Ejercicio 4</a>
	<a href="/ejercicio-5">Ejercicio 5</a>
</nav>

<div class="p-10">{@render children?.()}</div>
