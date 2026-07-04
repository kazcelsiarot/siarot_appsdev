<template>
  <section class="hero-section" :class="{ 'is-open': isOpen }">
    <div class="hero-glow hero-glow-left" />
    <div class="hero-glow hero-glow-right" />
    <div class="hero-orb hero-orb-one" />
    <div class="hero-orb hero-orb-two" />

    <div class="hero-content">
      <p class="eyebrow">A little celebration of love</p>
      <h1>Kazcel Siarot</h1>
      <h2>My First Birthday Celebration</h2>
      <p class="hero-copy">
        Join us for a dreamy afternoon filled with soft colors, sweet smiles, and a little extra sparkle.
      </p>

      <button class="invite-button" type="button" @click="$emit('open')">
        <span v-if="!isOpen">Open Invitation</span>
        <span v-else>Invitation Opened</span>
      </button>
    </div>
  </section>
</template>

<script setup lang="ts">
defineProps<{
  isOpen: boolean
}>()

defineEmits<{
  (e: 'open'): void
}>()
</script>

<style scoped>
.hero-section {
  position: relative;
  min-height: 100svh;
  display: grid;
  place-items: center;
  overflow: hidden;
  padding: 2rem 1.25rem 4rem;
  background:
    radial-gradient(circle at top left, rgba(255, 222, 244, 0.95), transparent 28%),
    linear-gradient(135deg, #fff8fc 0%, #ffeef8 32%, #fff5f0 100%);
}

.hero-section::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image: linear-gradient(rgba(255,255,255,0.16) 1px, transparent 1px), linear-gradient(90deg, rgba(255,255,255,0.16) 1px, transparent 1px);
  background-size: 30px 30px;
  opacity: 0.35;
  mix-blend-mode: screen;
}

.hero-content {
  position: relative;
  z-index: 2;
  max-width: 760px;
  text-align: center;
  padding: 2.5rem 1.5rem;
  border: 1px solid rgba(255, 255, 255, 0.7);
  border-radius: 2rem;
  background: rgba(255, 255, 255, 0.72);
  box-shadow: 0 25px 60px rgba(221, 139, 181, 0.18);
  backdrop-filter: blur(14px);
  transform: translateY(0);
  transition: transform 0.7s ease, box-shadow 0.7s ease;
}

.hero-section.is-open .hero-content {
  transform: translateY(-6px) scale(1.01);
  box-shadow: 0 30px 65px rgba(221, 139, 181, 0.22);
}

.eyebrow {
  margin: 0 0 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.28em;
  font-size: 0.72rem;
  font-weight: 700;
  color: #b46a92;
}

h1 {
  margin: 0;
  font-family: 'Playfair Display', 'Georgia', serif;
  font-size: clamp(2.4rem, 5vw, 4.4rem);
  line-height: 1.05;
  color: #73415d;
}

h2 {
  margin: 0.6rem 0 0;
  font-size: clamp(1.2rem, 3vw, 1.8rem);
  font-weight: 700;
  color: #ca7da1;
}

.hero-copy {
  margin: 1rem auto 1.5rem;
  max-width: 34rem;
  font-size: 1rem;
  line-height: 1.7;
  color: #855768;
}

.invite-button {
  border: 0;
  border-radius: 999px;
  padding: 0.95rem 1.45rem;
  font-weight: 700;
  color: white;
  background: linear-gradient(120deg, #ff8fb2 0%, #ffb1c7 40%, #ffd5c0 100%);
  box-shadow: 0 12px 30px rgba(247, 141, 179, 0.28);
  cursor: pointer;
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.invite-button:hover,
.invite-button:focus-visible {
  transform: translateY(-2px);
  box-shadow: 0 18px 35px rgba(247, 141, 179, 0.34);
}

.hero-glow,
.hero-orb {
  position: absolute;
  border-radius: 999px;
  filter: blur(8px);
  pointer-events: none;
}

.hero-glow {
  width: 16rem;
  height: 16rem;
  opacity: 0.4;
  animation: floatSoft 8s ease-in-out infinite;
}

.hero-glow-left {
  top: 6%;
  left: -2rem;
  background: rgba(255, 196, 226, 0.7);
}

.hero-glow-right {
  right: -1rem;
  bottom: 8%;
  background: rgba(255, 220, 196, 0.7);
}

.hero-orb {
  background: rgba(255, 255, 255, 0.7);
  animation: drift 9s ease-in-out infinite;
}

.hero-orb-one {
  width: 4.5rem;
  height: 4.5rem;
  top: 18%;
  right: 12%;
}

.hero-orb-two {
  width: 3rem;
  height: 3rem;
  bottom: 20%;
  left: 16%;
}

@keyframes floatSoft {
  0%, 100% { transform: translate3d(0, 0, 0) scale(1); }
  50% { transform: translate3d(0, 14px, 0) scale(1.05); }
}

@keyframes drift {
  0%, 100% { transform: translate3d(0, 0, 0); }
  50% { transform: translate3d(18px, -18px, 0); }
}

@media (min-width: 768px) {
  .hero-section {
    padding: 3rem 2rem 5rem;
  }

  .hero-content {
    padding: 3rem 3.25rem;
  }
}
</style>
