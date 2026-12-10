<script setup>
import HomeView from "./views/HomeView.vue";
import Header from "./components/layout/Header.vue";
import MovieCard from "./components/movies/MovieCard.vue";
</script>

<template>
  <Header />
  <HomeView />
  <MovieCard />
  <BottomNavigation />
</template>

<style scoped></style>
