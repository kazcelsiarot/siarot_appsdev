<template>
  <section class="details-section" id="details">
    <div class="details-card reveal">
      <div class="details-intro">
        <p class="eyebrow">Little details</p>
        <h3>Join us for a heartwarming celebration</h3>
      </div>

      <div class="details-grid">
        <article class="detail-item">
          <span class="detail-label">Name</span>
          <p>Nilfa Mica Caparoso</p>
          <p>Solen curtiz</p>
          <p>ailene villa</p>
        </article>

        <article class="detail-item">
          <span class="detail-label">Event</span>
          <p>Birthday Celebration</p>
        </article>

        <article class="detail-item">
          <span class="detail-label">Date &amp; Time</span>
          <p>December 16</p>
          <p>5:00 PM</p>
        </article>

        <article class="detail-item">
          <span class="detail-label">Location</span>
          <p>039 PUROK 5</p>
          <p>Cambuhawe, Balamban, Cebu</p>
        </article>
      </div>

      <div class="actions">
        <a class="action-link" :href="mapsLink" target="_blank" rel="noreferrer">Open Map</a>
        <button class="action-link secondary" type="button" @click="$emit('toggle-audio')">
          {{ audioEnabled ? 'Pause Music' : 'Play Music' }}
        </button>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const props = defineProps<{
  audioEnabled: boolean
}>()

defineEmits<{
  (e: 'toggle-audio'): void
}>()

const mapsLink = 'https://www.google.com/maps/search/?api=1&query=039+PUROK+5+Cambuhawe+Balamban+Cebu'
</script>

<style scoped>
.details-section {
  padding: 2rem 1.25rem 4rem;
  background: linear-gradient(180deg, rgba(255, 244, 248, 0.6) 0%, #fff8fc 100%);
}

.details-card {
  max-width: 960px;
  margin: 0 auto;
  padding: 1.5rem;
  border-radius: 2rem;
  background: rgba(255, 255, 255, 0.86);
  box-shadow: 0 18px 45px rgba(206, 125, 161, 0.14);
  border: 1px solid rgba(255, 255, 255, 0.8);
}

.details-intro {
  margin-bottom: 1.2rem;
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
  margin: 0;
  color: #774460;
  font-size: clamp(1.25rem, 2.3vw, 1.8rem);
}

.details-grid {
  display: grid;
  gap: 1rem;
}

.detail-item {
  padding: 1rem;
  border-radius: 1.2rem;
  background: linear-gradient(135deg, rgba(255, 240, 247, 0.9) 0%, rgba(255, 247, 239, 0.9) 100%);
}

.detail-label {
  display: inline-block;
  margin-bottom: 0.45rem;
  font-size: 0.8rem;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  font-weight: 700;
  color: #ba7193;
}

.detail-item p {
  margin: 0.2rem 0;
  color: #7a5364;
}

.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.8rem;
  margin-top: 1.2rem;
}

.action-link {
  display: inline-flex;
  justify-content: center;
  align-items: center;
  min-height: 2.7rem;
  padding: 0.75rem 1rem;
  border-radius: 999px;
  text-decoration: none;
  font-weight: 700;
  color: white;
  background: linear-gradient(120deg, #ff92b7 0%, #ffba99 100%);
  border: 0;
}

.action-link.secondary {
  background: linear-gradient(120deg, #a17ff2 0%, #ff9ec7 100%);
}

@media (min-width: 768px) {
  .details-card {
    padding: 2rem;
  }

  .details-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
</style>
