<script lang="ts">
	import Seo from "$lib/components/Seo.svelte";

	// Under maintenance. The page itself is in $lib/components/Minors.svelte,
	// untouched. It isn't imported here, so none of it (or the minors data)
	// ships. To bring it back, import Minors from that file here, render
	// <Minors /> as this page's only markup, and uncomment the Minors card on /.
</script>

<Seo
	title="Minors"
	description="The minors guide is under maintenance and will be back soon."
	image="minors"
/>

<svelte:head>
	<meta name="robots" content="noindex" />
</svelte:head>

<main class="empty">
	<div class="empty-inner">
		<span class="empty-badge" aria-hidden="true">
			<svg
				class="empty-icon"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="1.5"
				stroke-linecap="round"
				stroke-linejoin="round"
			>
				<path
					d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"
				/>
			</svg>
		</span>
		<h1>Minors</h1>
		<p class="empty-msg">
			The minors guide is under maintenance. It'll be back soon.
		</p>
		<a href="/" class="btn secondary">← Home</a>
	</div>
</main>

<style>
	.empty {
		flex: 1;
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 4rem 1.5rem;
	}

	.empty-inner {
		text-align: center;
		max-width: 420px;
	}

	.empty-badge {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		width: 56px;
		height: 56px;
		border: 1px solid var(--border);
		border-radius: 14px;
		background: var(--bg-input);
		color: var(--text);
	}

	.empty-icon {
		width: 26px;
		height: 26px;
	}

	.empty-inner h1 {
		margin-top: 1rem;
		font-size: 1.75rem;
		font-weight: 700;
		letter-spacing: -0.02em;
	}

	.empty-msg {
		margin: 0.75rem 0 1.75rem;
		color: var(--text-secondary);
		font-size: 1rem;
	}

	.btn.secondary {
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
		padding: 0.6rem 1rem;
		font-size: 0.85rem;
		font-weight: 500;
		border-radius: var(--radius);
		border: 1px solid var(--border);
		background: var(--bg-card);
		color: var(--text);
		text-decoration: none;
		transition:
			background 0.15s,
			border-color 0.15s;
	}

	.btn.secondary:hover {
		background: var(--bg-hover);
		border-color: var(--border-hover);
	}
</style>
