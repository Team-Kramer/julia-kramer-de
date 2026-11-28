<script lang="ts">
	import { tick } from 'svelte';

	type Answer = 'ich' | 'gemeinsam' | 'andere' | 'unklar';

	type Question = {
		id: string;
		question: string;
		hint: string;
		options: { value: Answer; label: string; detail: string }[];
	};

	const questions: Question[] = [
		{
			id: 'information',
			question: 'Wer hat die Informationen, die für diese Entscheidung nötig sind?',
			hint: 'Nicht, wer am Ende gefragt wird – wer könnte die Lage am besten einschätzen?',
			options: [
				{ value: 'ich', label: 'Ich', detail: 'Die Informationen liegen überwiegend bei mir.' },
				{
					value: 'gemeinsam',
					label: 'Wir gemeinsam',
					detail: 'Wir brauchen ein kurzes gemeinsames Bild.'
				},
				{
					value: 'andere',
					label: 'Jemand anderes',
					detail: 'Eine andere Person kennt die Details besser.'
				},
				{ value: 'unklar', label: 'Noch unklar', detail: 'Das müsste zuerst herausgefunden werden.' }
			]
		},
		{
			id: 'consequence',
			question: 'Wessen Alltag ist von der Entscheidung am stärksten betroffen?',
			hint: 'Betroffen sein und entscheiden müssen sind nicht automatisch dasselbe.',
			options: [
				{ value: 'ich', label: 'Mein Alltag', detail: 'Die Folgen landen vor allem bei mir.' },
				{
					value: 'gemeinsam',
					label: 'Unser Alltag',
					detail: 'Die Folgen verteilen sich auf mehrere Personen.'
				},
				{
					value: 'andere',
					label: 'Der Alltag einer anderen Person',
					detail: 'Jemand anderes trägt die unmittelbaren Folgen.'
				},
				{ value: 'unklar', label: 'Noch unklar', detail: 'Die Folgen sind noch nicht absehbar.' }
			]
		},
		{
			id: 'responsibility',
			question: 'Wer sollte die Entscheidung anschließend auch umsetzen und nachhalten?',
			hint: 'Verantwortung bedeutet: entscheiden, den Anfang machen und den Faden behalten.',
			options: [
				{ value: 'ich', label: 'Ich kann das übernehmen', detail: 'Ich habe Kapazität und möchte es führen.' },
				{
					value: 'gemeinsam',
					label: 'Wir teilen es bewusst',
					detail: 'Wir legen fest, wer welchen Teil übernimmt.'
				},
				{
					value: 'andere',
					label: 'Eine andere Person',
					detail: 'Die Umsetzung sollte bei jemand anderem liegen.'
				},
				{ value: 'unklar', label: 'Das müssen wir klären', detail: 'Die Zuständigkeit ist bisher offen.' }
			]
		},
		{
			id: 'pressure',
			question: 'Was macht die Entscheidung gerade schwer?',
			hint: 'Diese Antwort ist kein Urteil. Sie zeigt, welche Art von Entlastung jetzt helfen kann.',
			options: [
				{ value: 'ich', label: 'Ich habe zu viel im Kopf', detail: 'Eine klare Abgrenzung würde entlasten.' },
				{
					value: 'gemeinsam',
					label: 'Uns fehlt ein gemeinsamer Rahmen',
					detail: 'Ein kurzer Termin oder eine klare Absprache wäre hilfreich.'
				},
				{
					value: 'andere',
					label: 'Die Entscheidung liegt nicht bei mir',
					detail: 'Ich brauche eine Übergabe oder ein klares Nein.'
				},
				{ value: 'unklar', label: 'Ich kann es noch nicht greifen', detail: 'Ein kleiner Klärungsschritt ist genug.' }
			]
		}
	];

	let step: 'intro' | 'questions' | 'result' = $state('intro');
	let current = $state(0);
	let answers = $state<Record<string, Answer>>({});
	let introHeading = $state<HTMLHeadingElement>();
	let questionHeading = $state<HTMLHeadingElement>();
	let resultHeading = $state<HTMLHeadingElement>();

	const selected = $derived(answers[questions[current].id]);
	const progress = $derived(current + 1);
	const isLastQuestion = $derived(current === questions.length - 1);

	function optionFor(id: string) {
		const answer = answers[id];
		return questions.find((question) => question.id === id)?.options.find((option) => option.value === answer);
	}

	function recommendation() {
		const values = Object.values(answers);
		if (values.filter((value) => value === 'unklar').length >= 2) {
			return {
				title: 'Erst klären, dann entscheiden',
				responsibility:
					'Die Verantwortung liegt gerade nicht sinnvoll bei einer einzelnen Person. Kläre zuerst, wer die Informationen hat und wer die Folgen trägt.',
				next: 'Schreibe eine kurze Frage auf: „Wer kann diese Entscheidung mit den nötigen Informationen treffen?“ und stelle sie an die passende Person.'
			};
		}
		if (values.includes('andere') && !values.includes('ich')) {
			return {
				title: 'Abgeben ist hier ein guter nächster Schritt',
				responsibility:
					'Du musst diese Entscheidung nicht stellvertretend tragen. Übergib sie an die Person, die näher am Thema oder an den Folgen ist.',
				next: 'Formuliere eine konkrete Übergabe: „Ich gebe das an dich, weil … Bitte entscheide bis …“'
			};
		}
		if (values.filter((value) => value === 'gemeinsam').length >= 2) {
			return {
				title: 'Gemeinsam entscheiden – mit klarer Zuständigkeit',
				responsibility:
					'Die Entscheidung darf gemeinsam besprochen werden. Danach sollte trotzdem eine Person sichtbar den nächsten Schritt und das Nachhalten übernehmen.',
				next: 'Vereinbare 15 Minuten und beendet das Gespräch mit einem Satz: „Du entscheidest – ich übernehme …“'
			};
		}
		return {
			title: 'Du kannst den nächsten Schritt führen',
			responsibility:
				'Die Antworten sprechen dafür, dass du die Entscheidung gut überblickst. Das heißt nicht, dass du alles allein tragen musst.',
			next: 'Treffe eine vorläufige Entscheidung und teile sie mit: Was gilt ab wann, und wer muss davon wissen?'
		};
	}

	async function focus(element: 'intro' | 'question' | 'result') {
		await tick();
		({ intro: introHeading, question: questionHeading, result: resultHeading }[element])?.focus();
	}

	async function start() {
		step = 'questions';
		current = 0;
		await focus('question');
	}

	async function next() {
		if (!selected) return;
		if (isLastQuestion) {
			step = 'result';
			await focus('result');
			return;
		}
		current += 1;
		await focus('question');
	}

	async function back() {
		if (current === 0) {
			step = 'intro';
			await focus('intro');
			return;
		}
		current -= 1;
		await focus('question');
	}

	async function restart() {
		answers = {};
		current = 0;
		step = 'intro';
		await focus('intro');
	}
