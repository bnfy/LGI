<script lang="ts">
    import { onMount } from "svelte";

    let calendlyLoaded = $state(false);

    onMount(() => {
        // Load Calendly inline widget script
        if (
            !document.querySelector(
                'script[src*="calendly.com/assets/external/widget.js"]',
            )
        ) {
            const script = document.createElement("script");
            script.src =
                "https://assets.calendly.com/assets/external/widget.js";
            script.async = true;
            script.onload = () => {
                calendlyLoaded = true;
            };
            document.head.appendChild(script);
        } else {
            calendlyLoaded = true;
        }

        // Load Calendly CSS
        if (
            !document.querySelector(
                'link[href*="calendly.com/assets/external/widget.css"]',
            )
        ) {
            const link = document.createElement("link");
            link.rel = "stylesheet";
            link.href =
                "https://assets.calendly.com/assets/external/widget.css";
            document.head.appendChild(link);
        }
    });
</script>

<svelte:head>
    <title>Contact — LGI</title>
    <meta
        name="description"
        content="Ready to bring a new type of training to your company? Get in touch with LGI and we'll be in touch shortly."
    />
    <meta property="og:title" content="Get started with LGI" />
    <meta
        property="og:description"
        content="Ready to bring a new type of training to your company? Fill out the form and we'll be in touch shortly."
    />
</svelte:head>

<section class="contact-hero">
    <div class="container">
        <h1 class="gradient-text">Get started with LGI.</h1>
        <p>
            Ready to bring a new type of training to your company? Fill out the
            form and we'll be in touch shortly.
        </p>
    </div>
</section>

<section class="contact-calendly">
    <div class="calendly-container">
        <div
            class="calendly-inline-widget"
            data-url="https://calendly.com/anthonyjloria?hide_gdpr_banner=1&background_color=f0f0ff&text_color=1a1a2e&primary_color=8b2cf1"
            style="min-width: 320px; height: 700px;"
        ></div>
    </div>
</section>

<style>
    .contact-hero {
        background: var(--color-background);
        padding: var(--space-32) var(--container-padding) var(--space-12);
        text-align: center;
    }

    .container {
        max-width: 600px;
        margin: 0 auto;
    }

    .contact-hero h1 {
        font-size: var(--font-size-5xl);
        margin-bottom: var(--space-4);
    }

    .contact-hero p {
        font-size: var(--font-size-lg);
        color: var(--color-text-secondary);
    }

    .contact-calendly {
        padding: var(--space-8) var(--container-padding) var(--space-16);
        background: var(--color-background);
    }

    .calendly-container {
        max-width: 1000px;
        margin: 0 auto;
        background: var(--color-background-light);
        border-radius: var(--radius-2xl);
        overflow: hidden;
        box-shadow: var(--shadow-lg);
    }

    .calendly-inline-widget {
        width: 100%;
    }

    @media (max-width: 768px) {
        .contact-hero {
            padding-top: var(--space-24);
        }

        .contact-hero h1 {
            font-size: var(--font-size-4xl);
        }
    }
</style>
