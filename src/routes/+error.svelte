<script lang="ts">
	import { page } from "$app/state";

	const dev = import.meta.env.DEV;
</script>

<style>
	section {
		flex: 1 1 0%;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
	}

	h1, h2 {
		color: #C81E1E;
	}
	h1 {
		margin-top: 0.25rem;
		font-size: 1.5rem;
	}
	h2 {
		font-size: 1.125rem;
	}
</style>

<section>
	<h1>{page.error?.message ?? "Error"}</h1>
	<h2>{page.status}</h2>
</section>

{#if dev}
	<pre>{page.error?.message}</pre>
{/if}
