<script setup>
import { Star } from "@lucide/vue";

defineProps({
  movie: {
    type: Object,
    required: true,
  },
});
</script>

<template>
  <article class="movie-card">
    <div class="img-container">
      <img :src="movie.image" :alt="movie.title" />
      <div class="rating-container">
        <Star
          size="14"
          fill="currentColor"
          :stroke-width="2"
          aria-hidden="true"
        />
        <span class="rating">{{ movie.rating }}</span>
      </div>
    </div>
    <div class="movie-info">
      <h3 class="title">{{ movie.title }}</h3>
      <p class="release-year">{{ movie.release_year }}</p>
    </div>
  </article>
</template>

<style scoped>
.movie-card {
  display: flex;
  flex-direction: column;
  width: 120px;
  background-color: var(--surface);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  overflow: hidden;
  transition: transform 0.2s ease;
}
.movie-card:active {
  transform: scale(0.96);
}
.img-container {
  width: 100%;
  aspect-ratio: 2 / 3;
  overflow: hidden;
  position: relative;
}
.img-container::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to bottom,
    rgba(0, 0, 0, 0.15) 0%,
    rgba(0, 0, 0, 0.35) 50%,
    rgba(0, 0, 0, 0.65) 100%
  );
  pointer-events: none;
}
.img-container img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.movie-info {
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 0.5rem 0.75rem;
  gap: 0.25em;
}
.title {
  font-size: 0.875rem;
  color: var(--white);
  font-weight: 600;
  line-height: 1.4;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  margin: 0;
}
.release-year {
  font-size: 0.75rem;
  color: var(--secondary-text);
  margin: 0;
}
.rating-container {
  color: #fbbf24;
  background-color: var(--background);
  padding: 0 0.3em;
  border-top-right-radius: 12px;
  border-bottom-left-radius: 6px;
  font-weight: 600;
  position: absolute;
  top: 0;
  right: 0;
  display: flex;
  align-items: center;
  z-index: 1;
}
.rating {
  font-size: 0.75rem;
  padding: 4px 6px;
}

/* Tablet */
@media (min-width: 768px) {
  .movie-card {
    width: 170px;
    scroll-snap-align: start;
  }
  .movie-info {
    padding: 0.75rem;
    gap: 0.35rem;
  }
  .title {
    font-size: 0.95rem;
  }
  .release-year {
    font-size: 0.8rem;
  }
  .rating {
    font-size: 0.8rem;
  }
}

/* Desktop */
@media (min-width: 1024px) {
  .movie-card {
    width: 100%;
    min-width: 0;
    cursor: pointer;
  }
  .movie-card:hover {
    border-color: rgba(168, 85, 247, 0.6);
    box-shadow: 0 4px 15px rgba(168, 85, 247, 0.15);
    transform: translateY(-4px);
  }
  .img-container::after {
    background: linear-gradient(
      to bottom right,
      rgba(0, 0, 0, 0.3) 0%,
      transparent 50%,
      rgba(0, 0, 0, 0.3) 100%
    );
  }
  .movie-info {
    padding: 0.85rem 1rem;
    gap: 0.4rem;
  }
  .title {
    font-size: 1rem;
  }
  .release-year {
    font-size: 0.85rem;
  }
}
</style>
