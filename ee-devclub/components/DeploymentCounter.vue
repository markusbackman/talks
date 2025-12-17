<script setup lang="ts">
import { ref, onMounted, onUnmounted, watch } from 'vue'
import { useSlideContext, useNav } from '@slidev/client'

const props = withDefaults(defineProps<{
  maxCount?: number
  duration?: number // duration in ms
  startThrottle?: number
  endThrottle?: number
  delay?: number // delay before starting animation
  label?: string
}>(), {
  maxCount: 200,
  duration: 4000,
  startThrottle: 0.005,
  endThrottle: 1,
  delay: 500,
  label: 'deployments',
})

const count = ref(0)
const { $renderContext, $page } = useSlideContext()
const { currentSlideNo } = useNav()
let animationFrame: number | null = null
let startTime: number | null = null
let timeoutId: ReturnType<typeof setTimeout> | null = null

function easeOutQuad(t: number): number {
  return t * (2 - t)
}

function updateSpaceThrottle(progress: number) {
  const spaceInstance = (window as any).__spaceInstance
  if (spaceInstance) {
    const throttle = props.startThrottle + (props.endThrottle - props.startThrottle) * progress
    spaceInstance.throttle = throttle
  }
}

function animate(timestamp: number) {
  if (!startTime) startTime = timestamp

  const elapsed = timestamp - startTime
  const progress = Math.min(elapsed / props.duration, 1)
  const easedProgress = easeOutQuad(progress)

  count.value = Math.floor(easedProgress * props.maxCount)
  updateSpaceThrottle(easedProgress)

  if (progress < 1) {
    animationFrame = requestAnimationFrame(animate)
  } else {
    count.value = props.maxCount
    updateSpaceThrottle(1)
  }
}

function startAnimation() {
  // Reset state
  stopAnimation()
  count.value = 0
  startTime = null
  updateSpaceThrottle(0)

  timeoutId = setTimeout(() => {
    animationFrame = requestAnimationFrame(animate)
  }, props.delay)
}

function stopAnimation() {
  if (animationFrame) {
    cancelAnimationFrame(animationFrame)
    animationFrame = null
  }
  if (timeoutId) {
    clearTimeout(timeoutId)
    timeoutId = null
  }
  startTime = null
}

// Watch for when this slide becomes active
watch(currentSlideNo, (newSlideNo) => {
  if (newSlideNo === $page.value) {
    startAnimation()
  } else {
    stopAnimation()
    count.value = 0
    updateSpaceThrottle(0)
  }
}, { immediate: true })

onMounted(() => {
  if (currentSlideNo.value === $page.value && $renderContext.value === 'slide') {
    startAnimation()
  }
})

onUnmounted(() => {
  stopAnimation()
  updateSpaceThrottle(0)
})
</script>

<template>
  <div class="deployment-counter">
    <div class="counter-value">{{ count }}</div>
    <div class="counter-label">{{ label }}</div>
  </div>
</template>

<style scoped>
.deployment-counter {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.counter-value {
  font-size: 12rem;
  font-weight: bold;
  line-height: 1;
  background: linear-gradient(135deg, #06b6d4, #8b5cf6, #f97316);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  text-shadow: 0 0 80px rgba(6, 182, 212, 0.5);
}

.counter-label {
  font-size: 2rem;
  text-transform: uppercase;
  letter-spacing: 0.5em;
  opacity: 0.7;
  margin-top: 1rem;
}
</style>
