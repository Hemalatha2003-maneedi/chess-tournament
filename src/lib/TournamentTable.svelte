<script>
	const { tournaments = [], players = [], onEdit, onDelete, onRegister } = $props();
</script>

<div class="table-shell">
	{#if tournaments.length > 0}
		<div class="table-header">
			<div>Name</div>
			<div>Date</div>
			<div>Location</div>
			<div>Players</div>
			<div>Actions</div>
		</div>

		{#each tournaments as tournament}
			<div class="table-row">
				<div>{tournament.name}</div>
				<div>{tournament.date}</div>
				<div>{tournament.location}</div>
				<div>{tournament.registeredPlayers.length}</div>
				<div class="row-actions">
					<button onclick={() => onEdit(tournament)}>Edit</button>
					<button class="secondary" onclick={() => onRegister(tournament)}>Add player</button>
					<button class="danger" onclick={() => onDelete(tournament.id)}>Delete</button>
				</div>
			</div>
		{/each}
	{:else}
		<div class="empty-row">No tournaments added yet.</div>
	{/if}
</div>

<style>
	.table-shell {
		border-radius: 1rem;
		background: #ffffff;
		overflow: hidden;
		box-shadow: 0 6px 18px rgba(15, 23, 42, 0.05);
	}

	.table-header,
	.table-row {
		display: grid;
		grid-template-columns: 2fr 1fr 1.2fr 1fr 2.4fr;
		gap: 0.75rem;
		padding: 1rem 1.25rem;
		align-items: center;
	}

	.table-header {
		font-size: 0.85rem;
		font-weight: 700;
		text-transform: uppercase;
		letter-spacing: 0.05em;
		background: #f3f4f6;
	}

	.table-row {
		border-top: 1px solid #e5e7eb;
	}

	.row-actions {
		display: flex;
		justify-content: flex-end;
		flex-wrap: wrap;
		gap: 0.5rem;
	}

	button {
		padding: 0.55rem 0.9rem;
		border: none;
		border-radius: 999px;
		font-size: 0.9rem;
		font-weight: 700;
		cursor: pointer;
		background: #2563eb;
		color: #ffffff;
	}

	button.secondary {
		background: #6b7280;
	}

	button.danger {
		background: #ef4444;
	}

	.empty-row {
		padding: 2rem;
		text-align: center;
		color: #6b7280;
	}

	@media (max-width: 840px) {
		.table-header,
		.table-row {
			grid-template-columns: 1.8fr 1fr 1fr 1fr;
		}
		.table-row div:nth-child(4) {
			display: none;
		}
	}

	@media (max-width: 620px) {
		.table-header,
		.table-row {
			grid-template-columns: 1fr;
			padding: 1rem;
		}
		.table-row {
			grid-template-columns: 1fr;
			gap: 0.5rem;
		}
		.table-header {
			display: none;
		}
		.row-actions {
			justify-content: flex-start;
		}
	}
</style>
