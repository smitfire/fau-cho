<script lang="ts">
	import { a } from "./example";

	let { dest = "world" }: { dest?: string } = $props();
</script>

<style>
	.centerer {
		flex: 1 1 0%;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
	}
</style>

<div class="centerer">
	<h1>Hello {dest}, magic number is {a}</h1>
</div>
