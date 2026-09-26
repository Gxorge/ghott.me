<script lang="ts">
    import '../theme.scss';
    import { Footer } from '@gxorge/gweb';
</script>

<main class="gweb-container">
    <slot />
</main>

<Footer copyright="© 2026 George Hotten">
    <a href="https://github.com/gxorge/">github</a> &middot;
    <a href="https://linkedin.com/in/georgehotten">linkedin</a> &middot;
    <a href="https://hottentechnology.com">hottentechnology.com</a>
</Footer>
