<script setup>
import { House, Heart, Compass, BookmarkCheck } from "@lucide/vue";
</script>

<template>
  <nav aria-label="Main navigation">
    <a href="#">
      <House :size="24" color="#fff" :stroke-width="2" />
      <span>Home</span>
    </a>

    <a href="#">
      <Compass :size="24" color="#fff" :stroke-width="2" />
      <span>Discover</span>
    </a>

    <a href="#">
      <Heart :size="24" color="#fff" :stroke-width="2" />
      <span>Favorites</span>
    </a>

    <a href="#">
      <BookmarkCheck :size="24" color="#fff" :stroke-width="2" />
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
  gap: 0.5rem;
}
a span {
  font-size: 0.75rem;
  font-weight: 500;
  color: #fff;
}
</style>
