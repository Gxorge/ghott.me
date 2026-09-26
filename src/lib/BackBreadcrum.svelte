<script lang="ts">
    // ghott.me's settings for the shared breadcrumb: pages under /projects and
    // /fire link back to their section, and links are black.
    import { BackBreadcrum } from '@gxorge/gweb';
</script>

<BackBreadcrum sections={["/projects", "/fire"]} linkClass="gweb-link-black"/>
