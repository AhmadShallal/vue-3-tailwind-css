<script setup>
import HandIcon from './HandIcon.vue'

defineProps({
  type: { type: String, required: true }, // rock | paper | scissors
  size: { type: String, default: 'md' }, // sm | md | lg
  clickable: { type: Boolean, default: false },
  winner: { type: Boolean, default: false },
})

const rings = {
  paper: 'from-blue-500 to-blue-700 shadow-[0_6px_0_hsl(229,64%,40%)]',
  scissors: 'from-gold-500 to-gold-600 shadow-[0_6px_0_hsl(28,76%,38%)]',
  rock: 'from-red-600 to-red-800 shadow-[0_6px_0_hsl(347,75%,30%)]',
}

const sizes = {
  sm: 'h-[clamp(4.5rem,18vw,6rem)] w-[clamp(4.5rem,18vw,6rem)] p-[clamp(0.5rem,2vw,0.75rem)]',
  md: 'h-[clamp(5.5rem,26vw,9rem)] w-[clamp(5.5rem,26vw,9rem)] p-[clamp(0.625rem,2.5vw,1rem)]',
  lg: 'h-[clamp(7rem,32vw,13rem)] w-[clamp(7rem,32vw,13rem)] p-[clamp(0.75rem,3vw,1.25rem)]',
}

</script>

<template>
  <button
    type="button"
    :disabled="!clickable"
    :class="[
      'group relative rounded-full bg-gradient-to-b transition-transform',
      rings[type],
      sizes[size],
      clickable ? 'cursor-pointer hover:scale-105 active:translate-y-1' : 'cursor-default',
    ]"
    :aria-label="type"
  >
    <!-- pulsing winner halo -->
    <span
      v-if="winner"
      class="pointer-events-none absolute left-1/2 top-1/2 -z-10 -translate-x-1/2 -translate-y-1/2 rounded-full"
    >
      <span class="absolute h-[150%] w-[150%] -translate-x-1/2 -translate-y-1/2 rounded-full bg-white/[0.03]"></span>
    </span>

    <!-- inner white disc -->
    <span
      class="flex h-full min-h-0 w-full min-w-0 items-center justify-center rounded-full bg-gradient-to-b from-[#e3e8f0] to-[#f4f6fb] shadow-[inset_0_6px_0_rgba(0,0,0,0.15)]"
    >
      <HandIcon :type="type" />
    </span>
  </button>
</template>
