<template>
  <div class="app">
    <CoverPage />
    <WelcomePage />
    <InfoPage />
    <MapPage />
    <EndPage />
  </div>
</template>

<script setup>
import CoverPage from './pages/CoverPage.vue'
import WelcomePage from './pages/WelcomePage.vue'
import InfoPage from './pages/InfoPage.vue'
import MapPage from './pages/MapPage.vue'
import EndPage from './pages/EndPage.vue'
</script>

<style scoped>
.app {
  width: 100%;
  height: 100vh;
  overflow-y: auto;
  scroll-snap-type: y mandatory;
  scroll-behavior: smooth;
  -webkit-overflow-scrolling: touch;
}
</style>
