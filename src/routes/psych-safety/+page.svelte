<script lang="ts">
    import Button from "$lib/components/Button.svelte";
</script>

<svelte:head>
    <title>Psychological Safety — LGI</title>
    <meta
        name="description"
        content="Join our free Psychological Safety SuperSession. Walk away with practical tools, fresh insights, and a clear action plan to create safer, healthier environments—at work and at home."
    />
    <meta
        property="og:title"
        content="Psychological Safety SuperSession — LGI"
    />
    <meta
        property="og:description"
        content="This isn't your average webinar—it's a live SuperSession built to spark real change."
    />
</svelte:head>

<section class="hero-simple">
    <div class="container">
        <div class="script-logo">
            <span class="script-text">Psych</span>
            <span class="script-accent">Safety</span>
        </div>

        <h1>
            Let's be honest—work gets messy. Teams clash. Communication breaks
            down. People shut down.
        </h1>

        <p class="subtitle">But it doesn't have to be that way.</p>

        <p class="intro">
            This free <strong>Psychological Safety SuperSession</strong> is for anyone
            ready to create stronger, safer, more connected environments—at work,
            at home, and everywhere in between. And it all starts with how you show
            up.
        </p>

        <p class="highlight">
            This isn't a lecture. It's an energizing, interactive SuperSession
            packed with insights, real talk, and practical takeaways.
        </p>
    </div>
</section>

<section class="what-youll-learn">
    <div class="container">
        <h2>What you'll walk away with...</h2>

        <div class="benefits-grid">
            <div class="benefit-card">
                <div class="benefit-icon">🛡️</div>
                <h3>Practical Tools</h3>
                <p>
                    Actionable strategies you can implement immediately to build
                    trust and safety in any environment.
                </p>
            </div>

            <div class="benefit-card">
                <div class="benefit-icon">💡</div>
                <h3>Fresh Insights</h3>
                <p>
                    New perspectives on how psychological safety impacts team
                    performance, creativity, and retention.
                </p>
            </div>

            <div class="benefit-card">
                <div class="benefit-icon">📋</div>
                <h3>Clear Action Plan</h3>
                <p>
                    A personalized roadmap to create lasting change in your
                    workplace and personal relationships.
                </p>
            </div>

            <div class="benefit-card">
                <div class="benefit-icon">🤝</div>
                <h3>Real Connections</h3>
                <p>
                    Network with like-minded professionals committed to building
                    healthier work cultures.
                </p>
            </div>
        </div>
    </div>
</section>

<section class="who-its-for">
    <div class="container">
        <h2>Who it's for</h2>

        <div class="audience-list">
            <div class="audience-item">
                <span class="check">✓</span>
                <span
                    >HR leaders looking to boost culture without losing soul</span
                >
            </div>
            <div class="audience-item">
                <span class="check">✓</span>
                <span>Middle managers ready to lead with greater impact</span>
            </div>
            <div class="audience-item">
                <span class="check">✓</span>
                <span
                    >Executives seeking better alignment through better
                    conversations</span
                >
            </div>
            <div class="audience-item">
                <span class="check">✓</span>
                <span
                    >Anyone wanting to level up—with or without a title change</span
                >
            </div>
        </div>
    </div>
</section>

<section class="cta-section">
    <div class="container">
        <div class="cta-card">
            <h2>Ready to create real change?</h2>
            <p>
                Join us on <strong>May 20</strong> for an experience that will transform
                how you show up—at work and beyond.
            </p>
            <Button href="/contact" variant="primary" size="lg">
                Register now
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
        max-width: 800px;
        margin: 0 auto;
    }

    .script-logo {
        margin-bottom: var(--space-8);
    }

    .script-text {
        font-family: "Pacifico", cursive, var(--font-family);
        font-size: var(--font-size-5xl);
        color: var(--color-text-primary);
    }

    .script-accent {
        display: block;
        font-family: "Pacifico", cursive, var(--font-family);
        font-size: var(--font-size-3xl);
        color: var(--color-text-secondary);
        margin-top: -10px;
    }

    .hero-simple h1 {
        font-size: var(--font-size-4xl);
        color: var(--color-primary-purple);
        margin-bottom: var(--space-6);
        line-height: var(--line-height-snug);
    }

    .subtitle {
        font-size: var(--font-size-xl);
        color: var(--color-text-secondary);
        margin-bottom: var(--space-8);
    }

    .intro {
        font-size: var(--font-size-lg);
        line-height: var(--line-height-relaxed);
        margin-bottom: var(--space-4);
    }

    .intro strong {
        color: var(--color-text-primary);
    }

    .highlight {
        font-size: var(--font-size-base);
        color: var(--color-text-secondary);
        font-style: italic;
    }

    /* What You'll Learn */
    .what-youll-learn {
        padding: var(--space-16) var(--container-padding);
        background: var(--color-background-light);
    }

    .what-youll-learn h2 {
        text-align: center;
        margin-bottom: var(--space-12);
        font-size: var(--font-size-3xl);
    }

    .benefits-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
        gap: var(--space-6);
        max-width: 1000px;
        margin: 0 auto;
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

    /* Who It's For */
    .who-its-for {
        padding: var(--space-16) var(--container-padding);
        background: var(--color-background);
    }

    .who-its-for h2 {
        text-align: center;
        margin-bottom: var(--space-10);
        font-size: var(--font-size-3xl);
    }

    .audience-list {
        max-width: 600px;
        margin: 0 auto;
        display: flex;
        flex-direction: column;
        gap: var(--space-4);
    }

    .audience-item {
        display: flex;
        align-items: flex-start;
        gap: var(--space-3);
        font-size: var(--font-size-lg);
    }

    .check {
        color: var(--color-primary-purple);
        font-weight: var(--font-weight-bold);
        flex-shrink: 0;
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

    .cta-card p strong {
        color: var(--color-text-light);
    }

    @media (max-width: 768px) {
        .hero-simple {
            padding-top: var(--space-24);
        }

        .hero-simple h1 {
            font-size: var(--font-size-3xl);
        }

        .script-text {
            font-size: var(--font-size-4xl);
        }
    }
</style>
