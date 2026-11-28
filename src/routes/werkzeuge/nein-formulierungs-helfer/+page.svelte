<script lang="ts">
	type Context = 'alltag' | 'arbeit' | 'familie' | 'freundschaft';
	type Tone = 'klar' | 'warm' | 'kurz';

	type Phrase = {
		label: string;
		text: string;
	};

	const contextLabels: Record<Context, string> = {
		alltag: 'Im Alltag',
		arbeit: 'Bei der Arbeit',
		familie: 'In der Familie',
		freundschaft: 'In Freundschaften'
	};

	const toneLabels: Record<Tone, string> = {
		klar: 'Klar und direkt',
		warm: 'Warm und zugewandt',
		kurz: 'Kurz und unkompliziert'
	};

	const contextAlternatives: Record<Context, string> = {
		alltag: 'Bitte plane dafür ohne mich.',
		arbeit: 'Bitte verteile die Aufgabe neu.',
		familie: 'Bitte frag jemand anderen.',
		freundschaft: 'Ich hoffe, du findest eine gute Lösung.'
	};

	let context = $state<Context>('alltag');
	let tone = $state<Tone>('klar');
	let request = $state('');
	let phrases = $state<Phrase[]>([]);
	let selectedIndex = $state(0);
	let feedback = $state('');

	function subject(): string {
		const trimmed = request
			.trim()
			.replace(/[.!?]+$/, '')
			.replace(/^zu\s+/i, '');
		return trimmed ? ` zu ${trimmed}` : '';
	}

	function createPhrases() {
		const topic = subject();
		const name = contextLabels[context].toLowerCase();
		const alternative = contextAlternatives[context];

		if (tone === 'warm') {
			phrases = [
				{
					label: 'Wertschätzend',
					text: `Danke, dass du an mich denkst${topic}. Ich schaffe es diesmal nicht – ich sage deshalb nein.`
				},
				{
					label: 'Mit Verständnis',
					text: `Ich verstehe, dass dir das wichtig ist${topic}. Für mich passt es gerade trotzdem nicht.`
				},
				{
					label: 'Mit Alternative',
					text: `Ich kann das${topic} nicht übernehmen. ${alternative}`
				},
				{
					label: 'Mit Zeit zum Prüfen',
					text: `Das klingt wichtig${topic}. Ich möchte ehrlich sein: In meinem Alltag ist dafür gerade kein Raum.`
				}
			];
		} else if (tone === 'kurz') {
			phrases = [
				{ label: 'Einfach', text: `Nein, das passt für mich${topic} nicht.` },
				{ label: 'Mit Begründung', text: `Ich kann das${topic} gerade nicht übernehmen.` },
				{ label: 'Ohne Diskussion', text: `Danke, aber ich sage${topic} nein.` },
				{ label: 'Für später', text: `Diesmal nicht${topic}. Bitte plane ohne mich.` }
			];
		} else {
			phrases = [
				{ label: 'Klar', text: `Ich kann das${topic} nicht übernehmen. Bitte plane ohne mich.` },
				{ label: 'Mit Grenze', text: `Nein, das passt für mich${topic} nicht. Ich möchte es dabei belassen.` },
				{ label: 'Ohne Rechtfertigung', text: `Ich habe mich entschieden,${topic} nicht zuzusagen.` },
				{ label: 'Mit Alternative', text: `Ich kann das${topic} nicht machen. ${alternative}` }
			];
		}

		selectedIndex = 0;
		feedback = `${phrases.length} Formulierungen für ${name} erstellt.`;
	}

	async function copySelected() {
		const phrase = phrases[selectedIndex]?.text;
		if (!phrase) return;

		try {
			await navigator.clipboard.writeText(phrase);
			feedback = 'Formulierung kopiert – du kannst sie jetzt einfügen.';
		} catch {
			const helper = document.createElement('textarea');
			helper.value = phrase;
			helper.setAttribute('readonly', '');
			helper.style.position = 'fixed';
			helper.style.opacity = '0';
			document.body.appendChild(helper);
			helper.select();
			const copied = document.execCommand('copy');
			helper.remove();
			feedback = copied
				? 'Formulierung kopiert – du kannst sie jetzt einfügen.'
				: 'Kopieren war nicht möglich. Markiere den Satz und kopiere ihn manuell.';
		}
	}
