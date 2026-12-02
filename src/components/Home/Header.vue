<script setup></script>

<template>
  <header>
    <div class="header">
      <div class="logo">
        <img
          src="@/assets/images/cinema.svg"
          alt="cinema-icon"
          class="cinema-icon"
        />
        <h1>CineQuest</h1>
      </div>

      <div class="header-actions">
        <img
          src="@/assets/images/search.svg"
          alt="search-icon"
          class="search-icon"
        />
        <img src="@/assets/images/menu.svg" alt="menu-icon" class="menu-icon" />
      </div>
    </div>
  </header>
</template>

<style scoped>
.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1.5em 1em;
}
.logo {
  display: flex;
  align-items: center;
  gap: 0.5em;
}
.logo h1 {
  margin: 0;
  font-size: 1.2rem;
  color: var(--primary-text);
}
.header-actions {
  display: flex;
  align-items: center;
  gap: 1em;
}
.search-icon,
.menu-icon {
  filter: brightness(0) invert(1);
  width: 24px;
  height: auto;
}
.cinema-icon {
  width: 24px;
  height: auto;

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
</style>
