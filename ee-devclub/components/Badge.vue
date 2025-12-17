<script setup lang="ts">
import { computed } from 'vue'

type ColorVariant = 'red' | 'green' | 'gray' | 'yellow' | 'blue'
type SizeVariant = 'sm' | 'md' | 'lg'

const props = defineProps<{
  title: string
  subtitle: string
  color?: ColorVariant | string
  size?: SizeVariant
  stars?: number
  autoAnimate?: boolean
}>()

const colorValue = computed(() => props.color ?? 'blue')
const sizeValue = computed(() => props.size ?? 'md')
const starsCount = computed(() => props.stars ?? 5)

const colorVariants = ['red', 'green', 'gray', 'yellow', 'blue']
const isCustomColor = computed(() => !colorVariants.includes(colorValue.value))

const colorClass = computed(() => {
  if (isCustomColor.value) return ''
  return `badge--${colorValue.value}`
})

const customColorStyle = computed(() => {
  if (!isCustomColor.value) return {}
  return {
    '--badge-primary': colorValue.value,
  }
})

const sizeClass = computed(() => `badge--${sizeValue.value}`)
const autoAnimateValue = computed(() => props.autoAnimate ?? false)

// Generate star offsets for spread animation
const starOffsets = computed(() => {
  const count = starsCount.value
  const spread = 6
  return Array.from({ length: count }, (_, i) => {
    const center = (count - 1) / 2
    return (i - center) * spread
  })
})
</script>

<template>
  <div
    class="badge"
    :class="[colorClass, sizeClass, { 'badge--auto-animate': autoAnimateValue }]"
    :style="customColorStyle"
  >
    <!-- SVG Shield Background -->
    <svg class="badge__shield" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 216 232" preserveAspectRatio="xMidYMid meet">
      <path
        fill="#2B2B2B"
        d="M207,0C171.827,0.001,43.875,0.004,9.003,0c-5.619-0.001-9,3.514-9,9c0,28.23-0.006,151.375,0,169c0.005,13.875,94.499,54,107.999,54S216,191.57,216,178V9C216,3.298,212.732,0,207,0z"
      />
    </svg>

    <!-- Title Banner -->
    <div class="badge__title font-badge-title" v-html="title" />

    <!-- Subtitle -->
    <div class="badge__subtitle font-badge-subtitle">
      {{ subtitle }}
    </div>

    <!-- Stars -->
    <div class="badge__stars">
      <span
        v-for="(offset, index) in starOffsets"
        :key="index"
        class="badge__star"
        :style="{ '--star-offset': `${offset}px` }"
      >&#9733;</span>
    </div>
  </div>
</template>

<style scoped>
.badge {
  position: relative;
  display: inline-flex;
  flex-direction: column;
  align-items: center;

  --badge-primary: #3498db;
  --badge-secondary: #2B2B2B;
}

/* Size variants */
.badge--sm {
  width: 108px;
  height: 116px;
}

.badge--md {
  width: 162px;
  height: 174px;
}

.badge--lg {
  width: 216px;
  height: 232px;
}

/* Color variants */
.badge--red {
  --badge-primary: #DC514E;
}

.badge--green {
  --badge-primary: #2ecc71;
}

.badge--gray {
  --badge-primary: #95a5a6;
}

.badge--yellow {
  --badge-primary: #f1c40f;
}

.badge--blue {
  --badge-primary: #3498db;
}

.badge__shield {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  filter: drop-shadow(0 4px 12px rgba(0, 0, 0, 0.4));
}

.badge__title {
  position: relative;
  z-index: 1;
  background: var(--badge-primary);
  color: white;
  text-align: center;
  width: 90%;
  margin-top: 8%;
  padding: 8% 4%;
  border-radius: 6px 6px 0 0;
  font-weight: 700;
  text-transform: uppercase;
  line-height: 1.2;
}

.badge--sm .badge__title {
  font-size: 0.5em;
  padding: 5% 3%;
}

.badge--md .badge__title {
  font-size: 0.85em;
}

.badge--lg .badge__title {
  font-size: 1.1em;
}

.badge__subtitle {
  position: relative;
  z-index: 1;
  color: white;
  text-align: center;
  margin-top: 12%;
  padding: 0 8%;
}

.badge--sm .badge__subtitle {
  font-size: 0.6em;
  margin-top: 8%;
}

.badge--md .badge__subtitle {
  font-size: 1.2em;
}

.badge--lg .badge__subtitle {
  font-size: 1.5em;
}

.badge__stars {
  position: relative;
  z-index: 1;
  display: flex;
  justify-content: center;
  margin-top: auto;
  margin-bottom: 12%;
  gap: 2px;
}

.badge__star {
  color: var(--badge-primary);
  transition: transform 0.3s ease-out;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.3);
}

.badge--sm .badge__star {
  font-size: 0.4em;
}

.badge--md .badge__star {
  font-size: 0.7em;
}

.badge--lg .badge__star {
  font-size: 0.9em;
}

/* Hover animation - stars spread */
.badge:hover .badge__star {
  transform: translateX(var(--star-offset, 0));
}

/* Auto-animate - slow pulsing star spread */
.badge--auto-animate .badge__star {
  animation: star-pulse 3s ease-in-out infinite;
}

@keyframes star-pulse {
  0%, 100% {
    transform: translateX(0);
  }
  50% {
    transform: translateX(var(--star-offset, 0));
  }
}
</style>
