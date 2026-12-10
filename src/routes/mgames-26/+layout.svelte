<script lang="ts">
	import MGamesHeader from './mgames26-header.svelte';
	import MGamesFooter from './mgames26-footer.svelte';

	let { children } = $props();
</script>

<div class="mgames-layout">
	<MGamesHeader />
	<main class="content">
		{@render children()}
	</main>
	<MGamesFooter />
</div>

<style>
	.mgames-layout {
		min-height: 100dvh;
		display: flex;
		flex-direction: column;
	}

	.content {
		flex: 1;
	}
</style>
