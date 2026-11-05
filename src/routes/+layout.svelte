<script lang="ts">
    import '../app.css';
    import type { LayoutProps } from './$types';

    let { children }: LayoutProps = $props();
</script>

<main>
    {@render children()}
</main>

<footer>
    © 2026 |
    <a href="https://www.lanzoor.dev" target="_blank" rel="noopener noreferrer">lanzoor.dev</a><br
    />
    yes, this is also built with SvelteKit. so what?
</footer>
