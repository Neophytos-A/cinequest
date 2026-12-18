<script setup>
import AppLogo from "./AppLogo.vue";
</script>

<template>
  <aside class="sidebar">
    <AppLogo class="sidebar-logo" />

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
        <li><a href="#">Mystery</a></li>
        <li><a href="#">Adventure</a></li>
        <li><a href="#">Family</a></li>
        <li><a href="#">History</a></li>
        <li><a href="#">Sport</a></li>
        <li><a href="#">Musical</a></li>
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
  .sidebar-logo {
    min-height: 40px;
    margin-bottom: 0.75rem;
  }
  .sidebar {
    position: sticky;
    top: 0;
    height: 100dvh;
    align-self: start;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    width: 180px;
    background-color: var(--background);
    border-right: 1px solid rgba(255, 255, 255, 0.1);
    padding: 1rem;
    padding-top: 1.5rem;
    gap: 1.5rem;
  }
  .heading {
    position: relative;
    padding-bottom: 0.75rem;
    width: fit-content;
    font-size: 0.75rem;
    font-weight: 800;
    color: var(--white);
    margin: 0 0 1rem 0;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    padding-bottom: 0.5rem;
  }
  .heading::after {
    content: "";
    position: absolute;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 2px;
    background-color: rgb(120, 54, 182);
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
    color: #cbd5e1;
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
    outline-offset: 2px;
    border-radius: 4px;
  }
  @media (prefers-reduced-motion: reduce) {
    .sidebar nav a {
      transition: none;
    }
  }
}

/* Desktop */
@media (min-width: 1024px) {
  .sidebar {
    scrollbar-width: none;
    width: 240px;
    padding: 1.5rem;
    gap: 2rem;
  }
  .sidebar::-webkit-scrollbar {
    display: none;
  }
  .sidebar-logo {
    min-height: 44px;
    margin-bottom: 1.25rem;
  }
  .heading {
    font-size: 0.8rem;
    font-weight: 600;
    letter-spacing: 0.12em;
    margin-bottom: 1rem;
    padding-bottom: 0.75rem;
  }
  .sidebar nav a {
    font-size: 0.95rem;
    padding: 0.6rem 1rem;
  }
  .sidebar nav a:hover {
    color: var(--white);
    background-color: rgba(255, 255, 255, 0.06);
    border-left-color: rgba(168, 85, 247, 0.4);
  }
  .sidebar nav a:active {
    color: #a855f7;
    background-color: rgba(168, 85, 247, 0.12);
    border-left: 3px solid #a855f7;
  }
  .sidebar ul {
    gap: 0.25rem;
  }
}
</style>
