<script lang="ts">
	import ArrowUpRightIcon from 'phosphor-svelte/lib/ArrowUpRightIcon';
</script>
<svelte:head>
	<title>ServerlessMC · Alex Cowgill</title>
	<meta name="description" content="ServerlessMC, private Minecraft Java worlds that wake when someone joins and sleep when everyone leaves." />
</svelte:head>
<div class="prose">
	<h1>ServerlessMC</h1>
	<div class="project-tags" aria-label="Technologies"><span class="badge">TypeScript</span><span class="badge">Svelte</span><span class="badge">Effect</span><span class="badge">Convex</span><span class="badge">Bun</span></div>
	<p>ServerlessMC hosts private Minecraft Java worlds that wake when someone joins and sleep when everyone leaves.</p>
	<p>A gateway routes Minecraft connections to workers that run each world on demand. Worlds are checkpointed and backed up to object storage, and the dashboard lets you manage them and share a live map.</p>
	<h2>Links</h2>
	<ul class="project-links">
		<li><a href="https://serverlessmc.com/">Website<ArrowUpRightIcon size={15} aria-hidden="true" /></a></li>
	</ul>
</div>
