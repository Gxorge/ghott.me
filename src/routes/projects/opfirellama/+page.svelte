<script lang="ts">
    import '@gxorge/gweb/HeroTitle.scss';
    import BackBreadcrum from '#lib/BackBreadcrum.svelte';
</script>

<svelte:head>
    <title>OP:FIRELLAMA | George Hotten</title>
    <meta content="OP:FIRELLAMA | George Hotten" property="og:title" />
    <meta content="The complete fire alarm compliance and monitoring solution" property="og:description" />
    <meta content="https://george.hotten.uk/projects/opfirellama" property="og:url" />
    <meta content="https://george.hotten.uk/favicon.png" property="og:image" />
    <meta name="theme-color" content="#2E2B5F">
</svelte:head>

<header class="hero" style="background-color: #2E2B5F">
    <div class="hero-body hero-text-padding ">
        <h1 class="title ofl-hero-title">
            OP:<span>FIRE</span>LLAMA
        </h1>
        <h2 role="doc-subtitle" class="subtitle ofl-hero-subtitle">
            The complete fire alarm compliance and monitoring solution
        </h2>
    </div>
</header>

<section class="gweb-text-layout">
    <div class="content">
        <BackBreadcrum/>
        <h2>Quick Links</h2>
        <ul class="gweb-link-black" style="font-size: 20px;">
            <li>Website: <a href="https://opfirellama.com">opfirellama.com</a></li>
        </ul>

        <h2>About</h2>
        <p>
            Made for my university final year project, Open Protocol FIRELLAMA is an all-in-one platform for fire alarm compliance and monitoring. 
            It covers a system's whole life, from design and installation through commissioning and handover. 
            After handover it takes over day-to-day compliance with:
        </p> 
        <ul>
            <li>A digital logbook and document storage</li>
            <li>Guided, managed weekly testing</li>
            <li>Automatically requesting visits from your maintenance provider when faults occur</li>
            <li>Interactive, automated annual device testing</li>
            <li>Remote panel control and support for self-testing devices</li>
        </ul>

        
        <img src="/opfirellama.png" alt="OP:FIRELLAMA customer's building overview page." />
    </div>
</section>

<style lang="scss">
    .ofl-hero-title {
        color: white;
        font-family: 'Montserrat', sans-serif;
        font-weight: 700;
    }

    .ofl-hero-title span {
        color: #FF541C;
    }

    .ofl-hero-subtitle {
        color: white;
        font-family: 'Montserrat', sans-serif;
        font-weight: 400;
    }
</style>