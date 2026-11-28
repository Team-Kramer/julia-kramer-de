<script lang="ts">
	import { onMount, tick } from 'svelte';

	type Responsibility = 'ich' | 'andere' | 'gemeinsam' | 'offen';
	type Task = {
		id: string;
		title: string;
		responsibility: Responsibility;
	};

	const responsibilityLabels: Record<Responsibility, string> = {
		ich: 'Ich',
		andere: 'Andere Person',
		gemeinsam: 'Gemeinsam',
		offen: 'Noch offen'
	};

	let tasks = $state<Task[]>([]);
	let title = $state('');
	let responsibility = $state<Responsibility>('offen');
	let editingId = $state<string | null>(null);
	let titleInput = $state<HTMLInputElement>();
	let formMessage = $state('');

	const storageKey = 'julia-kramer-wochen-last-verteiler';

	onMount(() => {
		const saved = localStorage.getItem(storageKey);
		if (!saved) return;

		try {
			const parsed: unknown = JSON.parse(saved);
			if (Array.isArray(parsed)) {
				tasks = parsed.filter(isTask);
			}
		} catch {
			localStorage.removeItem(storageKey);
		}
	});

	$effect(() => {
		if (typeof localStorage !== 'undefined') {
			localStorage.setItem(storageKey, JSON.stringify(tasks));
		}
	});

	function isTask(value: unknown): value is Task {
		if (!value || typeof value !== 'object') return false;
		const item = value as Partial<Task>;
		return (
			typeof item.id === 'string' &&
			typeof item.title === 'string' &&
			item.title.trim().length > 0 &&
			(item.responsibility === 'ich' ||
				item.responsibility === 'andere' ||
				item.responsibility === 'gemeinsam' ||
				item.responsibility === 'offen')
		);
	}

	function createId() {
		return typeof crypto !== 'undefined' && 'randomUUID' in crypto
			? crypto.randomUUID()
			: `${Date.now()}-${Math.random().toString(16).slice(2)}`;
	}

	async function saveTask() {
		const trimmedTitle = title.trim();
		if (!trimmedTitle) {
			formMessage = 'Bitte gib der Aufgabe einen Titel.';
			await tick();
			titleInput?.focus();
			return;
		}

		if (editingId) {
			tasks = tasks.map((task) =>
				task.id === editingId
					? { ...task, title: trimmedTitle, responsibility }
					: task
			);
			formMessage = 'Aufgabe aktualisiert.';
		} else {
			tasks = [...tasks, { id: createId(), title: trimmedTitle, responsibility }];
			formMessage = 'Aufgabe hinzugefügt.';
		}

		resetForm();
	}

	function editTask(task: Task) {
		editingId = task.id;
		title = task.title;
		responsibility = task.responsibility;
		formMessage = '';
		tick().then(() => titleInput?.focus());
	}

	function removeTask(id: string) {
		const removed = tasks.find((task) => task.id === id);
		tasks = tasks.filter((task) => task.id !== id);
		if (editingId === id) resetForm();
		formMessage = removed ? `„${removed.title}“ entfernt.` : '';
	}

	function resetForm() {
		title = '';
		responsibility = 'offen';
		editingId = null;
	}

	function tasksFor(state: Responsibility) {
		return tasks.filter((task) => task.responsibility === state);
	}
</script>

<svelte:head>
	<title>Wochen-Last-Verteiler – Julia Kramer</title>
	<meta
		name="description"
		content="Ordne Haushaltsaufgaben gemeinsam zu und verschaffe dir einen klaren Blick auf die Woche."
	/>
	<link rel="canonical" href="https://julia-kramer.de/werkzeuge/wochen-last-verteiler/" />
	<meta property="og:title" content="Wochen-Last-Verteiler – Julia Kramer" />
	<meta
		property="og:description"
		content="Ein privates Werkzeug, um Haushaltsaufgaben sichtbar und Verantwortung verteilbar zu machen."
	/>
	<meta property="og:type" content="website" />
</svelte:head>