</script>

<svelte:head>
	<title>„Nein“-Formulierungs-Helfer – Julia Kramer</title>
	<meta
		name="description"
		content="Finde respektvolle Formulierungen für ein klares Nein – kostenlos, direkt im Browser und ohne Anmeldung."
	/>
	<link rel="canonical" href="https://julia-kramer.de/werkzeuge/nein-formulierungs-helfer/" />
	<meta property="og:title" content="„Nein“-Formulierungs-Helfer – Julia Kramer" />
	<meta
		property="og:description"
		content="Respektvolle Satzanfänge für deine Grenzen – ohne Anmeldung und ohne Bewertung."
	/>
	<meta property="og:type" content="website" />
</svelte:head>

<section class="tool-page no-helper">
	<a class="page-back" href="/werkzeuge/">← Alle Werkzeuge</a>
	<p class="eyebrow">WERKZEUG 05 · DIREKT NUTZBAR</p>
	<h1>„Nein“ sagen, ohne dich zu verbiegen.</h1>
	<p class="content-lede">
		Ein klares Nein muss nicht hart klingen. Wähle den Rahmen und den Ton, der zu dir passt. Du
		bekommst mehrere Satzvorschläge, die du direkt übernehmen oder anpassen kannst.
	</p>

	<div class="tool-panel">
		<div class="no-helper-fields">
			<label>
				<span>Worum geht es?</span>
				<select bind:value={context}>
					{#each Object.entries(contextLabels) as [value, label]}
						<option value={value}>{label}</option>
					{/each}
				</select>
			</label>

			<label>
				<span>Wie soll es klingen?</span>
				<select bind:value={tone}>
					{#each Object.entries(toneLabels) as [value, label]}
						<option value={value}>{label}</option>
					{/each}
				</select>
			</label>

			<label class="no-helper-request">
				<span>Optional: Wozu möchtest du Nein sagen?</span>
				<input
					bind:value={request}
					type="text"
					placeholder="z. B. zu einer zusätzlichen Aufgabe"
					maxlength="120"
				/>
				<small>Ein paar Worte reichen. Deine Eingabe bleibt in diesem Browser.</small>
			</label>
		</div>

		<button class="button button-primary no-helper-generate" type="button" onclick={createPhrases}>
			Formulierungen finden <span aria-hidden="true">→</span>
		</button>
	</div>

	{#if phrases.length === 0}
		<div class="no-helper-empty" role="status">
			<p class="card-index">DEIN AUSGANGSPUNKT</p>
			<h2>Noch kein Satz gefunden.</h2>
			<p>
				Wähle oben einen Ton und klicke auf „Formulierungen finden“. Wenn du magst, ergänze den
				konkreten Anlass – du kannst ihn auch einfach offen lassen.
			</p>
		</div>
	{:else}
		<section class="no-helper-results" aria-labelledby="results-heading">
			<div class="no-helper-results-heading">
				<div>
					<p class="eyebrow">DEINE VORSCHLÄGE</p>
					<h2 id="results-heading">Nimm, was sich nach dir anhört.</h2>
				</div>
				<p class="no-helper-feedback" role="status" aria-live="polite">{feedback}</p>
			</div>

			<div class="no-helper-list">
				{#each phrases as phrase, index}
					<article class:selected={selectedIndex === index} class="no-helper-phrase">
						<p class="card-index">{phrase.label}</p>
						<p>{phrase.text}</p>
						<button
							class="button button-outline"
							type="button"
							aria-pressed={selectedIndex === index}
							onclick={() => {
								selectedIndex = index;
								feedback = 'Formulierung ausgewählt.';
							}}
						>
							{selectedIndex === index ? 'Ausgewählt' : 'Auswählen'}
						</button>
					</article>
				{/each}
			</div>

			<div class="no-helper-copy">
				<p>Ausgewählt: <strong>{phrases[selectedIndex]?.text}</strong></p>
				<button class="button button-primary" type="button" onclick={copySelected}>
					Satz kopieren <span aria-hidden="true">↗</span>
				</button>
			</div>
		</section>
	{/if}

	<p class="no-helper-note">
		Ein Nein braucht keine lange Erklärung. Du darfst freundlich sein und trotzdem bei deiner Grenze
		bleiben.
	</p>
</section>

<style>
	.no-helper-fields {
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: 1.25rem 1rem;
	}

	.no-helper-fields label {
		display: grid;
		gap: 0.45rem;
		color: var(--color-text);
		font-size: 0.9rem;
		font-weight: 650;
	}

	.no-helper-fields select,
	.no-helper-fields input {
		width: 100%;
		min-height: 2.9rem;
		border: 1px solid var(--color-border-strong);
		border-radius: 0.55rem;
		background: var(--color-bg-elevated);
		padding: 0.65rem 0.75rem;
		color: var(--color-text);
		font: inherit;
		font-weight: 400;
	}

	.no-helper-fields small {
		color: var(--color-text-subtle);
		font-size: 0.78rem;
		font-weight: 400;
	}

	.no-helper-request {
		grid-column: 1 / -1;
	}

	.no-helper-generate {
		margin-top: 1.5rem;
	}

	.no-helper-empty {
		margin-top: 2rem;
		border: 1px dashed var(--color-border-strong);
		border-radius: 1rem;
		background: var(--color-bg-subtle);
		padding: clamp(1.25rem, 4vw, 2rem);
	}

	.no-helper-empty h2,
	.no-helper-results h2 {
		margin: 0 0 0.65rem;
		font-family: var(--font-serif);
		font-size: clamp(1.5rem, 3vw, 2.1rem);
		letter-spacing: -0.025em;
	}

	.no-helper-empty p:last-child {
		max-width: 42rem;
		margin-bottom: 0;
	}

	.no-helper-results {
		margin-top: 3.25rem;
	}

	.no-helper-results-heading {
		display: flex;
		align-items: end;
		justify-content: space-between;
		gap: 2rem;
		margin-bottom: 1.25rem;
	}

	.no-helper-results-heading .eyebrow {
		margin-bottom: 0.65rem;
	}

	.no-helper-feedback {
		max-width: 19rem;
		margin-bottom: 0.25rem;
		color: var(--color-text-subtle);
		font-size: 0.84rem;
		text-align: right;
	}

	.no-helper-list {
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: 1rem;
	}

	.no-helper-phrase {
		display: flex;
		flex-direction: column;
		align-items: flex-start;
		border: 1px solid var(--color-border);
		border-radius: 1rem;
		background: var(--color-bg-elevated);
		padding: 1.25rem;
		transition:
			border-color 160ms ease-out,
			background-color 160ms ease-out;
	}

	.no-helper-phrase.selected {
		border-color: var(--color-primary);
		background: var(--color-primary-soft);
	}

	.no-helper-phrase .card-index {
		margin-bottom: 0.75rem;
	}

	.no-helper-phrase > p:not(.card-index) {
		flex: 1;
		margin-bottom: 1.25rem;
		font-family: var(--font-serif);
		font-size: 1.18rem;
		line-height: 1.45;
	}

	.no-helper-phrase .button {
		min-height: 2.5rem;
		padding: 0.5rem 0.8rem;
		font-size: 0.82rem;
	}

	.no-helper-copy {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1.5rem;
		margin-top: 1.25rem;
		border-top: 1px solid var(--color-border);
		padding-top: 1.25rem;
	}

	.no-helper-copy p {
		margin: 0;
		color: var(--color-text-muted);
		font-size: 0.9rem;
	}

	.no-helper-copy strong {
		color: var(--color-text);
		font-family: var(--font-serif);
		font-size: 1rem;
		font-weight: 500;
	}

	.no-helper-note {
		max-width: 43rem;
		margin: 2.5rem auto 0;
		color: var(--color-text-subtle);
		font-size: 0.88rem;
		text-align: center;
	}

	@media (max-width: 620px) {
		.no-helper-fields,
		.no-helper-list {
			grid-template-columns: 1fr;
		}

		.no-helper-results-heading,
		.no-helper-copy {
			align-items: flex-start;
			flex-direction: column;
			gap: 0.75rem;
		}

		.no-helper-feedback {
			max-width: none;
			text-align: left;
		}

		.no-helper-copy .button {
			width: 100%;
		}
	}
</style>
