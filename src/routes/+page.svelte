<script lang="ts">
	import ArrowRightIcon from 'phosphor-svelte/lib/ArrowRightIcon';
	import ArrowUpRightIcon from 'phosphor-svelte/lib/ArrowUpRightIcon';
	import CubeIcon from 'phosphor-svelte/lib/CubeIcon';
	import PencilSimpleLineIcon from 'phosphor-svelte/lib/PencilSimpleLineIcon';
	import WrenchIcon from 'phosphor-svelte/lib/WrenchIcon';

	const sections = [
		{ href: '/projects/', title: 'Projects', description: "Things I've built, from Kryptonote to Minecraft servers.", icon: CubeIcon },
		{ href: '/writing/', title: 'Writing', description: "Notes on what I'm building and learning.", icon: PencilSimpleLineIcon },
		{ href: '/tools/', title: 'Tools', description: 'Small utilities I made for myself.', icon: WrenchIcon }
	];

	// Linked straight to each product's site so the home page passes them link equity.
	const products = [
		{ href: 'https://serverlessmc.com/', title: 'ServerlessMC', logo: '/logos/serverlessmc.svg', description: 'Instant startup Minecraft servers.' },
		{ href: 'https://www.kryptonote.com/', title: 'Kryptonote', logo: '/logos/kryptonote.svg', description: 'The workspace that works with you.' }
	];
</script>
<svelte:head><title>Alex Cowgill</title></svelte:head>
<div class="prose">
	<h1>Hi, I'm Alex.</h1>
	<p>I'm a fullstack developer building software for humans and their agents.</p>
</div>
<nav class="section-cards" aria-label="Sections">
	{#each sections as { href, title, description, icon: Icon } (href)}
		<a class="section-card" {href}>
			<div class="section-card-title"><Icon size={18} aria-hidden="true" /><span class="section-card-name">{title}</span><ArrowRightIcon size={16} aria-hidden="true" /></div>
			<p>{description}</p>
		</a>
	{/each}
</nav>
<h2>I built</h2>
<div class="section-cards section-cards-products">
	{#each products as { href, title, logo, description } (href)}
		<a class="section-card" {href} target="_blank" rel="noopener">
			<div class="section-card-title"><img class="section-card-logo" src={logo} alt="" width="18" height="18" /><span class="section-card-name">{title}</span><ArrowUpRightIcon size={16} aria-hidden="true" /></div>
			<p>{description}</p>
		</a>
	{/each}
</div>
