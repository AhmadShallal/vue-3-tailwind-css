<script setup>
defineProps({
  type: { type: String, required: true }, // 'rock' | 'paper' | 'scissors'
})

const icons = {
  rock: '/images/icon-rock.png',
  paper: '/images/icon-paper.png',
  scissors: '/images/icon-scissors.png',
}
</script>

<template>
  <img
    :src="icons[type]"
    :alt="type"
    decoding="async"
    draggable="false"
    class="hand-icon pointer-events-none max-h-full max-w-full select-none object-contain"
  />
</template>

<style scoped>
.hand-icon {
  width: clamp(1.75rem, 55%, 5rem);
  height: clamp(1.75rem, 55%, 5rem);
}
</style>
