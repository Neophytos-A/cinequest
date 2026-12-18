<script setup>
import HeroBanner from "@/components/Home/HeroBanner.vue";
import GenreSelector from "@/components/Home/GenreSelector.vue";
import MovieSection from "@/components/movies/MovieSection.vue";

import avengersimage from "@/assets/images/avengers.jpg";
import baddayimage from "@/assets/images/bad_day.jpg";
import clayfaceimage from "@/assets/images/clayface.jpg";
import duneimage from "@/assets/images/dune.jpg";
import wildwoodimage from "@/assets/images/wildwood.jpg";
import batmanparttwoimage from "@/assets/images/batman_part2.jpg";
import livingpickpocketimage from "@/assets/images/living_pickpocket.jpg";
import odysseyimage from "@/assets/images/odyssey.jpg";
import papertigerimage from "@/assets/images/paper_tiger.jpg";
import proxiesimage from "@/assets/images/proxies.jpg";
import residentevilimage from "@/assets/images/resident_evil.jpg";
import robabankimage from "@/assets/images/rob_a_bank.jpg";
import rockyimage from "@/assets/images/rocky.jpg";
import spidermanimage from "@/assets/images/spider_man.jpg";

import inceptionimage from "@/assets/images/inception.jpg";
import interstellarimage from "@/assets/images/interstellar.jpg";
import batmanimage from "@/assets/images/the_dark_knight.jpg";
import avatarimage from "@/assets/images/avatar.jpg";
import conjuringimage from "@/assets/images/the_conjuring.jpg";
import gladiatorimage from "@/assets/images/gladiator.jpg";
import johnwickimage from "@/assets/images/john_wick.jpg";
import oppenheimerimage from "@/assets/images/oppenheimer.jpg";
import piratesimage from "@/assets/images/pirates.jpg";
import shawshankimage from "@/assets/images/shawshank_redemption.jpg";
import shutterislandimage from "@/assets/images/shutter_island.jpg";
import titanicimage from "@/assets/images/titanic.jpg";
import lionkingimage from "@/assets/images/the_lion_king.jpg";
import wallstreetimage from "@/assets/images/wall_street.jpg";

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
  {
    id: 6,
    image: batmanparttwoimage,
    title: "Batman: Knightfall Part 2: Knightquest",
    release_year: 2026,
    rating: 8.1,
  },
  {
    id: 7,
    image: livingpickpocketimage,
    title: "The Only Living Pickpocket in New York",
    release_year: 2026,
    rating: 7.3,
  },
  {
    id: 8,
    image: odysseyimage,
    title: "The Odyssey",
    release_year: 2026,
    rating: 8.1,
  },
  {
    id: 9,
    image: papertigerimage,
    title: "Paper Tiger",
    release_year: 2026,
    rating: 7.1,
  },
  {
    id: 10,
    image: proxiesimage,
    title: "Proxies",
    release_year: 2026,
    rating: 7.9,
  },
  {
    id: 11,
    image: residentevilimage,
    title: "Resident Evil",
    release_year: 2026,
    rating: 7.5,
  },
  {
    id: 12,
    image: robabankimage,
    title: "How to Rob a Bank",
    release_year: 2026,
    rating: 6.7,
  },
  {
    id: 13,
    image: rockyimage,
    title: "I Play Rocky",
    release_year: 2026,
    rating: 8.2,
  },
  {
    id: 14,
    image: spidermanimage,
    title: "Spider-Man: Brand New Day",
    release_year: 2026,
    rating: 8.4,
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
  {
    id: 6,
    image: gladiatorimage,
    title: "Gladiator",
    release_year: 2000,
    rating: 8.5,
  },
  {
    id: 7,
    image: johnwickimage,
    title: "John Wick: Chapter 4",
    release_year: 2023,
    rating: 7.6,
  },
  {
    id: 8,
    image: oppenheimerimage,
    title: "Oppenheimer",
    release_year: 2023,
    rating: 8.3,
  },
  {
    id: 9,
    image: piratesimage,
    title: "Pirates of the Caribbean: The Curse of the Black Pearl",
    release_year: 2003,
    rating: 8.1,
  },
  {
    id: 10,
    image: shawshankimage,
    title: "The Shawshank Redemption",
    release_year: 1994,
    rating: 9.3,
  },
  {
    id: 11,
    image: shutterislandimage,
    title: "Shutter Island",
    release_year: 2010,
    rating: 8.2,
  },
  {
    id: 12,
    image: titanicimage,
    title: "Titanic",
    release_year: 1997,
    rating: 7.9,
  },
  {
    id: 13,
    image: lionkingimage,
    title: "The Lion King",
    release_year: 1994,
    rating: 8.5,
  },
  {
    id: 14,
    image: wallstreetimage,
    title: "The Wolf of Wall Street",
    release_year: 2013,
    rating: 8.2,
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
