<script setup></script>

<template>
  <nav aria-label="Main navigation">
    <a href="#">
      <img src="@/assets/images/house.svg" alt="" />
      <span>Home</span>
    </a>

    <a href="#">
      <img src="@/assets/images/compass.svg" alt="" />
      <span>Discover</span>
    </a>

    <a href="#">
      <img src="@/assets/images/heart.svg" alt="" />
      <span>Favorites</span>
    </a>

    <a href="#">
      <img src="@/assets/images/bookmark-check.svg" alt="" />
      <span>Watchlist</span>
    </a>
  </nav>
</template>

<style scoped>
nav {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  display: flex;
  align-items: center;
  border-top: 1px solid rgba(255, 255, 255, 0.2);
  padding: 1em;
  padding-bottom: calc(1em + env(safe-area-inset-bottom, 0px));
  background-color: var(--surface);
  z-index: 1;
}
a {
  display: flex;
  flex-direction: column;
  flex: 1;
  align-items: center;
  text-decoration: none;
  color: var(--secondary-text);
  gap: 0.5rem;
}
a img {
  width: 24px;
  filter: brightness(0) invert(1);
}
a span {
  font-size: 0.75rem;
  font-weight: 500;
}
</style>
