<script setup>
defineEmits(['close'])
</script>

<template>
  <div
    class="fixed inset-0 z-50 flex items-center justify-center bg-black/50 px-4"
    @click.self="$emit('close')"
  >
    <div class="w-full max-w-sm rounded-lg bg-white p-8">
      <div class="flex items-center justify-between">
        <h2 class="text-2xl font-bold tracking-wide text-navy-900">RULES</h2>
        <button
          type="button"
          class="transition-opacity hover:opacity-70"
          aria-label="Close rules"
          @click="$emit('close')"
        >
          <img src="/images/icon-close.png" alt="" class="h-6 w-6" />
        </button>
      </div>

      <img
        src="/images/image-rules.png"
        alt="Game rules: Scissors beats Paper, Paper beats Rock, Rock beats Scissors"
        class="mt-8 w-full"
      />
    </div>
  </div>
</template>
