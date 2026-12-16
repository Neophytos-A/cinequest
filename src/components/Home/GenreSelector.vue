<script setup>
import { Ghost, Zap, FaceGrinning, Drama, Heart } from "@lucide/vue";

const genres = [
  {
    id: 1,
    icon: Ghost,
    name: "Horror",
  },
  {
    id: 2,
    icon: Zap,
    name: "Action",
  },
  {
    id: 3,
    icon: FaceGrinning,
    name: "Comedy",
  },
  {
    id: 4,
    icon: Drama,
    name: "Drama",
  },
  {
    id: 5,
    icon: Heart,
    name: "Romance",
  },
];
</script>

<template>
  <section class="genre-section">
    <div class="heading">
      <h2>Genres</h2>
      <button class="viewAll-button">View all</button>
    </div>

    <div class="genres">
      <a v-for="genre in genres" :key="genre.id" href="#" class="genre">
        <div class="genre-icon" aria-hidden="true">
          <component :is="genre.icon" :size="24" :stroke-width="2" />
        </div>
        <span class="genre-text">{{ genre.name }}</span>
      </a>
    </div>
  </section>
</template>

<style scoped>
.genre-section {
  display: flex;
  position: relative;
  flex-direction: column;
  margin-top: -20px;
  padding: 1.5em;
  border-radius: 30px 30px 0 0;
  background-color: var(--background);
  gap: 1em;
}
.heading {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.heading h2 {
  margin: 0;
  font-size: 1.1rem;
  color: var(--white);
}
.viewAll-button {
  font-size: 0.85rem;
  font-weight: 700;
  color: rgba(168, 85, 247, 1);
  background: none;
  border: none;
  cursor: pointer;
}
@media (hover: hover) and (pointer: fine) {
  .viewAll-button:hover {
    color: var(--white);
  }
}
.viewAll-button:active {
  transform: scale(0.96);
}
.genres {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5em;
}
.genre {
  display: flex;
  flex-direction: column;
  align-items: center;
  color: var(--secondary-text);
  text-decoration: none;
  gap: 0.2em;
}
.genre-text {
  font-size: 0.75rem;
}
.genre-icon {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 53px;
  height: 53px;
  font-weight: 500;
  border-radius: 30%;
  background-color: #13151d;
  border: 1px solid transparent;
}
.genres a:hover {
  color: var(--white);
}
.genres a:active {
  color: rgba(168, 85, 247, 1);
}
.genre:active .genre-icon {
  border: 1px solid rgba(168, 85, 247, 1);
}
.genres a:focus-visible {
  outline: 2px solid rgba(168, 85, 247, 1);
  outline-offset: 4px;
  border-radius: 4px;
}
@media (min-width: 768px) {
  .genre-section {
    display: none;
  }
}
</style>
