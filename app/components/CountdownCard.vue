<template>
  <section class="countdown-section">
    <div class="countdown-card reveal">
      <p class="eyebrow">Counting down</p>
      <h3>The celebration is almost here</h3>
      <div class="countdown-grid">
        <div v-for="unit in units" :key="unit.label" class="countdown-item">
          <strong>{{ unit.value }}</strong>
          <span>{{ unit.label }}</span>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const targetDate = new Date('2026-12-16T17:00:00')
const now = ref(new Date())

const units = computed(() => {
  const diff = Math.max(0, targetDate.getTime() - now.value.getTime())
  const days = Math.floor(diff / (1000 * 60 * 60 * 24))
  const hours = Math.floor((diff / (1000 * 60 * 60)) % 24)
  const minutes = Math.floor((diff / (1000 * 60)) % 60)
  const seconds = Math.floor((diff / 1000) % 60)

  return [
    { label: 'Days', value: String(days).padStart(2, '0') },
    { label: 'Hours', value: String(hours).padStart(2, '0') },
    { label: 'Minutes', value: String(minutes).padStart(2, '0') },
    { label: 'Seconds', value: String(seconds).padStart(2, '0') }
  ]
})

onMounted(() => {
  const interval = window.setInterval(() => {
    now.value = new Date()
  }, 1000)

  onBeforeUnmount(() => window.clearInterval(interval))
})
</script>

<style scoped>
.countdown-section {
  padding: 0 1.25rem 3.5rem;
}

.countdown-card {
  max-width: 900px;
  margin: 0 auto;
  padding: 1.4rem;
  border-radius: 2rem;
  background: linear-gradient(135deg, rgba(255, 243, 249, 0.95) 0%, rgba(255, 248, 240, 0.95) 100%);
  box-shadow: 0 18px 45px rgba(206, 125, 161, 0.14);
}

.eyebrow {
  margin: 0 0 0.4rem;
  text-transform: uppercase;
  letter-spacing: 0.24em;
  font-weight: 700;
  font-size: 0.72rem;
  color: #b46a92;
}

h3 {
  margin: 0 0 1rem;
  color: #774460;
  font-size: clamp(1.2rem, 2.2vw, 1.6rem);
}

.countdown-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 0.7rem;
}

.countdown-item {
  padding: 0.8rem 0.5rem;
  border-radius: 1rem;
  text-align: center;
  background: rgba(255, 255, 255, 0.8);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.78);
}

.countdown-item strong {
  display: block;
  font-size: 1.25rem;
  color: #8a4f6d;
}

.countdown-item span {
  display: block;
  margin-top: 0.25rem;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.16em;
  color: #a27489;
}

@media (max-width: 480px) {
  .countdown-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
</style>
