<script lang="ts">
	import '$lib/app.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<title>Idea Incubator</title>
	<meta
		name="description"
		content="A standalone idea incubator app with an in-memory SQLite core for capturing, refining, and promoting product ideas."
	/>
	<link rel="icon" href={favicon} />
</svelte:head>

{@render children()}
