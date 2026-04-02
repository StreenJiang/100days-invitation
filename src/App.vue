<template>
  <div class="app">
    <!-- 连续背景层 -->
    <div class="continuous-bg">
      <!-- 背景图片层 -->
      <div class="bg-layer">
        <img src="https://images.unsplash.com/photo-1476703993599-0035a21b17a9?w=400&h=400&fit=crop&auto=format" class="bg-image" alt="">
        <img src="https://images.unsplash.com/photo-1517486808906-6ca8b3f04846?w=400&h=400&fit=crop&auto=format" class="bg-image" alt="">
        <img src="https://images.unsplash.com/photo-1502082553048-f009c37129b9?w=400&h=400&fit=crop&auto=format" class="bg-image" alt="">
        <img src="https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?w=400&h=400&fit=crop&auto=format" class="bg-image" alt="">
      </div>

      <!-- 装饰圆形层 -->
      <div class="deco-circles">
        <div class="deco-circle c1"></div>
        <div class="deco-circle c2"></div>
        <div class="deco-circle c3"></div>
        <div class="deco-circle c4"></div>
        <div class="deco-circle c5"></div>
      </div>

      <!-- 星星爱心装饰层 -->
      <div class="deco-accents">
        <span class="accent star s1">✦</span>
        <span class="accent star s2">✧</span>
        <span class="accent star s3">✦</span>
        <span class="accent star s4">✧</span>
        <span class="accent star s5">✦</span>
        <span class="accent star s6">✧</span>
        <span class="accent star s7">✦</span>
        <span class="accent heart h1">♥</span>
        <span class="accent heart h2">♥</span>
        <span class="accent heart h3">♥</span>
        <span class="accent heart h4">♥</span>
        <span class="accent heart h5">♥</span>
      </div>
    </div>

    <!-- 页面内容 -->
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
  scrollbar-width: none;
  -ms-overflow-style: none;
  position: relative;
}

.app::-webkit-scrollbar {
  display: none;
}
</style>
