<script setup>
import { Cinema } from "@lucide/vue";
</script>

<template>
  <a href="#" class="logo">
    <Cinema
      class="cinema-icon"
      :size="24"
      :stroke-width="2"
      aria-hidden="true"
    />
    <span class="brand-name"
      >Cine<span class="brand-highlight">Q</span>uest</span
    >
  </a>
</template>

<style scoped>
.logo {
  display: flex;
  align-items: center;
  gap: 0.8em;
  text-decoration: none;
}
.logo .brand-name {
  font-size: 1.2rem;
  color: var(--primary-text);
}
.brand-highlight {
  color: rgba(168, 85, 247, 1);
  font-size: 1.5rem;
}
.cinema-icon {
  color: #a855f7;
  filter: drop-shadow(0 0 8px rgba(168, 85, 247, 0.7))
    drop-shadow(0 0 18px rgba(168, 85, 247, 0.5));
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0% {
    transform: scale(1);
  }

  50% {
    transform: scale(1.15);
  }

  100% {
    transform: scale(1);
  }
}
@media (prefers-reduced-motion: reduce) {
  .cinema-icon {
    animation: none;
  }
}
</style>
