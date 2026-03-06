<script lang="ts">
	import Logo from '../components/template/Logo.svelte';
	import './layout.css';

	let { children } = $props();
</script>

<Logo />
{@render children()}
