<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

<script lang="ts">
    import '../app.css';
    import { page } from '$app/state';
    import { onMount } from 'svelte';
    import SiteFooter from '@farhnkrnapratma/docs-ui/layout/SiteFooter.svelte';
    import SiteHeader from '@farhnkrnapratma/docs-ui/layout/SiteHeader.svelte';
    import SkipLink from '@farhnkrnapratma/docs-ui/components/SkipLink.svelte';
    import { a11yStore } from '@farhnkrnapratma/docs-ui/stores/a11yStore.svelte.ts';
    import { themeStore } from '@farhnkrnapratma/docs-ui/stores/themeStore.svelte.ts';
    import Brand from '#lib/Brand.svelte';
    import { footerLinks, headerLinks, siteName } from '#lib/site.ts';

    let { children } = $props();

    onMount(() => {
        const stopTheme = themeStore.init();
        const stopA11y = a11yStore.init();
        return () => {
            stopTheme?.();
            stopA11y?.();
        };
    });

    const fullscreen = $derived(page.url.pathname.startsWith('/playground'));
</script>

<SkipLink />
{#if fullscreen}
    {@render children()}
{:else}
    <div class="flex min-h-dvh flex-col">
        <SiteHeader
            homeLabel="{siteName} home"
            links={headerLinks}
            current={page.url.pathname}>
            {#snippet brand()}<Brand size="1.6em" />{/snippet}
        </SiteHeader>
        <div class="flex-1">
            {@render children()}
        </div>
        <SiteFooter links={footerLinks}>MIT OR Apache-2.0</SiteFooter>
    </div>
{/if}
