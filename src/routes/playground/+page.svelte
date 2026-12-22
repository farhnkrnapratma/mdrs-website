<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

<script lang="ts">
    import PlaygroundShell from '@farhnkrnapratma/docs-ui/layout/PlaygroundShell.svelte';
    import MdrsHtml from '@mdrs/dom/MdrsHtml.svelte';
    import CodeEditor from '@mdrs/editor/CodeEditor.svelte';
    import { onMount } from 'svelte';
    import Brand from '#lib/Brand.svelte';
    import { encodeSource, sharedSource } from '#lib/playground.ts';
    import { pageTitle, siteName, siteUrl } from '#lib/site.ts';
    import example from '../../../content/playground.mdrs?raw';

    type Engine = { renderMarkdown: (source: string) => string };

    let engine = $state<Engine>();
    let loadError = $state('');
    let code = $state(example.trimEnd());
    let html = $state('');
    let failure = $state('');
    let notice = $state('');

    onMount(() => {
        try {
            code = sharedSource(location.hash) ?? code;
        } catch {
            notice = 'The shared link could not be read.';
        }
        import('@mdrs/core/lazy')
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
        const source = code;
        const timer = setTimeout(() => {
            try {
                html = lib.renderMarkdown(source);
                failure = '';
            } catch (error) {
                failure = error instanceof Error ? error.message : String(error);
            }
            history.replaceState(history.state, '', `#code=${encodeSource(source)}`);
        }, 120);
        return () => clearTimeout(timer);
    });

    const button =
        'rounded-md border border-line px-2 py-1 hover:bg-surface-subtle disabled:cursor-not-allowed disabled:opacity-50';
</script>

<svelte:head>
    <title>{pageTitle('Playground')}</title>
    <meta
        name="description"
        content="Write MDRS in the browser and see the sanitized HTML it renders, with Mdrs." />
    <link
        rel="canonical"
        href="{siteUrl}/playground" />
</svelte:head>

<PlaygroundShell
    sourceLabel="MDRS"
    outputLabel="Preview"
    storageKey="mdrs-playground-split">
    {#snippet header()}
        <a
            href="/"
            aria-label="{siteName} home"
            class="flex shrink-0 items-center"><Brand /></a>
        <h1 class="sr-only">{siteName} playground</h1>
        <div class="flex flex-wrap items-center gap-3 text-sm">
            <button
                type="button"
                class={button}
                onclick={() => navigator.clipboard.writeText(html)}
                disabled={!html}>Copy HTML</button>
        </div>
    {/snippet}
    {#snippet source()}
        <CodeEditor
            bind:value={code}
            language="mdrs"
            label="MDRS source"
            placeholder="Write MDRS here" />
    {/snippet}
    {#snippet output()}
        {#if engine}
            <MdrsHtml
                html={html}
                class="mdrs p-4" />
        {:else}
            <p class="p-4 text-fg-muted">{loadError || 'Loading the renderer…'}</p>
        {/if}
    {/snippet}
    {#snippet status()}
        {#if failure || notice}
            <p
                role="status"
                class="text-sm">{failure || notice}</p>
        {/if}
    {/snippet}
</PlaygroundShell>
