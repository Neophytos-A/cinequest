<script setup>
import { ref, computed } from "vue";
import { Play, Plus } from "@lucide/vue";
import sampleImage from "@/assets/images/lord_of_the_rings.jpeg";

const featuredMovie = ref({
  id: 1,
  title: "The Lord of the Rings: The Hunt for Gollum",
  overview:
    "An epic journey of mystery, darkness, and adventure unfolds in a previously unexplored chapter of Tolkien’s legendary saga.",
  release_date: "2027-12-18",
  backdrop_path: sampleImage,
});

const formattedDate = computed(() => {
  if (!featuredMovie.value.release_date) {
    return "TBA";
  }
  return new Date(featuredMovie.value.release_date).toLocaleDateString(
    "en-US",
    {
      year: "numeric",
      month: "long",
      day: "numeric",
      timeZone: "UTC",
    },
  );
});
</script>

<template>
  <section
    :style="{
      '--movie-image': `url(${featuredMovie.backdrop_path})`,
    }"
    class="hero-section"
  >
    <span class="coming-soon-badge">Coming Soon</span>
    <h2 class="title">{{ featuredMovie.title }}</h2>
    <p class="release-date">{{ formattedDate }}</p>
    <p class="overview">{{ featuredMovie.overview }}</p>
    <div class="buttons">
      <button class="trailer-button" type="button">
        <Play
          size="18"
          fill="currentColor"
          :stroke-width="2"
          aria-hidden="true"
        />
        Watch Trailer
      </button>
      <button class="watchlist-button" type="button">
        <Plus size="18" :stroke-width="3" aria-hidden="true" /> Add to Watchlist
      </button>
    </div>
  </section>
</template>

<style scoped>
.hero-section {
  width: 100%;
  min-height: 500px;
  background-image:
    linear-gradient(
      to bottom,
      rgba(0, 0, 0, 0.25) 0%,
      rgba(0, 0, 0, 0.55) 50%,
      rgba(0, 0, 0, 0.85) 100%
    ),
    var(--movie-image);
  background-size: cover;
  background-repeat: no-repeat;
  background-position: center;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  padding: 0 1.5em;
  padding-bottom: 2em;
  gap: 0.8em;
}
.hero-section h2,
.hero-section p {
  margin: 0;
}
.coming-soon-badge {
  color: var(--white);
  background-color: rgba(168, 85, 247, 0.2);
  align-self: flex-start;
  border-radius: 5px;
  padding: 6px 10px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
}
.release-date {
  color: #bfc5ce;
  font-size: 0.85rem;
  font-weight: 500;
}
.title {
  color: var(--white);
  font-size: 1.8rem;
  font-weight: 700;
}
.overview {
  color: #bfc5ce;
  font-size: 0.9rem;
  line-height: 1.5;
}
.buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5em;
  margin-top: 1em;
}
.trailer-button {
  color: black;
  background-color: var(--white);
}
.trailer-button,
.watchlist-button {
  display: flex;
  align-items: center;
  font-size: 0.9rem;
  font-weight: 600;
  padding: 1em;
  border-radius: 8px;
  gap: 0.5em;
  border: none;
  cursor: pointer;
  transition:
    color 0.2s ease,
    background-color 0.2s ease,
    transform 0.2s ease;
}
.watchlist-button {
  color: var(--white);
  background-color: rgb(98, 36, 156);
}
@media (hover: hover) and (pointer: fine) {
  .trailer-button:hover {
    background-color: black;
    color: var(--white);
  }
  .watchlist-button:hover {
    color: rgb(98, 36, 156);
    background-color: var(--white);
  }
}
.trailer-button:active,
.watchlist-button:active {
  transform: scale(0.96);
}
.trailer-button:focus-visible {
  outline: 2px solid rgba(168, 85, 247, 1);
  outline-offset: 4px;
  border-radius: 4px;
}
.watchlist-button:focus-visible {
  outline: 2px solid #fff;
  outline-offset: 4px;
  border-radius: 4px;
}
@media (min-width: 768px) {
  .hero-section {
    background-image:
      linear-gradient(
        to bottom,
        rgba(0, 0, 0, 0.1) 0%,
        rgba(0, 0, 0, 0.4) 50%,
        rgba(0, 0, 0, 0.9) 100%
      ),
      var(--movie-image);
    min-height: 450px;
    padding: 0 2rem 2rem;
    background-position: center 30%;
  }
  .title {
    font-size: 2.2rem;
    line-height: 1.2;
    max-width: 90%;
  }
  .overview {
    font-size: 0.95rem;
    line-height: 1.6;
    max-width: 480px;
  }
  .release-date {
    letter-spacing: 0.02em;
  }
  .buttons {
    gap: 0.75rem;
    margin-top: 0.75rem;
  }
  .trailer-button,
  .watchlist-button {
    min-height: 44px;
    padding: 0.75rem 1.25rem;
  }
  @media (hover: hover) and (pointer: fine) {
    .trailer-button:hover {
      background-color: black;
      color: var(--white);
    }
    .watchlist-button:hover {
      color: rgb(98, 36, 156);
      background-color: var(--white);
    }
  }
}

/* Desktop */
@media (min-width: 1024px) {
  .hero-section {
    background-image:
      linear-gradient(
        to right,
        rgba(0, 0, 0, 0.9) 0%,
        rgba(0, 0, 0, 0.7) 30%,
        rgba(0, 0, 0, 0.3) 60%,
        rgba(0, 0, 0, 0.1) 100%
      ),
      var(--movie-image);
    min-height: 600px;
    padding: 2.5rem 5rem;
    background-position: center;
    gap: 1rem;
  }
  .title {
    font-size: clamp(2.2rem, 3vw, 3.2rem);
    line-height: 1.15;
    max-width: 550px;
  }
  .overview {
    font-size: 1rem;
    line-height: 1.7;
  }
  .release-date {
    font-size: 0.9rem;
  }
  .coming-soon-badge {
    color: #bf00ff;
    background: none;
    font-size: 1rem;
    letter-spacing: 1.2px;
    padding: 0;
  }
  .buttons {
    gap: 1rem;
    margin-top: 1.25rem;
  }
  .trailer-button,
  .watchlist-button {
    font-size: 0.95rem;
    min-height: 48px;
    padding: 0.75rem 1.5rem;
  }
  @media (hover: hover) and (pointer: fine) {
    .trailer-button:active,
    .watchlist-button:active {
      transform: none;
    }
    .trailer-button:hover {
      color: black;
      background-color: rgb(240, 224, 224);
      transform: translateY(-3px);
    }
    .watchlist-button:hover {
      color: var(--white);
      background-color: rgb(64, 22, 104);
      transform: translateY(-3px);
    }
  }
}
</style>
