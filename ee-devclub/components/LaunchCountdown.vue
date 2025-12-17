<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

const props = withDefaults(defineProps<{
  target: string
  startThrottle?: number
  endThrottle?: number
  accelerationWindow?: number // seconds before launch to start accelerating
}>(), {
  startThrottle: 0.005,
  endThrottle: 1,
  accelerationWindow: 120, // 2 minutes
})

const remaining = ref(0)
const launched = ref(false)
let intervalId: ReturnType<typeof setInterval> | null = null

const targetTime = computed(() => new Date(props.target).getTime())

const hours = computed(() => Math.floor(remaining.value / 3600))
const minutes = computed(() => Math.floor((remaining.value % 3600) / 60))
const seconds = computed(() => remaining.value % 60)

const formattedTime = computed(() => {
  const h = String(hours.value).padStart(2, '0')
  const m = String(minutes.value).padStart(2, '0')
  const s = String(seconds.value).padStart(2, '0')
  return `T-${h}:${m}:${s}`
})

function updateSpaceThrottle(throttle: number) {
  const spaceInstance = (window as any).__spaceInstance
  if (spaceInstance) {
    spaceInstance.throttle = throttle
  }
}

function calculateRemaining() {
  const now = Date.now()
  const diff = Math.floor((targetTime.value - now) / 1000)
  return Math.max(0, diff)
}

function tick() {
  remaining.value = calculateRemaining()

  if (remaining.value <= 0 && !launched.value) {
    launched.value = true
    updateSpaceThrottle(props.endThrottle)
    if (intervalId) {
      clearInterval(intervalId)
      intervalId = null
    }
  } else if (remaining.value <= props.accelerationWindow) {
    // Only start accelerating within the acceleration window (last N seconds)
    // Calculate progress (0 at start of window, 1 at launch)
    const progress = 1 - (remaining.value / props.accelerationWindow)
    // Apply cubic ease-in curve for dramatic acceleration near the end
    const easedProgress = progress * progress * progress
    // Interpolate throttle
    const throttle = props.startThrottle + (props.endThrottle - props.startThrottle) * easedProgress
    updateSpaceThrottle(throttle)
  } else {
    // Before the acceleration window, keep at start throttle
    updateSpaceThrottle(props.startThrottle)
  }
}

onMounted(() => {
  updateSpaceThrottle(props.startThrottle)
  remaining.value = calculateRemaining()

  if (remaining.value > 0) {
    intervalId = setInterval(tick, 1000)
  } else {
    launched.value = true
    updateSpaceThrottle(props.endThrottle)
  }
})

onUnmounted(() => {
  if (intervalId) {
    clearInterval(intervalId)
    intervalId = null
  }
})
</script>

<template>
  <div class="launch-countdown">
    <template v-if="!launched">
      <div class="countdown-value">{{ formattedTime }}</div>
      <div class="countdown-label">until liftoff</div>
    </template>
    <template v-else>
      <div class="countdown-value liftoff">LIFTOFF!</div>
      <div class="rocket">🚀</div>
    </template>
  </div>
</template>

<style scoped>
.launch-countdown {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.countdown-value {
  font-size: 8rem;
  font-weight: bold;
  font-family: 'JetBrains Mono', 'Fira Code', monospace;
  line-height: 1;
  background: linear-gradient(135deg, #06b6d4, #8b5cf6, #f97316);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  text-shadow: 0 0 80px rgba(6, 182, 212, 0.5);
  letter-spacing: 0.05em;
}

.countdown-value.liftoff {
  font-size: 10rem;
  animation: pulse 0.5s ease-in-out infinite alternate;
}

.countdown-label {
  font-size: 1.5rem;
  text-transform: uppercase;
  letter-spacing: 0.5em;
  opacity: 0.7;
  margin-top: 1rem;
}

.rocket {
  font-size: 6rem;
  margin-top: 1rem;
  animation: launch 1s ease-out forwards;
}

@keyframes pulse {
  from {
    transform: scale(1);
  }
  to {
    transform: scale(1.05);
  }
}

@keyframes launch {
  0% {
    transform: translateY(0) scale(1);
    opacity: 1;
  }
  100% {
    transform: translateY(-100px) scale(1.5);
    opacity: 0.8;
  }
}
</style>
