<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

<script lang="ts">
    import PlaygroundShell from '@farhnkrnapratma/docs-ui/layout/PlaygroundShell.svelte';
    import CodeEditor from '@mdrs/editor/CodeEditor.svelte';
    import { onMount } from 'svelte';
    import Brand from '#lib/Brand.svelte';
    import { encodeSource, type Failure, type Rendered, runRender, sharedSource } from '#lib/playground.ts';
    import { pageTitle, siteName, siteUrl } from '#lib/site.ts';
    import example from '../../../content/playground.mmd?raw';
    import samples from '../../../content/samples.json';

    type Engine = { render: (source: string, options: object) => Rendered };

    const sampleTypes = Object.keys(samples);

    let engine = $state<Engine>();
    let loadError = $state('');
    let code = $state(example.trimEnd());
    let sample = $state('');
    let fontSize = $state(16);
    let maxWidth = $state(0);
    let padding = $state(8);
    let autoDirection = $state(false);
    let svg = $state('');
    let summary = $state('');
    let failure = $state<Failure | null>(null);
    let notice = $state('');

    onMount(() => {
        try {
            code = sharedSource(location.hash) ?? code;
        } catch {
            notice = 'The shared link could not be read.';
        }
        import('@farhnkrnapratma/pelers/lazy')
            .then(async lib => {
                await lib.load();
                engine = lib as unknown as Engine;
            })
            .catch((error: unknown) => {
                loadError = error instanceof Error ? error.message : String(error);
            });
    });

    $effect(() => {
        const lib = engine;
        if (!lib) return;
        const text = code;
        const options = { fontSize, padding, maxWidth, autoDirection };
        const timer = setTimeout(() => {
            const outcome = runRender(lib.render, text, options);
            if (outcome.ok) {
                svg = outcome.svg;
                summary = outcome.summary;
                failure = null;
            } else {
                failure = outcome.failure;
            }
            history.replaceState(history.state, '', `#code=${encodeSource(text)}`);
        }, 120);
        return () => clearTimeout(timer);
    });

    function pickSample() {
        if (sample) code = samples[sample as keyof typeof samples];
    }

    function flash(text: string) {
        notice = text;
        setTimeout(() => (notice = ''), 1500);
    }

    async function copy(text: string, done: string) {
        try {
            await navigator.clipboard.writeText(text);
            flash(done);
        } catch {
            flash('Copying is not allowed here.');
        }
    }

    function download() {
        const url = URL.createObjectURL(new Blob([svg], { type: 'image/svg+xml' }));
        const link = document.createElement('a');
        link.href = url;
        link.download = 'diagram.svg';
        link.click();
        URL.revokeObjectURL(url);
    }

    const field = 'rounded-md border border-line bg-surface px-2 py-1';
    const button =
        'rounded-md border border-line px-2 py-1 hover:bg-surface-subtle disabled:cursor-not-allowed disabled:opacity-50';
</script>

<svelte:head>
    <title>{pageTitle('Playground')}</title>
    <meta
        name="description"
        content="Render Mermaid diagrams to SVG in the browser with Pelers." />
    <link
        rel="canonical"
        href="{siteUrl}/playground" />
</svelte:head>

<PlaygroundShell
    sourceLabel="Mermaid"
    outputLabel="SVG"
    storageKey="pelers-playground-split">
    {#snippet header()}
        <a
            href="/"
            aria-label="{siteName} home"
            class="flex shrink-0 items-center"><Brand size="1.4em" /></a>
        <h1 class="sr-only">{siteName} playground</h1>
        <div class="flex flex-wrap items-center gap-3 text-sm">
            <label class="flex items-center gap-1.5">
                <span class="text-fg-muted">Example</span>
                <select
                    bind:value={sample}
                    onchange={pickSample}
                    class={field}>
                    <option value="">Choose a type</option>
                    {#each sampleTypes as type (type)}
                        <option value={type}>{type}</option>
                    {/each}
                </select>
            </label>
            <label class="flex items-center gap-1.5">
                <span class="text-fg-muted">Font size</span>
                <input
                    type="number"
                    min="8"
                    max="40"
                    bind:value={fontSize}
                    class="{field} w-16" />
            </label>
            <label class="flex items-center gap-1.5">
                <span class="text-fg-muted">Max width</span>
                <input
                    type="number"
                    min="0"
                    step="40"
                    bind:value={maxWidth}
                    aria-describedby="max-width-hint"
                    class="{field} w-20" />
                <span
                    id="max-width-hint"
                    class="sr-only">0 means no limit</span>
            </label>
            <label class="flex items-center gap-1.5">
                <span class="text-fg-muted">Padding</span>
                <input
                    type="number"
                    min="0"
                    max="64"
                    bind:value={padding}
                    class="{field} w-16" />
            </label>
            <label class="flex items-center gap-1.5">
                <input
                    type="checkbox"
                    bind:checked={autoDirection} />
                <span>Auto direction</span>
            </label>
        </div>
        <div class="ml-auto flex gap-2 text-sm">
            <button
                type="button"
                onclick={() => copy(svg, 'SVG copied')}
                disabled={!svg}
                class={button}>Copy SVG</button>
            <button
                type="button"
                onclick={download}
                disabled={!svg}
                class={button}>Download</button>
            <button
                type="button"
                onclick={() => copy(location.href, 'Link copied')}
                class={button}>Copy link</button>
        </div>
    {/snippet}
    {#snippet source()}
        <CodeEditor
            bind:value={code}
            language="mermaid"
            label="Mermaid source" />
    {/snippet}
    {#snippet output()}
        <!-- svelte-ignore a11y_no_noninteractive_tabindex -->
        <div
            role="region"
            aria-label="Rendered diagram"
            tabindex="0"
            class="preview flex min-h-0 flex-1 items-start justify-center overflow-auto p-4">
            {@html svg}
        </div>
    {/snippet}
    {#snippet status()}
        <p class="truncate">
            {notice || (engine ? summary : loadError || 'Loading the renderer…')}
        </p>
        {#if failure}
            <div class="text-fg-danger">
                {failure.message}{#if failure.line}
                    (line {failure.line}, column {failure.column}){/if}
                {#if failure.snippet}<pre class="mt-1 overflow-x-auto font-mono text-code">{failure.snippet}</pre>{/if}
            </div>
        {/if}
    {/snippet}
</PlaygroundShell>

<style>
    .preview {
        background: var(--color-canvas);
    }

    :global(.dark) .preview {
        --pelers-bg: #1c1b1a;
        --pelers-fg: #f2f0e5;
        --pelers-muted: #b7b5ac;
        --pelers-line: #f2f0e5;
        --pelers-surface: #2a2926;
        --pelers-surface-alt: #343331;
        --pelers-border: #575653;
    }
</style>
