<script setup>
import AppLogo from "./AppLogo.vue";
import { Search } from "@lucide/vue";
</script>

<template>
  <header>
    <div class="header">
      <AppLogo class="header-logo" />

      <div class="header-actions">
        <!-- Mobile search -->
        <button
          type="button"
          class="search-button"
          aria-label="Search for movies"
        >
          <Search
            :size="24"
            color="#fff"
            :stroke-width="2"
            aria-hidden="true"
          />
        </button>

        <!-- Tablet and desktop search -->
        <div class="search-container">
          <Search :size="18" aria-hidden="true" />
          <input
            type="search"
            placeholder="Search movies..."
            aria-label="Search movies"
          />
        </div>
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
.header-actions {
  display: flex;
  align-items: center;
  gap: 1em;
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
.search-container {
  display: none;
}

/* Tablet */
@media (min-width: 768px) {
  .search-button {
    display: none;
  }
  .search-container {
    display: flex;
    align-items: center;
    padding: 10px;
    width: 300px;
    height: 40px;
    color: var(--white);
    background-color: var(--surface);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 8px;
    gap: 0.5em;
    transition:
      border-color 0.2s ease,
      box-shadow 0.2s ease;
  }
  .search-container:focus-within {
    border-color: rgba(168, 85, 247, 1);
    box-shadow: 0 0 0 2px rgba(168, 85, 247, 0.2);
  }
  .search-container input {
    border: none;
    background: none;
    color: var(--white);
    flex: 1;
    min-width: 0;
    outline: none;
  }
  .search-container input::placeholder {
    color: var(--secondary-text);
    font-size: 0.85rem;
  }
  .search-container svg {
    flex-shrink: 0;
  }
  .header-logo {
    display: none;
  }
  .header {
    justify-content: center;
  }
  .header-actions {
    margin-left: 0;
  }
}

/* Desktop */
@media (min-width: 1024px) {
  header {
    position: sticky;
    top: 0;
    z-index: 10;
    background-color: rgba(11, 15, 25, 0.65);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  }
  .header {
    justify-content: flex-end;
    padding: 1.5rem 2rem;
  }
  .search-container {
    height: 44px;
    border-radius: 16px;
    padding: 0 1rem;
    gap: 0.75rem;
    transition:
      width 0.2s ease,
      border-color 0.2s ease,
      box-shadow 0.2s ease;
  }
  .search-container:focus-within {
    width: 350px;
  }
  .search-container input {
    font-size: 0.95rem;
  }
  .search-container input::placeholder {
    font-size: inherit;
  }
  @media (prefers-reduced-motion: reduce) {
    .search-container {
      transition: none;
    }
  }
}
</style>