<section class="tool-page">
	<a class="page-back" href="/werkzeuge/">← Alle Werkzeuge</a>

	<p class="eyebrow">WERKZEUG 02 · FÜR DIESE WOCHE</p>
	<h1>Wochen-Last-Verteiler</h1>
	<p class="content-lede">
		Sammle, was in dieser Woche ansteht, und mach sichtbar, bei wem die Verantwortung gerade liegt.
		Es geht nicht um eine perfekte Aufteilung, sondern um einen gemeinsamen Ausgangspunkt.
	</p>

	<div class="tool-layout">
		<div class="tool-panel task-form-panel">
			<h2>{editingId ? 'Aufgabe bearbeiten' : 'Aufgabe hinzufügen'}</h2>
			<p class="panel-intro">Was soll diese Woche nicht untergehen?</p>

			<form onsubmit={(event) => { event.preventDefault(); saveTask(); }}>
				<div class="form-field">
					<label for="task-title">Aufgabe oder Verantwortung</label>
					<input
						id="task-title"
						bind:this={titleInput}
						bind:value={title}
						type="text"
						placeholder="z. B. Kinderarzttermin vereinbaren"
						autocomplete="off"
						maxlength="120"
						aria-describedby="task-title-hint"
						required
					/>
					<span id="task-title-hint" class="field-hint">Kurz und konkret reicht.</span>
				</div>

				<div class="form-field">
					<label for="task-owner">Verantwortung liegt bei</label>
					<select id="task-owner" bind:value={responsibility}>
						{#each Object.entries(responsibilityLabels) as [value, label]}
							<option value={value}>{label}</option>
						{/each}
					</select>
				</div>

				<div class="form-actions">
					<button class="button button-primary" type="submit">
						{editingId ? 'Änderung speichern' : 'Aufgabe hinzufügen'}
					</button>
					{#if editingId}
						<button class="button button-outline" type="button" onclick={resetForm}>
							Abbrechen
						</button>
					{/if}
				</div>
				<p class="form-message" aria-live="polite">{formMessage}</p>
			</form>

			<p class="quiet-note">Deine Einträge bleiben in diesem Browser und werden nicht übertragen.</p>
		</div>

		<div class="tool-panel summary-panel">
			<div class="summary-heading">
				<div>
					<h2>Deine Woche im Überblick</h2>
					<p class="panel-intro">
						{tasks.length === 0
							? 'Noch keine Aufgaben gesammelt.'
							: `${tasks.length} ${tasks.length === 1 ? 'Aufgabe' : 'Aufgaben'} sichtbar.`}
					</p>
				</div>
				{#if tasks.length > 0}
					<span class="task-count" aria-label={`${tasks.length} Aufgaben`}>{tasks.length}</span>
				{/if}
			</div>

			{#if tasks.length === 0}
				<div class="empty-state">
					<p class="empty-state-title">Der Plan ist noch leer.</p>
					<p>Trag links eine erste Aufgabe ein. Danach kannst du jederzeit nachjustieren.</p>
				</div>
			{:else}
				<div class="distribution" aria-label="Verteilung der Aufgaben">
					{#each Object.entries(responsibilityLabels) as [value, label]}
						{@const state = value as Responsibility}
						<section class:distribution-empty={tasksFor(state).length === 0} class="distribution-group">
							<div class="distribution-group-heading">
								<h3>{label}</h3>
								<span>{tasksFor(state).length}</span>
							</div>
							{#if tasksFor(state).length > 0}
								<ul>
									{#each tasksFor(state) as task}
										<li>
											<span class="task-title">{task.title}</span>
											<span class="task-actions">
												<button
													class="button-quiet"
													type="button"
													aria-label={`„${task.title}“ bearbeiten`}
													onclick={() => editTask(task)}
												>Bearbeiten</button>
												<button
													class="button-quiet button-danger"
													type="button"
													aria-label={`„${task.title}“ entfernen`}
													onclick={() => removeTask(task.id)}
												>Entfernen</button>
											</span>
										</li>
									{/each}
								</ul>
							{:else}
								<p class="group-empty">Noch nichts eingetragen</p>
							{/if}
						</section>
					{/each}
				</div>
			{/if}
		</div>
	</div>
</section>

<style>
	.tool-layout {
		display: grid;
		grid-template-columns: minmax(15rem, 0.78fr) minmax(0, 1.22fr);
		gap: 1rem;
		align-items: start;
	}

	.tool-panel {
		margin-top: 0;
	}

	.tool-panel h2 {
		margin-bottom: 0.35rem;
		font-family: var(--font-serif);
		font-size: 1.45rem;
		letter-spacing: -0.02em;
	}

	.panel-intro {
		margin-bottom: 1.5rem;
		font-size: 0.92rem;
	}

	.form-field {
		display: grid;
		gap: 0.4rem;
		margin-bottom: 1.15rem;
	}

	label {
		color: var(--color-text);
		font-size: 0.88rem;
		font-weight: 650;
	}

	input,
	select {
		width: 100%;
		min-height: 3rem;
		border: 1px solid var(--color-border-strong);
		border-radius: 0.65rem;
		background: var(--color-bg-elevated);
		padding: 0.7rem 0.8rem;
		color: var(--color-text);
		font: inherit;
		font-size: 0.94rem;
	}

	input::placeholder {
		color: var(--color-text-subtle);
		opacity: 1;
	}

	input:focus,
	select:focus {
		border-color: var(--color-primary);
		outline: 3px solid rgb(196 92 62 / 28%);
		outline-offset: 1px;
	}

	.field-hint,
	.form-message {
		color: var(--color-text-subtle);
		font-size: 0.78rem;
	}

	.form-actions {
		display: flex;
		flex-wrap: wrap;
		gap: 0.65rem;
		margin-top: 1.5rem;
	}

	.form-actions .button {
		min-height: 2.85rem;
	}

	.form-message {
		min-height: 1.25rem;
		margin: 0.65rem 0 0;
		color: var(--color-primary);
	}

	.task-form-panel .quiet-note {
		margin-top: 1.5rem;
		padding-top: 1rem;
		border-top: 1px solid var(--color-border);
	}

	.summary-heading {
		display: flex;
		align-items: start;
		justify-content: space-between;
		gap: 1rem;
	}

	.summary-heading .panel-intro {
		margin-bottom: 0;
	}

	.task-count {
		display: grid;
		min-width: 2.2rem;
		height: 2.2rem;
		place-items: center;
		border-radius: 50%;
		background: var(--color-primary-soft);
		color: var(--color-primary);
		font-weight: 650;
	}

	.empty-state {
		margin-top: 1.5rem;
		border: 1px dashed var(--color-border-strong);
		border-radius: 0.75rem;
		background: var(--color-bg);
		padding: 1.4rem;
	}

	.empty-state p:last-child {
		margin-bottom: 0;
		font-size: 0.9rem;
	}

	.empty-state-title {
		margin-bottom: 0.3rem;
		color: var(--color-primary);
		font-family: var(--font-serif);
		font-size: 1.15rem;
	}

	.distribution {
		display: grid;
		gap: 1.25rem;
		margin-top: 1.5rem;
	}

	.distribution-group {
		border-bottom: 1px solid var(--color-border);
		padding-bottom: 1rem;
	}

	.distribution-group:last-child {
		border-bottom: 0;
		padding-bottom: 0;
	}

	.distribution-group-heading {
		display: flex;
		align-items: baseline;
		justify-content: space-between;
		gap: 1rem;
		margin-bottom: 0.45rem;
	}

	.distribution-group-heading h3 {
		margin: 0;
		font-size: 1rem;
		font-weight: 650;
	}

	.distribution-group-heading span {
		color: var(--color-primary);
		font-size: 0.82rem;
		font-weight: 650;
	}

	.distribution-group ul {
		display: grid;
		gap: 0.25rem;
		margin: 0;
		padding: 0;
		list-style: none;
	}

	.distribution-group li {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1rem;
		border-radius: 0.5rem;
		padding: 0.5rem 0;
	}

	.task-title {
		min-width: 0;
		overflow-wrap: anywhere;
		font-size: 0.92rem;
	}

	.task-actions {
		display: flex;
		flex: 0 0 auto;
		gap: 0.2rem;
	}

	.task-actions .button-quiet {
		min-height: 2.25rem;
		padding: 0.35rem;
		font-size: 0.78rem;
	}

	.button-danger {
		color: var(--color-accent);
	}

	.group-empty {
		margin: 0;
		color: var(--color-text-subtle);
		font-size: 0.82rem;
	}

	.distribution-empty {
		opacity: 0.62;
	}

	@media (max-width: 760px) {
		.tool-layout {
			grid-template-columns: 1fr;
		}
	}

	@media (max-width: 620px) {
		.form-actions .button {
			width: auto;
		}

		.distribution-group li {
			align-items: flex-start;
			flex-direction: column;
			gap: 0.15rem;
		}

		.task-actions {
			margin-left: -0.35rem;
		}
	}
</style>
