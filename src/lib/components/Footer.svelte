<script lang="ts">
    const currentYear = new Date().getFullYear();
</script>

<footer class="footer">
    <div class="footer-container">
        <div class="footer-main">
            <div class="footer-brand">
                <a href="/" class="logo">
                    <svg
                        viewBox="0 0 120 40"
                        class="logo-svg"
                        aria-label="LGI Logo"
                    >
                        <circle cx="15" cy="20" r="8" fill="currentColor" />
                        <text
                            x="35"
                            y="28"
                            font-family="Figtree, sans-serif"
                            font-weight="700"
                            font-size="24"
                            fill="currentColor">L G I</text
                        >
                    </svg>
                </a>
            </div>

            <div class="footer-links">
                <h4>Quick Links</h4>
                <nav>
                    <a href="/psych-safety"
                        >Register for Psychological Safety SuperSession</a
                    >
                    <a href="/become-a-thought-leader"
                        >Become a Thought Leader</a
                    >
                    <a href="/contact">Contact Us</a>
                </nav>
            </div>

            <div class="footer-trust">
                <a
                    href="https://www.trustpilot.com/review/lgi.plus"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="trustpilot-badge"
                >
                    Review us on <span class="trustpilot-text"
                        >★ Trustpilot</span
                    >
                </a>
            </div>
        </div>

        <div class="footer-bottom">
            <div class="social-links">
                <a
                    href="https://instagram.com"
                    target="_blank"
                    rel="noopener noreferrer"
                    aria-label="Instagram"
                >
                    <svg
                        viewBox="0 0 24 24"
                        width="20"
                        height="20"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="2"
                    >
                        <rect x="2" y="2" width="20" height="20" rx="5" />
                        <circle cx="12" cy="12" r="4" />
                        <circle cx="18" cy="6" r="1" fill="currentColor" />
                    </svg>
                </a>
                <a
                    href="https://threads.net"
                    target="_blank"
                    rel="noopener noreferrer"
                    aria-label="Threads"
                >
                    <svg
                        viewBox="0 0 24 24"
                        width="20"
                        height="20"
                        fill="currentColor"
                    >
                        <path
                            d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8z"
                        />
                    </svg>
                </a>
                <a
                    href="https://linkedin.com"
                    target="_blank"
                    rel="noopener noreferrer"
                    aria-label="LinkedIn"
                >
                    <svg
                        viewBox="0 0 24 24"
                        width="20"
                        height="20"
                        fill="currentColor"
                    >
                        <path
                            d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.32 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.79M6.88 8.56a1.68 1.68 0 0 0 1.68-1.68c0-.93-.75-1.69-1.68-1.69a1.69 1.69 0 0 0-1.69 1.69c0 .93.76 1.68 1.69 1.68m1.39 9.94v-8.37H5.5v8.37h2.77z"
                        />
                    </svg>
                </a>
                <a
                    href="https://facebook.com"
                    target="_blank"
                    rel="noopener noreferrer"
                    aria-label="Facebook"
                >
                    <svg
                        viewBox="0 0 24 24"
                        width="20"
                        height="20"
                        fill="currentColor"
                    >
                        <path
                            d="M22 12c0-5.52-4.48-10-10-10S2 6.48 2 12c0 4.84 3.44 8.87 8 9.8V15H8v-3h2V9.5C10 7.57 11.57 6 13.5 6H16v3h-2c-.55 0-1 .45-1 1v2h3v3h-3v6.95c5.05-.5 9-4.76 9-9.95z"
                        />
                    </svg>
                </a>
                <a
                    href="https://x.com"
                    target="_blank"
                    rel="noopener noreferrer"
                    aria-label="X"
                >
                    <svg
                        viewBox="0 0 24 24"
                        width="20"
                        height="20"
                        fill="currentColor"
                    >
                        <path
                            d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"
                        />
                    </svg>
                </a>
                <a
                    href="https://bsky.app/profile/lgi.plus"
                    target="_blank"
                    rel="noopener noreferrer"
                    aria-label="Bluesky"
                >
                    <svg
                        viewBox="0 0 24 24"
                        width="20"
                        height="20"
                        fill="currentColor"
                    >
                        <path
                            d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 3c3.86 0 7 3.14 7 7s-3.14 7-7 7-7-3.14-7-7 3.14-7 7-7z"
                        />
                    </svg>
                </a>
            </div>

            <p class="copyright">
                Copyright © {currentYear} LGI. All rights reserved. A
                <a
                    href="https://bnfy.me"
                    target="_blank"
                    rel="noopener noreferrer">Bananify Creative</a
                > company.
            </p>
        </div>
    </div>
</footer>

<style>
    .footer {
        background: var(--color-background);
        padding: var(--space-16) 0 var(--space-8);
        border-top: 1px solid rgba(139, 44, 241, 0.1);
    }

    .footer-container {
        max-width: var(--container-max);
        margin: 0 auto;
        padding: 0 var(--container-padding);
    }

    .footer-main {
        display: grid;
        grid-template-columns: 1fr 2fr 1fr;
        gap: var(--space-8);
        padding-bottom: var(--space-8);
        border-bottom: 1px solid rgba(139, 44, 241, 0.1);
        margin-bottom: var(--space-8);
    }

    .footer-brand .logo {
        display: inline-block;
        color: var(--color-text-primary);
    }

    .logo-svg {
        height: 32px;
        width: auto;
    }

    .footer-links h4 {
        font-size: var(--font-size-base);
        font-weight: var(--font-weight-bold);
        margin-bottom: var(--space-4);
        color: var(--color-text-primary);
    }

    .footer-links nav {
        display: flex;
        flex-direction: column;
        gap: var(--space-2);
    }

    .footer-links a {
        color: var(--color-primary-purple);
        font-size: var(--font-size-sm);
        text-decoration: underline;
        text-underline-offset: 2px;
    }

    .footer-links a:hover {
        color: var(--color-primary-blue);
    }

    .footer-trust {
        display: flex;
        justify-content: flex-end;
        align-items: flex-start;
    }

    .trustpilot-badge {
        display: inline-flex;
        align-items: center;
        gap: var(--space-2);
        padding: var(--space-2) var(--space-4);
        border: 1px solid var(--color-text-muted);
        border-radius: var(--radius-md);
        font-size: var(--font-size-sm);
        color: var(--color-text-primary);
        transition: border-color var(--transition-fast);
    }

    .trustpilot-badge:hover {
        border-color: var(--color-primary-purple);
        color: var(--color-text-primary);
    }

    .trustpilot-text {
        color: #00b67a;
        font-weight: var(--font-weight-semibold);
    }

    .footer-bottom {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: var(--space-4);
    }

    .social-links {
        display: flex;
        gap: var(--space-4);
    }

    .social-links a {
        color: var(--color-text-secondary);
        transition: color var(--transition-fast);
    }

    .social-links a:hover {
        color: var(--color-primary-purple);
    }

    .copyright {
        font-size: var(--font-size-sm);
        color: var(--color-text-muted);
        text-align: center;
    }

    .copyright a {
        color: var(--color-primary-purple);
        text-decoration: underline;
    }

    @media (max-width: 768px) {
        .footer-main {
            grid-template-columns: 1fr;
            gap: var(--space-6);
            text-align: center;
        }

        .footer-trust {
            justify-content: center;
        }
    }
</style>
