<script lang="ts">
	import { onMount } from 'svelte';

	type EnergyEntry = {
		id: string;
		date: string;
		energy: number;
		gaveEnergy: string;
		costEnergy: string;
		observation: string;
	};

	const storageKey = 'julia-kramer-energie-tages-protokoll';
	const energyLabels = ['Sehr wenig', 'Wenig', 'Mittel', 'Gut', 'Sehr gut'];

	let entries: EnergyEntry[] = $state([]);
	let editingId: string | null = $state(null);
	let date = $state(today());
	let energy = $state(3);
	let gaveEnergy = $state('');
	let costEnergy = $state('');
	let observation = $state('');
	let errorMessage = $state('');

	function today() {
		return new Date().toISOString().slice(0, 10);
	}

	function formatDate(value: string) {
		return new Intl.DateTimeFormat('de-DE', {
			day: 'numeric',
			month: 'long',
			year: 'numeric'
		}).format(new Date(`${value}T12:00:00`));
	}

	function resetForm() {
		editingId = null;
		date = today();
		energy = 3;
		gaveEnergy = '';
		costEnergy = '';
		observation = '';
		errorMessage = '';
	}

	function saveEntry() {
		if (!date) {
			errorMessage = 'Bitte wähle einen Tag aus.';
			return;
		}

		const entry: EnergyEntry = {
			id: editingId ?? `${Date.now()}-${Math.random().toString(36).slice(2)}`,
			date,
			energy,
			gaveEnergy: gaveEnergy.trim(),
			costEnergy: costEnergy.trim(),
			observation: observation.trim()
		};

		if (editingId) {
			entries = entries.map((item) => (item.id === editingId ? entry : item));
		} else {
			entries = [entry, ...entries];
		}

		persist();
		resetForm();
	}

	function editEntry(entry: EnergyEntry) {
		editingId = entry.id;
		date = entry.date;
		energy = entry.energy;
		gaveEnergy = entry.gaveEnergy;
		costEnergy = entry.costEnergy;
		observation = entry.observation;
		errorMessage = '';
		document.getElementById('energie-form')?.scrollIntoView({ behavior: 'smooth', block: 'start' });
	}

	function deleteEntry(id: string) {
		entries = entries.filter((entry) => entry.id !== id);
		if (editingId === id) resetForm();
		persist();
	}

	function persist() {
		sessionStorage.setItem(storageKey, JSON.stringify(entries));
	}

	onMount(() => {
		const saved = sessionStorage.getItem(storageKey);
		if (!saved) return;

		try {
			const parsed = JSON.parse(saved);
			if (Array.isArray(parsed)) entries = parsed;
		} catch {
			sessionStorage.removeItem(storageKey);
		}
	});

	let average = $derived(
		entries.length ? entries.reduce((sum, entry) => sum + entry.energy, 0) / entries.length : 0
	);
	let highestEnergy = $derived(entries.length ? Math.max(...entries.map((entry) => entry.energy)) : 0);
</script>

<svelte:head>
	<title>Energie-Tages-Protokoll – Julia Kramer</title>
	<meta
		name="description"
		content="Halte fest, was dir Energie gibt und nimmt – als ruhige Beobachtung deines Alltags, nur für dich."
	/>
	<link rel="canonical" href="https://julia-kramer.de/werkzeuge/energie-tages-protokoll/" />
	<meta property="og:title" content="Energie-Tages-Protokoll – Julia Kramer" />
	<meta
		property="og:description"
		content="Ein einfaches Tagesprotokoll für deine Energie – ohne Produktivitätswertung."
	/>
	<meta property="og:type" content="website" />
</svelte:head>

