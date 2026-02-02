<script setup lang="ts">
import { nextTick, ref } from 'vue'
import proposalImage from './assets/something.jpg'

const isOpen = ref(false)
const saidYes = ref(false)
const arenaRef = ref<HTMLElement | null>(null)
const noButtonRef = ref<HTMLElement | null>(null)
const noPosition = ref({ x: 0, y: 0 })
const dodgeCount = ref(0)
type ConfettiPiece = {
  id: number
  left: number
  delay: number
  duration: number
  drift: number
  rotation: number
  color: string
  size: number
}
const confettiPieces = ref<ConfettiPiece[]>([])

function openCard() {
  isOpen.value = true
  nextTick(() => {
    placeNoButton()
  })
}

function placeNoButton() {
  const arena = arenaRef.value
  const button = noButtonRef.value
  if (!arena || !button) return

  dodgeCount.value = 0
  noPosition.value = {
    x: Math.max(14, arena.clientWidth - button.offsetWidth - 20),
    y: Math.max(14, arena.clientHeight / 2 - button.offsetHeight / 2),
  }
}

function moveNoButton(event: MouseEvent) {
  if (!isOpen.value || saidYes.value) return

  const arena = arenaRef.value
  const button = noButtonRef.value
  if (!arena || !button) return

  const rect = arena.getBoundingClientRect()
  const cursorX = event.clientX - rect.left
  const cursorY = event.clientY - rect.top
  const centerX = noPosition.value.x + button.offsetWidth / 2
  const centerY = noPosition.value.y + button.offsetHeight / 2

  const distance = Math.hypot(cursorX - centerX, cursorY - centerY)
  if (distance > 150) return

  const min = 12
  const maxX = arena.clientWidth - button.offsetWidth - min
  const maxY = arena.clientHeight - button.offsetHeight - min
  const targetX = cursorX < arena.clientWidth / 2 ? maxX : min
  const targetY = cursorY < arena.clientHeight / 2 ? maxY : min

  dodgeCount.value += 1
  const escapeFactor = Math.min(0.46 + dodgeCount.value * 0.12, 1)
  let nextX =
    noPosition.value.x + (targetX - noPosition.value.x) * escapeFactor + (Math.random() - 0.5) * 20
  let nextY =
    noPosition.value.y + (targetY - noPosition.value.y) * escapeFactor + (Math.random() - 0.5) * 20

  nextX = Math.min(Math.max(nextX, min), maxX)
  nextY = Math.min(Math.max(nextY, min), maxY)

  noPosition.value = { x: nextX, y: nextY }
}

function sayYes() {
  saidYes.value = true
  launchConfetti()
}

function launchConfetti() {
  const colors = ['#ff5d8f', '#ff8fb0', '#7ed7ff', '#ffd166', '#ffffff']
  const makeBurst = (count: number, startId: number, delayOffset = 0) =>
    Array.from({ length: count }, (_, i) => ({
      id: startId + i,
      left: Math.random() * 100,
      delay: delayOffset + Math.random() * 0.55,
      duration: 3.2 + Math.random() * 2.4,
      drift: -220 + Math.random() * 440,
      rotation: -420 + Math.random() * 840,
      color: colors[Math.floor(Math.random() * colors.length)] ?? '#ff5d8f',
      size: 8 + Math.random() * 12,
    }))

  confettiPieces.value = [...makeBurst(200, 0), ...makeBurst(120, 200, 0.35)]
}
</script>

<template>
  <main class="scene">
    <section v-if="!isOpen" class="envelope">
      <p class="to">To: Neetu Mathews</p>
      <h1>Open Me 💌</h1>
      <p class="note">A tiny surprise from someone who really likes you.</p>
      <button class="open-btn" @click="openCard">Open Card</button>
    </section>

    <section
      v-else
      class="card"
    >
      <p class="tiny">For my favorite person,</p>
      <h1>Neetu Mathews, will you be my Valentine? 🩷🩵</h1>
      <p class="subtitle handwritten">
        I promise chocolate molten lava cake, chicken alfredo, and In-N-Out for the rest of
        your life. I love you soooo much.
      </p>

      <div class="proposal-art-wrap">
        <img :src="proposalImage" alt="Romantic proposal art" class="proposal-image" />
      </div>

      <div ref="arenaRef" class="buttons" @mousemove="moveNoButton" @mouseleave="placeNoButton">
        <button class="yes-btn" @click="sayYes">YES 💘</button>
        <button
          ref="noButtonRef"
          class="no-btn"
          :style="{ left: `${noPosition.x}px`, top: `${noPosition.y}px` }"
        >
          No 🙈
        </button>
      </div>

      <p v-if="saidYes" class="yes-message">Best decision ever. Date night confirmed ✨</p>
    </section>

    <div v-if="confettiPieces.length" class="confetti-layer" aria-hidden="true">
      <span
        v-for="piece in confettiPieces"
        :key="piece.id"
        class="confetti-piece"
        :style="{
          left: `${piece.left}vw`,
          animationDelay: `${piece.delay}s`,
          animationDuration: `${piece.duration}s`,
          '--drift': `${piece.drift}px`,
          '--rot': `${piece.rotation}deg`,
          width: `${piece.size}px`,
          height: `${piece.size * 1.7}px`,
          background: piece.color,
        }"
      />
    </div>
  </main>
