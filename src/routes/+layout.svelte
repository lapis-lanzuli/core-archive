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
    <a href="https://www.lanzoor.dev">lanzoor.dev</a><br />
    yes, this was also built with SvelteKit.
    <span
        title="funny story: this site actually used to be just plain html/css/js code because apparently i didn't know how to host html/css/js files statically. i migrated to SvelteKit pretty recently."
        >so what?</span
    >
</footer>
