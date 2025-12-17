<script setup lang="ts">
import { ref, computed, onMounted, watch, nextTick } from 'vue'

const props = defineProps<{
  tracks: string[]
  loop?: boolean
}>()

const currentIndex = ref(0)
const audioRef = ref<HTMLAudioElement | null>(null)
const isPlaying = ref(false)

const currentTrack = ref(props.tracks[0])

const trackTitle = computed(() => {
  return currentTrack.value
    .replace(/^\/music\//, '')
    .replace(/\.mp3$/i, '')
})

function playNext() {
  const nextIndex = currentIndex.value + 1
  if (nextIndex < props.tracks.length) {
    currentIndex.value = nextIndex
    currentTrack.value = props.tracks[nextIndex]
  } else if (props.loop) {
    currentIndex.value = 0
    currentTrack.value = props.tracks[0]
  }
}

function handleEnded() {
  playNext()
}

function handlePlay() {
  isPlaying.value = true
}

function handlePause() {
  isPlaying.value = false
}

watch(currentTrack, async () => {
  await nextTick()
  if (audioRef.value) {
    audioRef.value.load()
    audioRef.value.play().catch(() => {
      isPlaying.value = false
    })
  }
})

function togglePlayback() {
  if (!audioRef.value) return

  if (isPlaying.value) {
    audioRef.value.pause()
  } else {
    audioRef.value.play().catch(() => {
      isPlaying.value = false
    })
  }
}

function playPrevious() {
  const prevIndex = currentIndex.value - 1
  if (prevIndex >= 0) {
    currentIndex.value = prevIndex
    currentTrack.value = props.tracks[prevIndex]
  } else if (props.loop) {
    currentIndex.value = props.tracks.length - 1
    currentTrack.value = props.tracks[props.tracks.length - 1]
  }
}

function skipNext() {
  playNext()
}

onMounted(() => {
  if (audioRef.value) {
    audioRef.value.play().catch(() => {
      isPlaying.value = false
    })
  }
})
</script>

<template>
  <div class="audio-playlist">
    <audio
      ref="audioRef"
      :src="currentTrack"
      @ended="handleEnded"
      @play="handlePlay"
      @pause="handlePause"
    />
    <div class="audio-playlist__title">{{ trackTitle }}</div>
    <div class="audio-playlist__controls">
      <button
        class="audio-playlist__btn audio-playlist__btn--small"
        @click="playPrevious"
        title="Previous"
      >
        <span class="audio-playlist__icon--skip">&#9664;&#9664;</span>
      </button>
      <button
        class="audio-playlist__btn"
        @click="togglePlayback"
        :title="isPlaying ? 'Pause' : 'Play'"
      >
        <span v-if="isPlaying" class="audio-playlist__icon">&#10074;&#10074;</span>
        <span v-else class="audio-playlist__icon audio-playlist__icon--play">&#9658;</span>
      </button>
      <button
        class="audio-playlist__btn audio-playlist__btn--small"
        @click="skipNext"
        title="Next"
      >
        <span class="audio-playlist__icon--skip">&#9654;&#9654;</span>
      </button>
    </div>
  </div>
</template>

<style scoped>
.audio-playlist {
  position: fixed;
  bottom: 16px;
  right: 16px;
  z-index: 100;
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 6px;
}

.audio-playlist__title {
  background: rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(8px);
  border-radius: 12px;
  padding: 4px 12px;
  color: white;
  font-size: 11px;
  text-align: right;
  opacity: 0.9;
}

.audio-playlist__controls {
  display: flex;
  align-items: center;
  gap: 6px;
  background: rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(8px);
  border-radius: 24px;
  padding: 4px;
}

.audio-playlist__btn {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: none;
  background: rgba(255, 255, 255, 0.15);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s;
}

.audio-playlist__btn--small {
  width: 32px;
  height: 32px;
}

.audio-playlist__btn:hover {
  background: rgba(255, 255, 255, 0.25);
}

.audio-playlist__icon {
  color: white;
  font-size: 12px;
  letter-spacing: -3px;
}

.audio-playlist__icon--play {
  font-size: 16px;
  letter-spacing: normal;
  margin-left: 2px;
}

.audio-playlist__icon--skip {
  color: white;
  font-size: 10px;
  letter-spacing: -4px;
}
</style>
