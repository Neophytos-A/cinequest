<script setup>
import { Search, Cinema } from "@lucide/vue";
</script>

<template>
  <header>
    <div class="header">
      <a href="#" class="logo">
        <Cinema class="cinema-icon" :size="24" :stroke-width="2" />
        <span class="brand-name"
          >Cine<span class="brand-highlight">Q</span>uest</span
        >
      </a>

      <div class="header-actions">
        <button
          type="button"
          class="search-button"
          aria-label="Search for movies"
        >
          <Search :size="24" color="#fff" :stroke-width="2" />
        </button>
      </div>
    </div>
  </header>
</template>

<style scoped>
.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1.5em;
}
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
.header-actions {
  display: flex;
  align-items: center;
  gap: 1em;
}
.cinema-icon {
  color: #a855f7;
  filter: brightness(0) saturate(100%) invert(45%) sepia(80%) saturate(2000%)
    hue-rotate(230deg) brightness(105%)
    drop-shadow(0 0 8px rgba(168, 85, 247, 0.7))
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
.search-button {
  width: 44px;
  height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #2f3645;
  border: none;
  border-radius: 50%;
  cursor: pointer;
}
@media (hover: hover) and (pointer: fine) {
  .search-button:hover {
    background-color: #424e63;
  }
}
.search-button:focus-visible {
  background-color: #424e63;
}
.search-button:active {
  background-color: #444c5c;
  transform: scale(0.96);
}
@media (prefers-reduced-motion: reduce) {
  .cinema-icon {
    animation: none;
  }
}
</style>
