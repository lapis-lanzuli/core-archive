<script lang="ts">
    import '../app.css';
    import type { LayoutProps } from './$types';

    let { children }: LayoutProps = $props();
</script>

<main>
    {@render children()}
</main>

<footer>
    © 2026-2027
    <a href="https://www.lapis-lanzuli.dev">Lapis Lanzuli</a><br />
    yes, this was also built with SvelteKit. and without a cl*nker.
</footer>
