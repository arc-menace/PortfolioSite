<script setup lang="ts">
import { computed } from 'vue'
import { useThemeColors } from '../../composables/useThemeColors'

const props = defineProps<{
    /** File name in public/images/two-weeks/, without the -light / -dark suffix. */
    name: string
    alt: string
    width: number
    height: number
    /** A tighter capture for phones, where a full window would be too small to read. */
    narrow?: { name: string; width: number; height: number }
}>()

const { currentMode } = useThemeColors()

const src = (name: string) => `/images/two-weeks/${name}-${currentMode.value}.webp`
const wideSrc = computed(() => src(props.name))
const narrowSrc = computed(() => props.narrow && src(props.narrow.name))
</script>

<template>
    <picture class="screenshot">
        <source v-if="narrow" media="(max-width: 600px)" :srcset="narrowSrc" :width="narrow.width" :height="narrow.height" />
        <img :src="wideSrc" :alt="alt" :width="width" :height="height" loading="lazy" decoding="async" />
    </picture>
</template>

<style scoped>
.screenshot {
    display: block;
}

.screenshot img {
    display: block;
    width: 100%;
    height: auto;
    box-sizing: border-box;
    border: 1px solid var(--hairline);
    border-radius: 10px;
}
</style>