</template>

<style scoped>
.scene {
  width: 100%;
  min-height: 100dvh;
  display: grid;
  place-items: center;
  padding: 24px;
}

.envelope,
.card {
  width: min(760px, 96vw);
  border-radius: 28px;
  border: 1px solid rgba(122, 30, 61, 0.18);
  background:
    radial-gradient(circle at 20% 16%, rgba(255, 255, 255, 0.55), transparent 38%),
    linear-gradient(150deg, rgba(255, 237, 242, 0.96), rgba(255, 248, 233, 0.94));
  box-shadow: 0 20px 60px rgba(128, 40, 70, 0.2);
}

.envelope {
  text-align: center;
  padding: 48px 30px;
  animation: rise 650ms ease;
}

.to {
  margin: 0;
  font: 600 1rem/1.2 'Trebuchet MS', 'Gill Sans', sans-serif;
  letter-spacing: 0.06em;
  color: #7a1e3d;
}

h1 {
  margin: 12px 0 10px;
  font: 700 clamp(1.9rem, 4.8vw, 3rem) / 1.08 'Didot', 'Bodoni MT', serif;
  color: #5a1831;
}

.note,
.subtitle,
.tiny {
  margin: 0;
  color: #7e3c53;
  font-family: 'Trebuchet MS', 'Gill Sans', sans-serif;
}

.note {
  margin-bottom: 20px;
}

.open-btn,
.yes-btn,
.no-btn {
  border: 0;
  cursor: pointer;
  transition: transform 220ms ease, box-shadow 220ms ease;
}

.open-btn {
  padding: 14px 26px;
  border-radius: 999px;
  background: linear-gradient(90deg, #cf3f70, #e67194);
  color: #fff;
  font: 700 1rem/1 'Trebuchet MS', 'Gill Sans', sans-serif;
}

.open-btn:hover,
.yes-btn:hover {
  transform: translateY(-2px) scale(1.01);
}

.card {
  position: relative;
  overflow: hidden;
  padding: 38px 28px 150px;
  animation: open 700ms ease;
}

.tiny {
  text-transform: uppercase;
  letter-spacing: 0.12em;
  font-size: 0.78rem;
}

.subtitle {
  margin: 8px auto 22px;
  max-width: 100%;
}

.handwritten {
  font-family: 'Brush Script MT', 'Lucida Handwriting', 'Snell Roundhand', cursive;
  font-size: clamp(1.5rem, 3.8vw, 2.1rem);
  line-height: 1.18;
  color: #8a3354;
}

.proposal-art-wrap {
  margin: 0 auto 16px;
  width: 100%;
  border-radius: 20px;
  overflow: hidden;
  border: 1px solid rgba(122, 30, 61, 0.15);
  background: linear-gradient(180deg, #fff2f6, #ffecec);
}

.proposal-image {
  width: 100%;
  display: block;
}

.proposal-image {
  object-fit: cover;
  max-height: 320px;
}

.buttons {
  min-height: 220px;
  position: relative;
  margin-top: 8px;
  text-align: center;
}

.yes-btn {
  margin-top: 30px;
  padding: 18px 58px;
  border-radius: 999px;
  background: linear-gradient(95deg, #d83d76, #ff8aa8);
  color: #fff;
  font: 800 clamp(1.1rem, 2.7vw, 1.5rem) / 1 'Trebuchet MS', 'Gill Sans', sans-serif;
  box-shadow:
    0 16px 34px rgba(202, 66, 113, 0.28),
    inset 0 1px 0 rgba(255, 255, 255, 0.35);
}

.no-btn {
  position: absolute;
  padding: 14px 24px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.72);
  color: #8b3953;
  border: 1px solid rgba(216, 92, 134, 0.35);
  box-shadow: 0 10px 24px rgba(153, 66, 103, 0.18);
  backdrop-filter: blur(3px);
  font: 800 0.95rem/1 'Trebuchet MS', 'Gill Sans', sans-serif;
  transition: left 140ms ease, top 140ms ease, transform 180ms ease;
}

.yes-message {
  margin: 16px 0 0;
  color: #5a1831;
  font: 700 1.08rem/1.2 'Trebuchet MS', 'Gill Sans', sans-serif;
}

.confetti-layer {
  position: fixed;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
  z-index: 999;
}

.confetti-piece {
  position: absolute;
  top: -24px;
  width: 10px;
  height: 16px;
  border-radius: 2px;
  opacity: 0.95;
  animation-name: confetti-fall;
  animation-timing-function: cubic-bezier(0.2, 0.7, 0.2, 1);
  animation-fill-mode: forwards;
}

@keyframes rise {
  from {
    transform: translateY(24px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

@keyframes open {
  from {
    transform: scale(0.96) rotateX(15deg);
    opacity: 0;
  }
  to {
    transform: scale(1) rotateX(0);
    opacity: 1;
  }
}

@keyframes confetti-fall {
  0% {
    transform: translate3d(0, -18px, 0) rotate(0deg);
    opacity: 0;
  }
  8% {
    opacity: 1;
  }
  100% {
    transform: translate3d(var(--drift), 112vh, 0) rotate(var(--rot));
    opacity: 0.95;
  }
}

@media (max-width: 680px) {
  .card {
    padding: 30px 18px 130px;
  }

  .buttons {
    min-height: 190px;
  }
}
</style>
