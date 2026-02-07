<script setup lang="ts">
import { ref, useTemplateRef } from 'vue';

defineProps<{
    src: string | undefined
}>()

const videoPlayer = useTemplateRef<HTMLVideoElement>("video")

const emit = defineEmits<{
  (e: 'canplay'): void
}>()

const stats = ref({ resolution: "", duration: "" })

const updateStats = (e: Event) => {
    const videoEl = e.target as HTMLVideoElement
    stats.value.resolution = `${videoEl.videoWidth}x${videoEl.videoHeight}`
    stats.value.duration = videoEl.duration.toFixed(2)
    emit("canplay")
}

const makePreview = (canvas: HTMLCanvasElement) => {
  const videoEl = videoPlayer.value
  const ctx = canvas.getContext('2d')
  canvas.width = videoEl.videoWidth
  canvas.height = videoEl.videoHeight
  ctx.drawImage(videoEl, 0, 0, videoEl.videoWidth, videoEl.videoHeight)
}

defineExpose({
  makePreview,
})
</script>

<template>
    <div class="player">
        <video ref="video" controls :src="src" @canplay="updateStats"></video>
        <div class="stats" v-if="stats.duration">Разрешение: {{ stats.resolution }} Длительность: {{ stats.duration }} сек.</div>
    </div>
</template>

<style scoped>
.player {
    display: flex;
    flex-direction: column;
    align-items: center;
}

.player video {
    flex: 1;
}

.stats {
    margin-top: 10px;
}
</style>