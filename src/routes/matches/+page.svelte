<script>
	import { onMount } from 'svelte';
	import { loadPlayers } from '$lib/playerStorage';
	import { loadTournaments } from '$lib/tournamentStorage';
	import { loadMatches, saveMatches, generateMatchId } from '$lib/matchStorage';
	import MatchTable from '$lib/MatchTable.svelte';

	let players = $state([]);
	let tournaments = $state([]);
	let matches = $state([]);

	onMount(() => {
		players = loadPlayers();
		tournaments = loadTournaments();
		matches = loadMatches();
	});

	function getTournamentPlayers(tournament) {
		return players.filter((player) => tournament.registeredPlayers.includes(player.id));
	}

	function createRandomMatch() {
		if (tournaments.length === 0) return alert('Create a tournament first.');

		const tournament = tournaments[Math.floor(Math.random() * tournaments.length)];
		const pool = getTournamentPlayers(tournament);
		if (pool.length < 2) return alert('A tournament needs at least 2 registered players.');

		const shuffled = [...pool].sort(() => Math.random() - 0.5);
		const [playerA, playerB] = [shuffled[0], shuffled[1]];
		const winner = Math.random() < 0.5 ? playerA : playerB;
		const loser = winner.id === playerA.id ? playerB : playerA;

		const result = {
			id: generateMatchId(),
			tournamentId: tournament.id,
			tournamentName: tournament.name,
			playerA: playerA.id,
			playerB: playerB.id,
			winner: winner.id,
			loser: loser.id,
			date: new Date().toISOString()
		};

		matches = [result, ...matches];
		saveMatches(matches);
	}

	function deleteMatch(id) {
		matches = matches.filter((match) => match.id !== id);
		saveMatches(matches);
	}
</script>

<section class="page-shell">
	<header>
		<div>
			<h1>Matches</h1>
			<p>Generate random pairings and save match results.</p>
		</div>

		<button class="primary-action" onclick={createRandomMatch}>Generate match</button>
	</header>

	<MatchTable {matches} {players} onDelete={deleteMatch} />
</section>

<style>
	.page-shell {
		display: grid;
		gap: 1.5rem;
	}

	header {
		display: flex;
		flex-wrap: wrap;
		justify-content: space-between;
		gap: 1rem;
		align-items: center;
	}

	header h1 {
		margin: 0;
		font-size: 2rem;
	}

	header p {
		margin: 0.5rem 0 0;
		color: #4b5563;
	}

	.primary-action {
		padding: 0.9rem 1.4rem;
		border: none;
		border-radius: 999px;
		font-weight: 700;
		background: #2563eb;
		color: #ffffff;
		cursor: pointer;
	}

	.primary-action:hover {
		background: #1d4ed8;
	}
</style>
