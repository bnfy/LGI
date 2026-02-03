<script lang="ts">
    import Button from "$lib/components/Button.svelte";
</script>

<svelte:head>
    <title>Become a Thought Leader — LGI</title>
    <meta
        name="description"
        content="Partner with LGI to share your expertise and make an impact. Join our network of thought leaders creating transformational learning experiences."
    />
    <meta property="og:title" content="Become a Thought Leader — LGI" />
    <meta
        property="og:description"
        content="Partner with LGI to share your expertise and make an impact."
    />
</svelte:head>

<section class="hero-simple">
    <div class="container">
        <h1 class="gradient-text">Become a Thought Leader</h1>
        <p class="subtitle">
            Share your expertise. Inspire others. Make an impact.
        </p>
        <p class="intro">
            LGI is building a community of forward-thinking leaders, coaches,
            and experts who are passionate about creating transformational
            learning experiences.
        </p>
    </div>
</section>

<section class="why-join">
    <div class="container">
        <h2>Why partner with LGI?</h2>

        <div class="benefits-grid">
            <div class="benefit-card">
                <div class="benefit-icon">🎯</div>
                <h3>Reach New Audiences</h3>
                <p>
                    Get your message in front of engaged professionals hungry
                    for growth and development.
                </p>
            </div>

            <div class="benefit-card">
                <div class="benefit-icon">🚀</div>
                <h3>Amplify Your Impact</h3>
                <p>
                    Our SuperSession format creates memorable, actionable
                    experiences that stick.
                </p>
            </div>

            <div class="benefit-card">
                <div class="benefit-icon">💼</div>
                <h3>Build Your Brand</h3>
                <p>
                    Establish yourself as a go-to expert in your field through
                    our platform.
                </p>
            </div>

            <div class="benefit-card">
                <div class="benefit-icon">🤲</div>
                <h3>Full Support</h3>
                <p>
                    We handle the logistics, marketing, and tech—you focus on
                    delivering value.
                </p>
            </div>
        </div>
    </div>
</section>

<section class="who-we-seek">
    <div class="container">
        <h2>Who we're looking for</h2>

        <div class="criteria-list">
            <div class="criteria-item">
                <span class="number">01</span>
                <div class="criteria-content">
                    <h3>Proven Expertise</h3>
                    <p>
                        You have real-world experience and insights that can
                        help others level up.
                    </p>
                </div>
            </div>

            <div class="criteria-item">
                <span class="number">02</span>
                <div class="criteria-content">
                    <h3>Engaging Presence</h3>
                    <p>
                        You can captivate an audience and make complex topics
                        accessible and actionable.
                    </p>
                </div>
            </div>

            <div class="criteria-item">
                <span class="number">03</span>
                <div class="criteria-content">
                    <h3>People-First Mindset</h3>
                    <p>
                        You believe in creating environments where people can
                        thrive—not just survive.
                    </p>
                </div>
            </div>
        </div>
    </div>
</section>

<section class="cta-section">
    <div class="container">
        <div class="cta-card">
            <h2>Ready to share your expertise?</h2>
            <p>
                Let's talk about how we can work together to create impactful
                learning experiences.
            </p>
            <Button href="/contact" variant="primary" size="lg">
                Get in touch
            </Button>
        </div>
    </div>
</section>

<style>
    .hero-simple {
        background: var(--color-background);
        padding: var(--space-32) var(--container-padding) var(--space-16);
        text-align: center;
    }

    .container {
        max-width: 900px;
        margin: 0 auto;
    }

    .hero-simple h1 {
        font-size: var(--font-size-5xl);
        margin-bottom: var(--space-4);
    }

    .subtitle {
        font-size: var(--font-size-2xl);
        color: var(--color-text-primary);
        font-weight: var(--font-weight-medium);
        margin-bottom: var(--space-6);
    }

    .intro {
        font-size: var(--font-size-lg);
        color: var(--color-text-secondary);
        max-width: 700px;
        margin: 0 auto;
        line-height: var(--line-height-relaxed);
    }

    /* Why Join */
    .why-join {
        padding: var(--space-16) var(--container-padding);
        background: var(--color-background-light);
    }

    .why-join h2 {
        text-align: center;
        margin-bottom: var(--space-12);
        font-size: var(--font-size-3xl);
    }

    .benefits-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
        gap: var(--space-6);
    }

    .benefit-card {
        background: var(--color-background);
        padding: var(--space-8);
        border-radius: var(--radius-xl);
        text-align: center;
        transition:
            transform var(--transition-fast),
            box-shadow var(--transition-fast);
    }

    .benefit-card:hover {
        transform: translateY(-4px);
        box-shadow: var(--shadow-lg);
    }

    .benefit-icon {
        font-size: 3rem;
        margin-bottom: var(--space-4);
    }

    .benefit-card h3 {
        font-size: var(--font-size-xl);
        margin-bottom: var(--space-3);
        color: var(--color-primary-purple);
    }

    .benefit-card p {
        font-size: var(--font-size-sm);
        color: var(--color-text-secondary);
        margin: 0;
    }

    /* Who We Seek */
    .who-we-seek {
        padding: var(--space-16) var(--container-padding);
        background: var(--color-background);
    }

    .who-we-seek h2 {
        text-align: center;
        margin-bottom: var(--space-12);
        font-size: var(--font-size-3xl);
    }

    .criteria-list {
        max-width: 700px;
        margin: 0 auto;
        display: flex;
        flex-direction: column;
        gap: var(--space-8);
    }

    .criteria-item {
        display: flex;
        gap: var(--space-6);
        align-items: flex-start;
    }

    .number {
        font-size: var(--font-size-4xl);
        font-weight: var(--font-weight-black);
        color: var(--color-primary-purple);
        opacity: 0.3;
        line-height: 1;
        flex-shrink: 0;
    }

    .criteria-content h3 {
        font-size: var(--font-size-xl);
        margin-bottom: var(--space-2);
        color: var(--color-text-primary);
    }

    .criteria-content p {
        color: var(--color-text-secondary);
        margin: 0;
    }

    /* CTA Section */
    .cta-section {
        padding: var(--space-16) var(--container-padding);
        background: var(--color-background-light);
    }

    .cta-card {
        background: var(--color-gradient);
        padding: var(--space-12);
        border-radius: var(--radius-2xl);
        text-align: center;
        max-width: 700px;
        margin: 0 auto;
    }

    .cta-card h2 {
        color: var(--color-text-light);
        margin-bottom: var(--space-4);
    }

    .cta-card p {
        color: rgba(255, 255, 255, 0.9);
        font-size: var(--font-size-lg);
        margin-bottom: var(--space-6);
    }

    @media (max-width: 768px) {
        .hero-simple {
            padding-top: var(--space-24);
        }

        .hero-simple h1 {
            font-size: var(--font-size-4xl);
        }

        .criteria-item {
            flex-direction: column;
            gap: var(--space-2);
        }

        .number {
            font-size: var(--font-size-3xl);
        }
    }
</style>
