<script setup>
import { ref, computed, watch } from 'vue'
import GameToken from './components/GameToken.vue'
import RulesModal from './components/RulesModal.vue'

const CHOICES = ['rock', 'paper', 'scissors']
// what each choice beats
const BEATS = {
  rock: 'scissors',
  paper: 'rock',
  scissors: 'paper',
}

const STORAGE_KEY = 'rps-score'
const INITIAL_SCORE = 12

const score = ref(loadScore())
const stage = ref('pick') // 'pick' | 'reveal'
const playerPick = ref(null)
const housePick = ref(null)
const houseRevealed = ref(false)
const showRules = ref(false)

function loadScore() {
  const saved = localStorage.getItem(STORAGE_KEY)
  if (saved === null) return INITIAL_SCORE
  const parsed = Number(saved)
  return Number.isFinite(parsed) ? parsed : INITIAL_SCORE
}

watch(score, (newScore) => {
  localStorage.setItem(STORAGE_KEY, String(newScore))
})

const result = computed(() => {
  if (!playerPick.value || !housePick.value || !houseRevealed.value) return null
  if (playerPick.value === housePick.value) return 'draw'
  return BEATS[playerPick.value] === housePick.value ? 'win' : 'lose'
})

function choose(type) {
  playerPick.value = type
  stage.value = 'reveal'
  houseRevealed.value = false
  housePick.value = CHOICES[Math.floor(Math.random() * 3)]

  // reveal the house pick after a brief delay
  setTimeout(() => {
    houseRevealed.value = true
    if (result.value === 'win') score.value++
    else if (result.value === 'lose') score.value = Math.max(0, score.value - 1)
  }, 1000)
}

function playAgain() {
  stage.value = 'pick'
  playerPick.value = null
  housePick.value = null
  houseRevealed.value = false
}
</script>

<template>
  <main class="mx-auto flex min-h-screen max-w-3xl flex-col px-6 py-8">
    <!-- Header -->
    <header
      class="flex items-center justify-between rounded-xl border-2 border-header-outline/50 p-4 sm:p-5"
    >
      <img
        src="/images/logo.png"
        alt="Rock Paper Scissors"
        class="h-[55px] w-auto sm:h-[70px]"
      />
      <div
        class="flex h-20 w-24 flex-col items-center justify-center rounded-md bg-gradient-to-b from-white to-gray-100 sm:h-24 sm:w-28"
      >
        <span class="text-xs font-semibold tracking-[0.2em] text-score-blue sm:text-sm">SCORE</span>
        <span class="text-4xl font-bold leading-none text-navy-900 sm:text-5xl">{{ score }}</span>
      </div>
    </header>

    <!-- Game area -->
    <section class="flex flex-1 flex-col items-center justify-center py-10">
      <!-- PICK stage: triangle of three tokens -->
      <div
        v-if="stage === 'pick'"
        class="relative mt-6 aspect-[30/34] w-full max-w-[min(100%,22.5rem)]"
      >
        <img
          src="/images/bg-triangle.png"
          alt=""
          class="absolute inset-0 h-full w-full object-contain"
          aria-hidden="true"
        />

        <!-- Paper (top-left) -->
        <div class="absolute left-0 top-0">
          <GameToken type="paper" size="md" clickable @click="choose('paper')" />
        </div>
        <!-- Scissors (top-right) -->
        <div class="absolute right-0 top-0">
          <GameToken type="scissors" size="md" clickable @click="choose('scissors')" />
        </div>
        <!-- Rock (bottom-center) -->
        <div class="absolute bottom-0 left-1/2 -translate-x-1/2">
          <GameToken type="rock" size="md" clickable @click="choose('rock')" />
        </div>
      </div>

      <!-- REVEAL stage -->
      <div
        v-else
        class="flex w-full flex-col items-center justify-center gap-10 sm:flex-row sm:items-center sm:justify-between sm:gap-4"
      >
        <!-- player -->
        <div class="flex flex-col items-center gap-8 sm:gap-16 order-1">
          <span class="text-base font-semibold tracking-[0.15em] text-white sm:text-lg">YOU PICKED</span>
          <div class="relative">
            <span
              v-if="result === 'win'"
              class="pointer-events-none absolute left-1/2 top-1/2 -z-10 -translate-x-1/2 -translate-y-1/2"
            >
              <span class="block h-72 w-72 rounded-full bg-white/[0.03] ring-[40px] ring-white/[0.02] sm:h-80 sm:w-80"></span>
            </span>
            <GameToken :type="playerPick" size="lg" :winner="result === 'win'" />
          </div>
        </div>

        <!-- result (center, desktop only inline) -->
        <div
          v-if="houseRevealed"
          class="order-3 flex flex-col items-center gap-4 sm:order-2"
        >
          <span class="text-5xl font-bold uppercase tracking-wide text-white sm:text-6xl">
            {{ result === 'win' ? 'You Win' : result === 'lose' ? 'You Lose' : 'Draw' }}
          </span>
          <button
            type="button"
            class="rounded-md bg-white px-12 py-3 text-sm font-semibold uppercase tracking-[0.15em] text-navy-900 transition-colors hover:text-red-600"
            @click="playAgain"
          >
            Play Again
          </button>
        </div>

        <!-- house -->
        <div class="flex flex-col items-center gap-8 sm:gap-16 order-2 sm:order-3">
          <span class="text-base font-semibold tracking-[0.15em] text-white sm:text-lg">THE HOUSE PICKED</span>
          <div class="relative">
            <span
              v-if="result === 'lose'"
              class="pointer-events-none absolute left-1/2 top-1/2 -z-10 -translate-x-1/2 -translate-y-1/2"
            >
              <span class="block h-72 w-72 rounded-full bg-white/[0.03] ring-[40px] ring-white/[0.02] sm:h-80 sm:w-80"></span>
            </span>
            <!-- empty placeholder while house is "thinking" -->
            <div
              v-if="!houseRevealed"
              class="h-[clamp(7rem,32vw,13rem)] w-[clamp(7rem,32vw,13rem)] rounded-full bg-black/20"
            ></div>
            <GameToken v-else :type="housePick" size="lg" :winner="result === 'lose'" />
          </div>
        </div>
      </div>
    </section>

    <!-- Rules button -->
    <footer class="flex justify-center sm:justify-end">
      <button
        type="button"
        class="rounded-lg border-2 border-header-outline/60 px-8 py-2 text-sm font-semibold uppercase tracking-[0.2em] text-white transition-colors hover:bg-white hover:text-navy-900"
        @click="showRules = true"
      >
        Rules
      </button>
    </footer>

    <RulesModal v-if="showRules" @close="showRules = false" />
  </main>
</template>
