<script lang="ts">
    interface Props {
        src: string;
        alt: string;
        position?: "left" | "right";
    }

    let { src, alt, position = "left" }: Props = $props();
</script>

<div class="organic-mask {position}">
    <img {src} {alt} />
</div>

<style>
    .organic-mask {
        position: relative;
        width: 100%;
        aspect-ratio: 1;
        overflow: hidden;
    }

    .organic-mask img {
        width: 100%;
        height: 100%;
        object-fit: cover;
        clip-path: path(
            "M 50 0 C 75 0 100 25 100 50 C 100 75 75 100 50 100 C 25 100 0 75 0 50 C 0 25 25 0 50 0"
        );
    }

    /* Four-point star / clover organic mask */
    .organic-mask.left img {
        clip-path: polygon(
            50% 0%,
            61% 11%,
            75% 5%,
            85% 15%,
            95% 25%,
            89% 39%,
            100% 50%,
            89% 61%,
            95% 75%,
            85% 85%,
            75% 95%,
            61% 89%,
            50% 100%,
            39% 89%,
            25% 95%,
            15% 85%,
            5% 75%,
            11% 61%,
            0% 50%,
            11% 39%,
            5% 25%,
            15% 15%,
            25% 5%,
            39% 11%
        );
    }

    .organic-mask.right img {
        clip-path: polygon(
            50% 0%,
            61% 11%,
            75% 5%,
            85% 15%,
            95% 25%,
            89% 39%,
            100% 50%,
            89% 61%,
            95% 75%,
            85% 85%,
            75% 95%,
            61% 89%,
            50% 100%,
            39% 89%,
            25% 95%,
            15% 85%,
            5% 75%,
            11% 61%,
            0% 50%,
            11% 39%,
            5% 25%,
            15% 15%,
            25% 5%,
            39% 11%
        );
    }
</style>
