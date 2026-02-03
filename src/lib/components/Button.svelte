<script lang="ts">
    import type { Snippet } from "svelte";

    interface Props {
        variant?: "primary" | "secondary" | "outline";
        size?: "sm" | "md" | "lg";
        href?: string;
        type?: "button" | "submit";
        disabled?: boolean;
        children: Snippet;
    }

    let {
        variant = "primary",
        size = "md",
        href,
        type = "button",
        disabled = false,
        children,
    }: Props = $props();
</script>

{#if href}
    <a {href} class="button {variant} {size}" class:disabled>
        {@render children()}
        {#if variant === "primary"}
            <svg
                class="arrow"
                viewBox="0 0 24 24"
                width="16"
                height="16"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
            >
                <path d="M5 12h14M12 5l7 7-7 7" />
            </svg>
        {/if}
    </a>
{:else}
    <button {type} class="button {variant} {size}" {disabled}>
        {@render children()}
        {#if variant === "primary"}
            <svg
                class="arrow"
                viewBox="0 0 24 24"
                width="16"
                height="16"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
            >
                <path d="M5 12h14M12 5l7 7-7 7" />
            </svg>
        {/if}
    </button>
{/if}

<style>
    .button {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        gap: var(--space-2);
        font-family: inherit;
        font-weight: var(--font-weight-semibold);
        border-radius: var(--radius-full);
        cursor: pointer;
        transition: all var(--transition-fast);
        text-decoration: none;
        border: none;
        white-space: nowrap;
    }

    /* Sizes */
    .sm {
        padding: var(--space-2) var(--space-4);
        font-size: var(--font-size-sm);
    }

    .md {
        padding: var(--space-3) var(--space-6);
        font-size: var(--font-size-base);
    }

    .lg {
        padding: var(--space-4) var(--space-8);
        font-size: var(--font-size-lg);
    }

    /* Variants */
    .primary {
        background: var(--color-gradient);
        color: var(--color-text-light);
        box-shadow: 0 4px 14px rgba(139, 44, 241, 0.3);
    }

    .primary:hover {
        transform: translateY(-2px);
        box-shadow: 0 6px 20px rgba(139, 44, 241, 0.4);
        color: var(--color-text-light);
    }

    .secondary {
        background: var(--color-background-light);
        color: var(--color-text-primary);
        box-shadow: var(--shadow-md);
    }

    .secondary:hover {
        background: var(--color-background);
        transform: translateY(-1px);
        color: var(--color-text-primary);
    }

    .outline {
        background: transparent;
        color: var(--color-primary-purple);
        border: 2px solid var(--color-primary-purple);
    }

    .outline:hover {
        background: var(--color-primary-purple);
        color: var(--color-text-light);
    }

    /* Arrow animation */
    .arrow {
        transition: transform var(--transition-fast);
    }

    .button:hover .arrow {
        transform: translateX(4px);
    }

    /* Disabled */
    .disabled,
    .button:disabled {
        opacity: 0.6;
        cursor: not-allowed;
        pointer-events: none;
    }
</style>
