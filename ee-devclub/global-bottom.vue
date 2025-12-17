<script setup lang="ts">
import { useNav } from '@slidev/client'
/**
 * A new glow effect system powered by blured polygons
 *
 * Properties:
 * - glow: 'left' | 'right' | 'top' | 'bottom' | 'full' -  Distribution of the polygons points
 * - glowOpacity: number - Opacity of the polygons (4)
 * - glowHue: number - Hue shift for the polygons (default: 0)
 * - glowSeed: string | false - Seed for the stable random distribution (default: 'default')
 * - spaceTravel: boolean - Enable space travel animation
 * - spaceThrottle: number - Speed of space travel (0-1, default: 0.5)
 * - spaceOpacity: number - Opacity of space travel (0-1, default: 0.8)
 */
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'

// Seeded random number generator (replaces seedrandom dependency)
function mulberry32(seed: number) {
  return function() {
    let t = seed += 0x6D2B79F5
    t = Math.imul(t ^ t >>> 15, t | 1)
    t ^= t + Math.imul(t ^ t >>> 7, t | 61)
    return ((t ^ t >>> 14) >>> 0) / 4294967296
  }
}

function stringToSeed(str: string): number {
  let hash = 0
  for (let i = 0; i < str.length; i++) {
    hash = ((hash << 5) - hash) + str.charCodeAt(i)
    hash |= 0
  }
  return hash
}

const { currentSlideRoute } = useNav()

export type Range = [number, number]

export type Distribution =
  | 'full'
  | 'top'
  | 'bottom'
  | 'left'
  | 'right'
  | 'top-left'
  | 'top-right'
  | 'bottom-left'
  | 'bottom-right'
  | 'center'
  | 'topmost'

const formatter = computed(() => (currentSlideRoute.value.meta?.slide as any)?.frontmatter || {})
const isFalsy = (val: any) => val === false || val === 'false'
const glowEnabled = computed(() => !isFalsy(formatter.value.glow) && !isFalsy(formatter.value.glowEnabled))
const distribution = computed(() => (isFalsy(formatter.value.glow) ? 'full' : (formatter.value.glow || 'full')) as Distribution)
const opacity = computed<number>(() => glowEnabled.value ? +(formatter.value.glowOpacity ?? 0.4) : 0)
const hue = computed<number>(() => +(formatter.value.glowHue || 0))
const seed = computed<string>(() => (formatter.value.glowSeed === 'false' || formatter.value.glowSeed === false)
  ? Date.now().toString()
  : formatter.value.glowSeed || 'default',
)
const overflow = 0.3
const disturb = 0.3
const disturbChance = 0.3

function distributionToLimits(distribution: Distribution) {
  const min = -0.2
  const max = 1.2
  let x: Range = [min, max]
  let y: Range = [min, max]

  function intersection(a: Range, b: Range): Range {
    return [Math.max(a[0], b[0]), Math.min(a[1], b[1])]
  }

  const limits = distribution.split('-')

  for (const limit of limits) {
    switch (limit) {
      case 'topmost':
        y = intersection(y, [-0.5, 0])
        break
      case 'top':
        y = intersection(y, [min, 0.6])
        break
      case 'bottom':
        y = intersection(y, [0.4, max])
        break
      case 'left':
        x = intersection(x, [min, 0.6])
        break
      case 'right':
        x = intersection(x, [0.4, max])
        break
      case 'xcenter':
        x = intersection(x, [0.25, 0.75])
        break
      case 'ycenter':
        y = intersection(y, [0.25, 0.75])
        break
      case 'center':
        x = intersection(x, [0.25, 0.75])
        y = intersection(y, [0.25, 0.75])
        break
      case 'full':
        x = intersection(x, [0, 1])
        y = intersection(y, [0, 1])
        break
      default:
        break
    }
  }

  return { x, y }
}

function distance2([x1, y1]: Range, [x2, y2]: Range) {
  return (x2 - x1) ** 2 + (y2 - y1) ** 2
}

