<script setup>
import HeroBanner from "@/components/Home/HeroBanner.vue";
import GenreSelector from "@/components/Home/GenreSelector.vue";
import MovieSection from "@/components/movies/MovieSection.vue";

import avengersimage from "@/assets/images/avengers.jpg";
import baddayimage from "@/assets/images/bad_day.jpg";
import clayfaceimage from "@/assets/images/clayface.jpg";
import duneimage from "@/assets/images/dune.jpg";
import wildwoodimage from "@/assets/images/wildwood.jpg";

import inceptionimage from "@/assets/images/inception.jpg";
import interstellarimage from "@/assets/images/interstellar.jpg";
import batmanimage from "@/assets/images/the_dark_knight.jpg";
import avatarimage from "@/assets/images/avatar.jpg";
import conjuringimage from "@/assets/images/the_conjuring.jpg";

const trendingMovies = [
  {
    id: 1,
    image: avengersimage,
    title: "Avengers: Doomsday",
    release_year: 2026,
    rating: 8.7,
  },
  {
    id: 2,
    image: clayfaceimage,
    title: "Clayface",
    release_year: 2026,
    rating: 7.6,
  },
  {
    id: 3,
    image: duneimage,
    title: "Dune: Part Three",
    release_year: 2026,
    rating: 7.8,
  },
  {
    id: 4,
    image: baddayimage,
    title: "Bad Day",
    release_year: 2026,
    rating: 6.5,
  },
  {
    id: 5,
    image: wildwoodimage,
    title: "Wildwood",
    release_year: 2026,
    rating: 8.3,
  },
];

const popularMovies = [
  {
    id: 1,
    image: inceptionimage,
    title: "Inception",
    release_year: 2010,
    rating: 8.4,
  },
  {
    id: 2,
    image: interstellarimage,
    title: "Interstellar",
    release_year: 2014,
    rating: 8.5,
  },
  {
    id: 3,
    image: batmanimage,
    title: "The Dark Knight",
    release_year: 2008,
    rating: 8.5,
  },
  {
    id: 4,
    image: avatarimage,
    title: "Avatar",
    release_year: 2009,
    rating: 7.6,
  },
  {
    id: 5,
    image: conjuringimage,
    title: "The Conjuring",
    release_year: 2013,
    rating: 7.5,
  },
];
</script>

<template>
  <main>
    <HeroBanner />
    <GenreSelector />
    <MovieSection title="Trending Now" :movies="trendingMovies" />
    <MovieSection title="Popular Movies" :movies="popularMovies" />
  </main>
</template>

<style scoped></style>
