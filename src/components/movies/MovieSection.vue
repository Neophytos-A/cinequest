<script setup>
import MovieCard from "./MovieCard.vue";

defineProps({
  title: {
    type: String,
    required: true,
  },
  movies: {
    type: Array,
    required: true,
  },
});
</script>

<template>
  <section class="movie-section">
    <div class="section-heading">
      <h2 class="section-title">{{ title }}</h2>
      <a href="#" class="view-all-link">View all</a>
    </div>
    <div class="movie-list">
      <MovieCard
        v-for="movie in movies"
        :key="movie.id"
        :movie="movie"
        class="movie-card"
      />
    </div>
  </section>
</template>

<style scoped>
.movie-section {
  display: flex;
  flex-direction: column;
  padding: 1.5em;
  gap: 1rem;
}
.section-heading {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.view-all-link {
  font-size: 0.85rem;
  font-weight: 700;
  color: rgba(168, 85, 247, 1);
  text-decoration: none;
}
.view-all-link:active {
  transform: scale(0.96);
}
.section-title {
  font-size: 1.1rem;
  color: var(--white);
  margin: 0;
}
.movie-list {
  display: flex;
  overflow-x: auto;
  gap: 0.75em;
}
.movie-card {
  flex-shrink: 0;
}
</style>