function usePloy(number = 16) {
  function getPoints(): Range[] {
    const limits = distributionToLimits(distribution.value)
    const rng = mulberry32(stringToSeed(`${seed.value}-${currentSlideRoute.value.no}`))
    function randomBetween([a, b]: Range) {
      return rng() * (b - a) + a
    }
    function applyOverflow(random: number, overflow: number) {
      random = random * (1 + overflow * 2) - overflow
      return rng() < disturbChance ? random + (rng() - 0.5) * disturb : random
    }
    return Array.from({ length: number })
      .fill(0)
      .map(() => [
        applyOverflow(randomBetween(limits.x), overflow),
        applyOverflow(randomBetween(limits.y), overflow),
      ])
  }

  const points = ref(getPoints())
  const poly = computed(() => points.value.map(([x, y]) => `${x * 100}% ${y * 100}%`).join(', '))

  function jumpPoints() {
    const newPoints = new Set(getPoints())
    points.value = points.value.map((o) => {
      let minDistance = Number.POSITIVE_INFINITY
      let closest: Range | undefined
      for (const n of newPoints) {
        const d = distance2(o, n)
        if (d < minDistance) {
          minDistance = d
          closest = n
        }
      }
      newPoints.delete(closest)
      return closest
    })
  }

  watch(currentSlideRoute, () => {
    jumpPoints()
  })

  return poly
}

const poly1 = usePloy(10)
const poly2 = usePloy(6)
const poly3 = usePloy(3)

// Space Travel Animation
const spaceCanvasRef = ref<HTMLCanvasElement | null>(null)
let spaceInstance: any = null

const spaceEnabled = computed(() => !!formatter.value.spaceTravel)
const spaceThrottle = computed(() => +(formatter.value.spaceThrottle ?? 0.5))
const spaceOpacity = computed(() => +(formatter.value.spaceOpacity ?? 0.8))

watch([spaceEnabled, spaceThrottle], ([isEnabled, speed]) => {
  if (spaceInstance) {
    spaceInstance.throttle = speed
    if (isEnabled) {
      spaceInstance.resume()
    } else {
      spaceInstance.pause()
    }
  }
}, { immediate: false })

function handleResize() {
  spaceInstance?.resize()
}

onMounted(async () => {
  if (spaceCanvasRef.value) {
    try {
      const { default: SpaceTravel } = await import('space-travel')
      spaceInstance = new SpaceTravel({
        canvas: spaceCanvasRef.value,
        throttle: spaceThrottle.value,
      })
      spaceInstance.start()
      if (!spaceEnabled.value) {
        spaceInstance.pause()
      }
      window.addEventListener('resize', handleResize)
      // Expose space instance for dynamic control from components
      ;(window as any).__spaceInstance = spaceInstance
    } catch (e) {
      console.error('Failed to load SpaceTravel:', e)
    }
  }
})

onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
  spaceInstance?.pause()
  spaceInstance = null
})
</script>

<template>
  <div>
    <!-- Space Travel Canvas (z-index -11, behind glow) -->
    <canvas
      ref="spaceCanvasRef"
      class="space-canvas"
      :style="{ opacity: spaceEnabled ? spaceOpacity : 0 }"
    />
    <!-- Glow Effect (z-index -10) -->
    <div
      class="bg transform-gpu overflow-hidden pointer-events-none"
      :style="{ filter: `blur(70px) hue-rotate(${hue}deg)` }"
      aria-hidden="true"
    >
      <div
        class="clip bg-gradient-to-r from-[#18549a] to-[#12238b]"
        :style="{ 'clip-path': `polygon(${poly1})`, 'opacity': opacity }"
      />
      <div
        class="clip bg-gradient-to-l from-[#18549a] to-[#12238b]"
        :style="{ 'clip-path': `polygon(${poly2})`, 'opacity': opacity }"
      />
      <div
        class="clip bg-gradient-to-t from-[#01b6d1] to-[#aaf7ff]"
        :style="{ 'clip-path': `polygon(${poly3})`, 'opacity': 0.2 }"
      />
    </div>
  </div>
</template>

<style scoped>
.space-canvas {
  position: absolute;
  inset: 0;
  z-index: -11;
  width: 100%;
  height: 100%;
  transition: opacity 0.5s ease;
  pointer-events: none;
}

.bg,
.clip {
  transition: all 2.5s ease;
}

.bg {
  position: absolute;
  inset: 0;
  z-index: -10;
}

.clip {
  clip-path: circle(75%);
  aspect-ratio: 16 / 9;
  position: absolute;
  inset: 0;
}

.light .clip {
  opacity: 1 !important;
}
</style>