<section class="tool-page energy-tool">
	<a class="page-back" href="/werkzeuge/">← Alle Werkzeuge</a>
	<p class="eyebrow">WERKZEUG 04 · DEINE MOMENTAUFNAHME</p>
	<h1>Energie-Tages-Protokoll</h1>
	<p class="content-lede">
		Ein kurzer Blick zurück: Was hat dich heute getragen, was hat Kraft gekostet? Nicht, um den Tag
		zu bewerten, sondern um dich selbst besser wahrzunehmen.
	</p>

	<div class="energy-layout">
		<form id="energie-form" class="tool-panel energy-form" onsubmit={(event) => { event.preventDefault(); saveEntry(); }}>
			<div class="form-heading">
				<h2>{editingId ? 'Eintrag bearbeiten' : 'Tag festhalten'}</h2>
				{#if editingId}
					<button class="button-quiet" type="button" onclick={resetForm}>Bearbeiten abbrechen</button>
				{/if}
			</div>

			<label class="field-label" for="energy-date">Tag</label>
			<input id="energy-date" class="text-input" type="date" bind:value={date} />

			<fieldset class="energy-fieldset">
				<legend>Wie war deine Energie an diesem Tag?</legend>
				<div class="energy-scale">
					{#each energyLabels as label, index}
						<label class:energy-selected={energy === index + 1} class="energy-option">
							<input type="radio" name="energy" value={index + 1} bind:group={energy} />
							<span>{index + 1}</span>
							<small>{label}</small>
						</label>
					{/each}
				</div>
			</fieldset>

			<label class="field-label" for="gave-energy">Was hat dir Energie gegeben?</label>
			<textarea
				id="gave-energy"
				class="text-input text-area"
				rows="3"
				bind:value={gaveEnergy}
				placeholder="Zum Beispiel: ein ruhiger Morgen, ein Gespräch, Bewegung …"
			></textarea>

			<label class="field-label" for="cost-energy">Was hat Energie gekostet?</label>
			<textarea
				id="cost-energy"
				class="text-input text-area"
				rows="3"
				bind:value={costEnergy}
				placeholder="Zum Beispiel: viele Unterbrechungen, Entscheidungen, Lärm …"
			></textarea>

			<label class="field-label" for="observation">Eine freundliche Beobachtung</label>
			<textarea
				id="observation"
				class="text-input text-area"
				rows="2"
				bind:value={observation}
				placeholder="Was möchtest du dir von diesem Tag merken?"
			></textarea>

			{#if errorMessage}<p class="form-error" role="alert">{errorMessage}</p>{/if}
			<div class="form-actions">
				<button class="button button-primary" type="submit">{editingId ? 'Änderung speichern' : 'Eintrag speichern'} <span aria-hidden="true">→</span></button>
			</div>
			<p class="privacy-note">Deine Einträge bleiben in dieser Browser-Sitzung und werden nicht übertragen.</p>
		</form>

		<aside class="energy-summary" aria-labelledby="summary-heading">
			<h2 id="summary-heading">Dein bisheriger Blick</h2>
			{#if entries.length === 0}
				<div class="empty-state">
					<p>Noch kein Eintrag. Ein Tag muss nicht besonders gewesen sein, um festgehalten zu werden.</p>
				</div>
			{:else}
				<p class="summary-count">{entries.length} {entries.length === 1 ? 'Tag' : 'Tage'} beobachtet</p>
				<div class="summary-stats">
					<div><strong>{average.toFixed(1)}<span>/5</span></strong><small>durchschnittliche Energie</small></div>
					<div><strong>{highestEnergy}<span>/5</span></strong><small>höchster beobachteter Wert</small></div>
				</div>
				<p class="summary-note">
					Das ist keine Bewertung. Es ist nur ein Muster, das sich mit der Zeit zeigen darf.
				</p>
			{/if}
		</aside>
	</div>

	{#if entries.length > 0}
		<section class="saved-entries" aria-labelledby="entries-heading">
			<div class="saved-heading">
				<h2 id="entries-heading">Gespeicherte Tage</h2>
				<p>{entries.length === 1 ? 'Ein Eintrag' : `${entries.length} Einträge`} in dieser Sitzung</p>
			</div>
			<div class="entry-list">
				{#each entries as entry (entry.id)}
					<article class="day-entry">
						<div class="day-entry-top">
							<div><h3>{formatDate(entry.date)}</h3><span class="energy-value">Energie {entry.energy}/5 · {energyLabels[entry.energy - 1]}</span></div>
							<div class="entry-actions">
								<button class="button-quiet" type="button" onclick={() => editEntry(entry)}>Bearbeiten</button>
								<button class="button-quiet delete-button" type="button" onclick={() => deleteEntry(entry.id)}>Löschen</button>
							</div>
						</div>
						<div class="entry-details">
							{#if entry.gaveEnergy}<div><strong>Hat Energie gegeben</strong><p>{entry.gaveEnergy}</p></div>{/if}
							{#if entry.costEnergy}<div><strong>Hat Energie gekostet</strong><p>{entry.costEnergy}</p></div>{/if}
							{#if entry.observation}<div><strong>Beobachtung</strong><p>{entry.observation}</p></div>{/if}
						</div>
					</article>
				{/each}
			</div>
		</section>
	{/if}
</section>

<style>
	.energy-tool h1 { max-width: 20ch; }
	.energy-layout { display: grid; grid-template-columns: minmax(0, 1.15fr) minmax(15rem, 0.85fr); gap: 1rem; align-items: start; }
	.energy-form { margin-top: 0; }
	.form-heading, .saved-heading, .day-entry-top { display: flex; justify-content: space-between; gap: 1rem; align-items: baseline; }
	.form-heading h2, .energy-summary h2, .saved-heading h2 { margin: 0; font-family: var(--font-serif); font-size: 1.45rem; }
	.field-label { display: block; margin-top: 1.35rem; margin-bottom: 0.45rem; color: var(--color-text); font-size: 0.9rem; font-weight: 650; }
	.text-input { width: 100%; border: 1px solid var(--color-border-strong); border-radius: 0.5rem; background: var(--color-bg-elevated); padding: 0.7rem 0.8rem; color: var(--color-text); font: inherit; }
	.text-input:focus { border-color: var(--color-primary); outline: 3px solid rgb(196 92 62 / 35%); outline-offset: 2px; }
	.text-area { min-height: 5rem; resize: vertical; }
	.energy-fieldset { border: 0; margin: 1.7rem 0 0; padding: 0; }
	.energy-fieldset legend { margin-bottom: 0.7rem; color: var(--color-text); font-size: 0.9rem; font-weight: 650; }
	.energy-scale { display: grid; grid-template-columns: repeat(5, 1fr); gap: 0.4rem; }
	.energy-option { display: grid; min-height: 4.2rem; place-items: center; border: 1px solid var(--color-border-strong); border-radius: 0.5rem; background: var(--color-bg-elevated); cursor: pointer; padding: 0.35rem; text-align: center; }
	.energy-option input { position: absolute; opacity: 0; }
	.energy-option span { color: var(--color-primary); font-size: 1.15rem; font-weight: 700; }
	.energy-option small { color: var(--color-text-subtle); font-size: 0.65rem; line-height: 1.1; }
	.energy-option:has(input:focus-visible) { outline: 3px solid var(--color-accent); outline-offset: 3px; }
	.energy-selected { border-color: var(--color-primary); background: var(--color-primary-soft); }
	.form-actions { margin-top: 1.5rem; }
	.privacy-note, .summary-note, .saved-heading p, .summary-count { color: var(--color-text-subtle); font-size: 0.8rem; }
	.privacy-note { margin: 0.8rem 0 0; }
	.form-error { margin: 0.8rem 0 0; color: var(--color-accent); font-size: 0.88rem; }
	.energy-summary { border: 1px solid var(--color-border); border-radius: 1rem; background: var(--color-primary-soft); padding: clamp(1.25rem, 4vw, 2rem); }
	.empty-state { margin-top: 1.5rem; border-top: 1px solid rgb(15 76 92 / 16%); padding-top: 1.2rem; }
	.empty-state p { margin: 0; color: var(--color-text-muted); }
	.summary-count { margin: 1.5rem 0 0; }
	.summary-stats { display: grid; gap: 1rem; margin-top: 1rem; }
	.summary-stats div { border-top: 1px solid rgb(15 76 92 / 16%); padding-top: 0.8rem; }
	.summary-stats strong { display: block; color: var(--color-primary); font-family: var(--font-serif); font-size: 2.2rem; font-weight: 500; line-height: 1; }
	.summary-stats strong span { font-family: var(--font-sans); font-size: 0.9rem; }
	.summary-stats small { color: var(--color-text-muted); }
	.summary-note { margin: 1.5rem 0 0; }
	.saved-entries { margin-top: clamp(3rem, 7vw, 5rem); }
	.saved-heading { align-items: end; border-bottom: 1px solid var(--color-border-strong); padding-bottom: 0.8rem; }
	.saved-heading p { margin: 0; }
	.entry-list { display: grid; gap: 1rem; margin-top: 1rem; }
	.day-entry { border-bottom: 1px solid var(--color-border); padding: 1.2rem 0; }
	.day-entry h3 { margin: 0 0 0.25rem; font-family: var(--font-serif); font-size: 1.3rem; }
	.energy-value { color: var(--color-primary); font-size: 0.82rem; font-weight: 650; }
	.entry-actions { display: flex; gap: 0.4rem; }
	.delete-button { color: var(--color-text-subtle); }
	.entry-details { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.2rem; margin-top: 1rem; }
	.entry-details strong { display: block; color: var(--color-text-subtle); font-size: 0.73rem; font-weight: 650; text-transform: uppercase; letter-spacing: 0.04em; }
	.entry-details p { margin: 0.25rem 0 0; color: var(--color-text-muted); font-size: 0.9rem; }
	@media (max-width: 700px) {
		.energy-layout { grid-template-columns: 1fr; }
		.energy-summary { order: -1; }
		.entry-details { grid-template-columns: 1fr; gap: 0.8rem; }
	}
	@media (max-width: 480px) {
		.energy-scale { gap: 0.2rem; }
		.energy-option { min-height: 3.8rem; }
		.energy-option small { font-size: 0.58rem; }
		.day-entry-top { align-items: flex-start; flex-direction: column; }
	}
</style>
