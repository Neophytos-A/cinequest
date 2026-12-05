<script setup>
import { ref } from "vue";

const featuredMovie = ref({
  id: 1,
  title: "The Lord of the Rings: The Hunt for Gollum",
  overview: "A temporary movie description.",
  release_date: "2027-12-18",
  backdrop_path: null,
});
</script>

<template>
  <main>
    <section class="hero-section">
      <h2>Coming Soon</h2>
      <p class="title">{{ featuredMovie.title }}</p>
      <p class="overview">{{ featuredMovie.overview }}</p>
      <div class="buttons">
        <button class="trailerBtn">▶ Watch Trailer</button>
        <button class="watchlistBtn">+ Add to Watchlist</button>
      </div>
    </section>
  </main>
</template>

<style scoped>
.hero-section {
  width: 100%;
  min-height: 500px;
  background-image:
    linear-gradient(rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)),
    url(@/assets/images/lord_of_the_rings.jpeg);
  background-size: cover;
  background-repeat: no-repeat;
  background-position: center;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 0 1.5em;
  gap: 0.8em;
}
.hero-section h2,
.hero-section p {
  margin: 0;
  color: var(--white);
}
h2 {
  font-size: 1.8rem;
}
.title {
  font-size: 1.5rem;
  font-weight: 500;
}
.overview {
  font-size: 0.9rem;
  line-height: 1.5;
}
.buttons {
  display: flex;
  gap: 0.5em;
}
.trailerBtn,
.watchlistBtn {
  font-size: 0.9rem;
  font-weight: bold;
  padding: 1em;
  border-radius: 5px;
  border: none;
  cursor: pointer;
}
.watchlistBtn {
  color: var(--white);
  background-color: rgba(168, 85, 247, 1);
}
</style>
