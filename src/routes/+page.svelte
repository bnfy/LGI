<script lang="ts">
    import Button from "$lib/components/Button.svelte";
</script>

<svelte:head>
    <title>LGI — Learn. Grow. Inspire.</title>
    <meta
        name="description"
        content="LGI creates bold, people-first learning experiences that help teams lead better, communicate smarter, and grow with purpose. We design training that actually sticks."
    />
    <meta property="og:title" content="LGI — Learn. Grow. Inspire." />
    <meta
        property="og:description"
        content="LGI creates bold, people-first learning experiences that help teams lead better, communicate smarter, and grow with purpose."
    />
    <meta property="og:type" content="website" />
    <meta property="og:url" content="https://lgi.plus" />
</svelte:head>

<!-- Hero Section -->
<section class="hero">
    <div class="hero-content">
        <a href="/psych-safety" class="announcement-banner">
            <span class="banner-tag">Psychological Safety</span>
            <span class="banner-date">May 20</span>
            <span class="banner-cta">Register now</span>
        </a>

        <h1>Level up without the letdown.</h1>

        <p class="hero-description">
            <strong>Learn. Grow. Inspire.</strong> LGI creates bold, people-first
            learning experiences that help teams lead better, communicate smarter,
            and grow with purpose. We design training that actually sticks—because
            when people thrive, companies do too.
        </p>
    </div>

    <div class="hero-images">
        <div class="image-mask image-mask-1">
            <img
                src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?w=600&h=600&fit=crop"
                alt="Team collaborating in modern office"
            />
        </div>
        <div class="image-mask image-mask-2">
            <img
                src="https://images.unsplash.com/photo-1560250097-0b93528c311a?w=600&h=600&fit=crop"
                alt="Professional smiling at work"
            />
        </div>
    </div>
</section>

<!-- Psychological Safety Section -->
<section class="psych-section">
    <div class="psych-container">
        <div class="psych-image">
            <img
                src="https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?w=500&h=600&fit=crop"
                alt="Thoughtful professional"
            />
        </div>

        <div class="psych-content">
            <h2 class="gradient-text">Psychological Safety</h2>

            <p>
                This isn't your average webinar—it's a live <strong
                    >SuperSession</strong
                >
                built to spark real change. You'll walk away with practical
                tools, fresh insights, and a clear action plan to create safer,
                healthier environments—at work <em>and</em> at home.
            </p>

            <Button href="/psych-safety" variant="primary" size="lg">
                Register now
            </Button>
        </div>
    </div>
</section>

<style>
    /* Hero Section */
    .hero {
        background: var(--color-gradient);
        min-height: 80vh;
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: var(--space-8);
        padding: var(--space-24) var(--container-padding) var(--space-16);
        max-width: 100%;
        overflow: hidden;
        position: relative;
    }

    .hero::before {
        content: "";
        position: absolute;
        top: 0;
        left: 0;
        right: 0;
        bottom: 0;
        background: radial-gradient(
            ellipse at 30% 50%,
            rgba(255, 255, 255, 0.1) 0%,
            transparent 50%
        );
        pointer-events: none;
    }

    .hero-content {
        max-width: 600px;
        margin: 0 auto;
        padding-left: var(--space-8);
        display: flex;
        flex-direction: column;
        justify-content: center;
        position: relative;
        z-index: 1;
    }

    .announcement-banner {
        display: inline-flex;
        align-items: center;
        gap: var(--space-2);
        background: rgba(255, 255, 255, 0.15);
        backdrop-filter: blur(10px);
        padding: var(--space-2) var(--space-4);
        border-radius: var(--radius-full);
        margin-bottom: var(--space-6);
        width: fit-content;
        font-size: var(--font-size-sm);
        color: var(--color-text-light);
        transition: background var(--transition-fast);
    }

    .announcement-banner:hover {
        background: rgba(255, 255, 255, 0.25);
        color: var(--color-text-light);
    }

    .banner-tag {
        font-weight: var(--font-weight-semibold);
    }

    .banner-date {
        opacity: 0.8;
    }

    .banner-cta {
        margin-left: var(--space-2);
        font-weight: var(--font-weight-semibold);
    }

    .hero h1 {
        color: var(--color-text-light);
        font-size: var(--font-size-6xl);
        margin-bottom: var(--space-6);
        line-height: 1.05;
    }

    .hero-description {
        color: rgba(255, 255, 255, 0.9);
        font-size: var(--font-size-lg);
        line-height: var(--line-height-relaxed);
        max-width: 480px;
    }

    .hero-description strong {
        color: var(--color-text-light);
    }

    /* Hero Images */
    .hero-images {
        display: flex;
        align-items: center;
        justify-content: center;
        position: relative;
        padding-right: var(--space-8);
    }

    .image-mask {
        position: absolute;
        width: 280px;
        height: 320px;
        overflow: hidden;
    }

    .image-mask img {
        width: 100%;
        height: 100%;
        object-fit: cover;
    }

    .image-mask-1 {
        left: 10%;
        top: 10%;
        clip-path: polygon(
            20% 0%,
            80% 0%,
            100% 20%,
            100% 80%,
            80% 100%,
            20% 100%,
            0% 80%,
            0% 20%
        );
        transform: rotate(-5deg);
    }

    .image-mask-2 {
        right: 10%;
        bottom: 10%;
        clip-path: polygon(
            20% 0%,
            80% 0%,
            100% 20%,
            100% 80%,
            80% 100%,
            20% 100%,
            0% 80%,
            0% 20%
        );
        transform: rotate(5deg);
    }

    /* Psychological Safety Section */
    .psych-section {
        padding: var(--space-24) var(--container-padding);
        background: var(--color-background);
    }

    .psych-container {
        max-width: var(--container-max);
        margin: 0 auto;
        display: grid;
        grid-template-columns: 1fr 1.5fr;
        gap: var(--space-12);
        align-items: center;
    }

    .psych-image {
        position: relative;
    }

    .psych-image img {
        width: 100%;
        border-radius: var(--radius-2xl);
        box-shadow: var(--shadow-xl);
    }

    .psych-image::before {
        content: "";
        position: absolute;
        inset: -10px;
        background: var(--color-gradient);
        border-radius: var(--radius-2xl);
        z-index: -1;
        opacity: 0.3;
        filter: blur(20px);
    }

    .psych-content h2 {
        font-size: var(--font-size-4xl);
        margin-bottom: var(--space-6);
    }

    .psych-content p {
        font-size: var(--font-size-lg);
        color: var(--color-text-secondary);
        margin-bottom: var(--space-8);
        line-height: var(--line-height-relaxed);
    }

    .psych-content p strong {
        color: var(--color-text-primary);
    }

    @media (max-width: 1024px) {
        .hero {
            grid-template-columns: 1fr;
            min-height: auto;
            padding: var(--space-24) var(--container-padding);
        }

        .hero-content {
            padding-left: 0;
            text-align: center;
            align-items: center;
        }

        .hero-images {
            display: none;
        }

        .psych-container {
            grid-template-columns: 1fr;
            text-align: center;
        }

        .psych-image {
            max-width: 400px;
            margin: 0 auto;
        }
    }

    @media (max-width: 768px) {
        .hero h1 {
            font-size: var(--font-size-4xl);
        }

        .psych-content h2 {
            font-size: var(--font-size-3xl);
        }
    }
</style>