</script>

<svelte:head>
	<title>Entscheidungs-Filter – Julia Kramer</title>
	<meta
		name="description"
		content="Ein ruhiger Entscheidungs-Filter: Kläre, wer entscheiden, umsetzen und den nächsten Schritt führen sollte."
	/>
	<link rel="canonical" href="https://julia-kramer.de/werkzeuge/entscheidungs-filter/" />
	<meta property="og:title" content="Entscheidungs-Filter – Julia Kramer" />
	<meta
		property="og:description"
		content="Ein paar gute Fragen für Entscheidungen, die vielleicht gar nicht allein bei dir liegen."
	/>
	<meta property="og:type" content="website" />
</svelte:head>

<section class="tool-page">
	<a class="page-back" href="/werkzeuge/">← Alle Werkzeuge</a>

	{#if step === 'intro'}
		<p class="eyebrow">WERKZEUG 03 · CA. 3 MINUTEN</p>
		<h1 bind:this={introHeading} tabindex="-1">Entscheidungs-Filter</h1>
		<p class="content-lede">
			Manche Entscheidungen fühlen sich wie deine an, nur weil du sie zuerst bemerkst. Dieser
			Filter hilft dir, Verantwortung ruhig zu sortieren.
		</p>
		<div class="tool-panel">
			<p>
				Beantworte vier kurze Fragen. Am Ende bekommst du eine Orientierung, wer den nächsten
				Schritt führen könnte – ohne dass daraus eine neue Pflicht für dich wird.
			</p>
			<div class="tool-disclaimer">
				<strong>Nur für dich:</strong> Deine Antworten bleiben in diesem Browserfenster. Sie werden
				nicht übertragen oder gespeichert. Das Ergebnis ist eine Gesprächshilfe, keine feste Regel.
			</div>
			<div class="tool-intro-actions">
				<button class="button button-primary" type="button" onclick={start}>
					Fragen starten <span aria-hidden="true">→</span>
				</button>
			</div>
		</div>
	{:else if step === 'questions'}
		<p class="eyebrow">WERKZEUG 03 · DEINE KLÄRUNG</p>
		<h1 class="visually-hidden" bind:this={questionHeading} tabindex="-1">Entscheidungs-Filter: Fragen</h1>
		<div class="tool-panel">
			<div class="check-progress" aria-label={`Fortschritt: Frage ${progress} von ${questions.length}`}>
				<div class="check-progress-label">
					<span>Frage {progress} von {questions.length}</span>
					<span>{Math.round((progress / questions.length) * 100)} %</span>
				</div>
				<progress value={progress} max={questions.length}>{progress} von {questions.length}</progress>
			</div>

			<form onsubmit={(event) => { event.preventDefault(); next(); }}>
				<fieldset class="answer-group">
					<legend>{questions[current].question}</legend>
					<p class="question-hint">{questions[current].hint}</p>
					<div class="answer-scale answer-scale-filter">
						{#each questions[current].options as option}
							<label class:answer-option-selected={selected === option.value} class="answer-option answer-option-wide">
								<input
									type="radio"
									name={questions[current].id}
									value={option.value}
									checked={selected === option.value}
									onchange={() => (answers[questions[current].id] = option.value)}
								/>
								<span>
									<strong>{option.label}</strong>
									<small>{option.detail}</small>
								</span>
							</label>
						{/each}
					</div>
				</fieldset>
				<p class="answer-required-hint" aria-live="polite">
					{#if !selected}Wähle eine Antwort, um weiterzugehen.{/if}
				</p>
				<div class="check-actions">
					<button class="button-quiet" type="button" onclick={back}>← Zurück</button>
					<button class="button button-primary" type="submit" disabled={!selected}>
						{isLastQuestion ? 'Ergebnis ansehen' : 'Weiter'} <span aria-hidden="true">→</span>
					</button>
				</div>
			</form>
		</div>
	{:else}
		<p class="eyebrow">WERKZEUG 03 · DEINE ORIENTIERUNG</p>
		<h1 bind:this={resultHeading} tabindex="-1">{recommendation().title}</h1>
		<div class="tool-panel result-panel" aria-live="polite">
			<p class="result-intro">Deine Antworten sind eine Momentaufnahme. Nimm davon nur mit, was sich stimmig anfühlt.</p>
			<div class="result-list">
				<div class="dimension-result">
					<p class="card-index">VERANTWORTUNG</p>
					<p>{recommendation().responsibility}</p>
				</div>
				<div class="dimension-result">
					<p class="card-index">NÄCHSTER KLEINER SCHRITT</p>
					<p>{recommendation().next}</p>
				</div>
			</div>
			<details class="result-details">
				<summary>Meine Antworten ansehen</summary>
				<ul>
					{#each questions as question}
						<li><strong>{question.question}</strong><span>{optionFor(question.id)?.label}</span></li>
					{/each}
				</ul>
			</details>
			<div class="check-actions result-actions">
				<button class="button-quiet" type="button" onclick={restart}>Neu starten</button>
				<a class="button button-primary" href="/werkzeuge/">Alle Werkzeuge <span aria-hidden="true">→</span></a>
			</div>
		</div>
	{/if}
</section>

<style>
	.question-hint {
		margin-top: -0.75rem;
		margin-bottom: 1.5rem;
		font-size: 0.92rem;
	}

	.answer-scale-filter {
		grid-template-columns: repeat(2, minmax(0, 1fr));
	}

	.answer-option-wide {
		min-height: 5.2rem;
		place-items: start;
		padding: 0.9rem 1rem;
		text-align: left;
	}

	.answer-option-wide span {
		display: grid;
		gap: 0.25rem;
	}

	.answer-option-wide small {
		color: var(--color-text-subtle);
		font-size: 0.78rem;
		font-weight: 400;
		line-height: 1.4;
	}

	.answer-option-wide.answer-option-selected small {
		color: rgb(255 255 255 / 82%);
	}

	.result-intro {
		max-width: 38rem;
	}

	.result-details {
		margin-top: 2rem;
		border-top: 1px solid var(--color-border);
		padding-top: 1rem;
	}

	.result-details summary {
		color: var(--color-primary);
		cursor: pointer;
		font-weight: 600;
	}

	.result-details ul {
		display: grid;
		gap: 1rem;
		margin: 1rem 0 0;
		padding-left: 1.2rem;
	}

	.result-details li {
		padding-left: 0.25rem;
	}

	.result-details li strong,
	.result-details li span {
		display: block;
	}

	.result-details li span {
		color: var(--color-text-muted);
	}

	.result-actions {
		justify-content: flex-start;
	}

	.result-actions a {
		text-decoration: none;
	}

	@media (max-width: 38rem) {
		.answer-scale-filter {
			grid-template-columns: 1fr;
		}

		.result-actions {
			align-items: stretch;
			flex-direction: column-reverse;
		}

		.result-actions .button {
			justify-content: center;
		}
	}
</style>
