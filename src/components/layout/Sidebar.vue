<script setup>
import AppLogo from "./AppLogo.vue";
</script>

<template>
  <aside class="sidebar">
    <AppLogo />

    <nav class="sidebar-menu" aria-label="Main navigation">
      <h2 class="heading">Menu</h2>
      <ul>
        <li><a href="#">Home</a></li>
        <li><a href="#">Discover</a></li>
      </ul>
    </nav>

    <nav class="sidebar-library" aria-label="Library">
      <h2 class="heading">My Library</h2>
      <ul>
        <li><a href="#">Favourites</a></li>
        <li><a href="#">My Watchlist</a></li>
      </ul>
    </nav>

    <nav class="sidebar-genres" aria-label="Movie genres">
      <h2 class="heading">Categories</h2>
      <ul>
        <li><a href="#">Horror</a></li>
        <li><a href="#">Action</a></li>
        <li><a href="#">Comedy</a></li>
        <li><a href="#">Drama</a></li>
        <li><a href="#">Romance</a></li>
        <li><a href="#">Sci-fi</a></li>
        <li><a href="#">Thriller</a></li>
        <li><a href="#">Animation</a></li>
      </ul>
    </nav>
  </aside>
</template>

<style scoped>
.sidebar {
  display: none;
}

/* Tablet */
@media (min-width: 768px) {
  .sidebar {
    display: flex;
    flex-direction: column;
    width: 180px;
    background-color: var(--surface);
    border-right: 1px solid rgba(255, 255, 255, 0.1);
    padding: 1rem;
    gap: 1.5rem;
  }
  .heading {
    font-size: 0.75rem;
    font-weight: 600;
    color: #94a3b8;
    margin-bottom: 0.5rem;
    padding-left: 0.5rem;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    margin: 0;
  }
  ul {
    display: flex;
    flex-direction: column;
    list-style: none;
    padding: 0;
    margin: 0;
    gap: 0.125rem;
  }
  .sidebar nav a {
    display: flex;
    align-items: center;
    min-height: 44px;
    padding: 0.5rem 0.75rem;
    font-size: 0.9rem;
    font-weight: 500;
    border-radius: 8px;
    border-left: 3px solid transparent;
    color: var(--secondary-text);
    background-color: transparent;
    text-decoration: none;
    letter-spacing: 0.02em;
    transition:
      color 0.2s ease,
      background-color 0.2s ease,
      border-color 0.2s ease;
  }
  @media (hover: hover) and (pointer: fine) {
    .sidebar nav a:hover {
      color: var(--white);
      background-color: rgba(255, 255, 255, 0.03);
    }
  }
  .sidebar nav a:active {
    color: #a855f7;
    background-color: rgba(168, 85, 247, 0.12);
    border-left: 3px solid #a855f7;
  }
  .sidebar nav a:focus-visible {
    outline: 2px solid rgba(168, 85, 247, 1);
    outline-offset: 4px;
    border-radius: 4px;
  }
}
</style>
