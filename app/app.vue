<template>
  <div class="page-shell">
    <InvitationHero :is-open="isOpen" @open="handleOpen" />

    <transition name="fade-up">
      <div v-if="isOpen" class="content-stack">
        <InvitationDetails :audio-enabled="audioEnabled" @toggle-audio="toggleAudio" />
        <CountdownCard />
        <section class="closing-card reveal">
          <p class="eyebrow">With love</p>
          <h3>We can’t wait to celebrate with you</h3>
          <p>Little laughs, sweet memories, and a bright first year ahead.</p>
        </section>
      </div>
    </transition>
  </div>
</template>

<script setup lang="ts">
useHead({
  title: 'Kazcel Siarot | First Birthday',
  meta: [
    { name: 'description', content: 'A dreamy digital birthday invitation for Kazcel Siarot.' },
    { name: 'theme-color', content: '#fff8fc' }
  ]
})

const isOpen = ref(false)
const audioEnabled = ref(false)
const audioContext = ref<AudioContext | null>(null)
const oscillator = ref<OscillatorNode | null>(null)
const gainNode = ref<GainNode | null>(null)

const handleOpen = () => {
  isOpen.value = true
  document.documentElement.scrollTo({ top: window.innerHeight, behavior: 'smooth' })
}

const startAudio = async () => {
  const AudioCtx = window.AudioContext || (window as Window & { webkitAudioContext?: typeof AudioContext }).webkitAudioContext

  if (!AudioCtx) {
    return false
  }

  if (!audioContext.value) {
    audioContext.value = new AudioCtx()
  }

  if (audioContext.value.state === 'suspended') {
    await audioContext.value.resume()
  }

  if (!oscillator.value) {
    oscillator.value = audioContext.value.createOscillator()
    gainNode.value = audioContext.value.createGain()
    oscillator.value.type = 'sine'
    oscillator.value.frequency.value = 440
    gainNode.value.gain.value = 0.0001
    oscillator.value.connect(gainNode.value)
    gainNode.value.connect(audioContext.value.destination)
    oscillator.value.start()
  }

  const now = audioContext.value.currentTime
  gainNode.value?.gain.cancelScheduledValues(now)
  gainNode.value?.gain.setValueAtTime(0.0001, now)
  gainNode.value?.gain.linearRampToValueAtTime(0.035, now + 0.6)

  oscillator.value?.frequency.setValueAtTime(440, now)
  oscillator.value?.frequency.linearRampToValueAtTime(554.37, now + 2.4)
  oscillator.value?.frequency.linearRampToValueAtTime(659.25, now + 4.8)

  return true
}

const stopAudio = () => {
  if (oscillator.value) {
    oscillator.value.stop()
    oscillator.value.disconnect()
    oscillator.value = null
  }

  if (gainNode.value) {
    gainNode.value.disconnect()
    gainNode.value = null
  }
}

const toggleAudio = async () => {
  if (audioEnabled.value) {
    stopAudio()
    audioEnabled.value = false
    return
  }

  const started = await startAudio()
  audioEnabled.value = started
}

onMounted(() => {
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible')
      }
    })
  }, { threshold: 0.2 })

  document.querySelectorAll('.reveal').forEach((element) => observer.observe(element))

  onBeforeUnmount(() => observer.disconnect())
})

onBeforeUnmount(() => {
  stopAudio()
})
</script>

<style>
:root {
  color-scheme: light;
  font-family: 'Inter', 'Segoe UI', Roboto, Arial, sans-serif;
  background: #fff8fc;
  color: #573547;
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  min-height: 100vh;
  background: linear-gradient(180deg, #fff9fd 0%, #fff5f8 100%);
}

button,
a,
input {
  font: inherit;
}

.page-shell {
  min-height: 100vh;
}

.content-stack {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.reveal {
  opacity: 0;
  transform: translateY(22px);
  transition: opacity 0.7s ease, transform 0.7s ease;
}

.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

.fade-up-enter-active,
.fade-up-leave-active {
  transition: opacity 0.45s ease, transform 0.45s ease;
}

.fade-up-enter-from,
.fade-up-leave-to {
  opacity: 0;
  transform: translateY(16px);
}

.fade-up-enter-to,
.fade-up-leave-from {
  opacity: 1;
  transform: translateY(0);
}

.closing-card {
  max-width: 900px;
  margin: 0 auto 3rem;
  padding: 1.4rem;
  border-radius: 2rem;
  text-align: center;
  background: linear-gradient(135deg, rgba(255, 244, 249, 0.95) 0%, rgba(255, 247, 239, 0.95) 100%);
  box-shadow: 0 18px 45px rgba(206, 125, 161, 0.14);
}

.closing-card .eyebrow {
  text-transform: uppercase;
  letter-spacing: 0.24em;
  font-weight: 700;
  font-size: 0.72rem;
  color: #b46a92;
}

.closing-card h3 {
  margin: 0.3rem 0 0.6rem;
  color: #774460;
  font-size: clamp(1.2rem, 2vw, 1.5rem);
}

.closing-card p {
  margin: 0;
  color: #7b5770;
}
</style>
