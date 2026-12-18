<script lang="ts">
	import ArrowUpRightIcon from 'phosphor-svelte/lib/ArrowUpRightIcon';
</script>
<svelte:head>
	<title>Tumbler · Alex Cowgill</title>
	<meta name="description" content="Tumbler, my open-source TypeScript library for reading, rendering and editing Word, Excel, PowerPoint and PDF files in the browser." />
</svelte:head>
<div class="prose">
	<h1>Tumbler</h1>
	<div class="project-tags" aria-label="Technologies"><span class="badge">TypeScript</span><span class="badge">Svelte</span><span class="badge">OOXML</span><span class="badge">PDF</span><span class="badge">ProseMirror</span><span class="badge">Yjs</span><span class="badge">Open Source</span></div>
	<p>Tumbler is my open-source TypeScript library for reading, rendering and editing Word documents, spreadsheets, PowerPoint presentations and PDFs in the browser.</p>
	<p>It edits the files directly, so there's no hosted Office editor or PDF conversion behind it. Use the headless packages with your own interface, add the included Svelte components, or run document operations from the command line.</p>
	<h2>Formats</h2>
	<ul>
		<li><strong>Word</strong>: render pages, edit and format text, and move and resize drawings.</li>
		<li><strong>Excel</strong>: render a virtualized grid, edit cells, calculate formulas and format ranges.</li>
		<li><strong>PowerPoint</strong>: edit text and tables, and format, move, resize and rotate shapes.</li>
		<li><strong>PDF</strong>: render pages, edit text, annotate, search and assemble pages.</li>
	</ul>
	<p>Edits keep the parts of a file Tumbler doesn't understand, and come with undo, redo and real-time collaboration.</p>
	<h2>Packages</h2>
	<p>Tumbler is split into 13 packages, from low-level OOXML and ZIP handling up to formula calculation, chart layout, ink, Markdown and a Bun CLI, so you only install what you need.</p>
	<h2>Links</h2>
	<ul class="project-links">
		<li><a href="https://oss.kryptonote.com/">Documentation<ArrowUpRightIcon size={15} aria-hidden="true" /></a></li>
		<li><a href="https://oss.kryptonote.com/playground">Playground<ArrowUpRightIcon size={15} aria-hidden="true" /></a></li>
		<li><a href="https://github.com/Kryptonote-Labs/Tumbler">GitHub<ArrowUpRightIcon size={15} aria-hidden="true" /></a></li>
	</ul>
</div>
