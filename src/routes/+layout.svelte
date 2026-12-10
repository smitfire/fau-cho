<script lang="ts">
	import type { Snippet } from "svelte";
	import { page } from "$app/state";

	let { children }: { children: Snippet } = $props();
	let path = $derived(page.url.pathname.slice(1));
</script>

<svelte:head>
	<title>
		{path ? path.charAt(0).toUpperCase() + path.slice(1) : "Index"}
	</title>
</svelte:head>

{@render children()}
