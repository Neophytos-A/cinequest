<script setup>
import Header from "./components/layout/Header.vue";
import HomeView from "./views/HomeView.vue";
import BottomNavigation from "./components/layout/BottomNavigation.vue";
import Sidebar from "./components/layout/Sidebar.vue";
</script>

<template>
  <div class="app-layout">
    <Sidebar />

    <div class="app-content">
      <Header />
      <HomeView />
    </div>

    <BottomNavigation />
  </div>
</template>

<style scoped>
.app-content {
  min-width: 0;
}
@media (min-width: 768px) {
  .app-layout {
    display: grid;
    grid-template-columns: 180px minmax(0, 1fr);
  }
}
@media (min-width: 1024px) {
  .app-layout {
    grid-template-columns: 240px minmax(0, 1fr);
  }
}
</style>
