<script lang="ts">
    import { onMount } from "svelte";

    let widgetLoaded = $state(false);
    let isOpen = $state(false);

    onMount(() => {
        // Load Calendly widget script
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
                widgetLoaded = true;
            };
            document.head.appendChild(script);
        } else {
            widgetLoaded = true;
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

    function openCalendly() {
        if (widgetLoaded && (window as any).Calendly) {
            (window as any).Calendly.initPopupWidget({
                url: "https://calendly.com/anthonyjloria",
            });
        }
    }
</script>

<button
    class="calendly-widget-trigger"
    onclick={openCalendly}
    aria-label="Schedule a meeting"
>
    <svg
        viewBox="0 0 24 24"
        width="24"
        height="24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
    >
        <rect x="3" y="4" width="18" height="18" rx="2" ry="2" />
        <line x1="16" y1="2" x2="16" y2="6" />
        <line x1="8" y1="2" x2="8" y2="6" />
        <line x1="3" y1="10" x2="21" y2="10" />
    </svg>
</button>

<style>
    .calendly-widget-trigger {
        position: fixed;
        right: var(--space-4);
        bottom: var(--space-4);
        width: 56px;
        height: 56px;
        border-radius: 50%;
        background: var(--color-gradient);
        color: var(--color-text-light);
        border: none;
        cursor: pointer;
        box-shadow: 0 4px 20px rgba(139, 44, 241, 0.4);
        display: flex;
        align-items: center;
        justify-content: center;
        transition: all var(--transition-fast);
        z-index: var(--z-sticky);
    }

    .calendly-widget-trigger:hover {
        transform: scale(1.1);
        box-shadow: 0 6px 25px rgba(139, 44, 241, 0.5);
    }

    .calendly-widget-trigger:active {
        transform: scale(0.95);
    }
</style>
