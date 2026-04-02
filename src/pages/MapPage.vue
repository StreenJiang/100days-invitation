<template>
  <div class="page map-page">
    <h2 class="page-title">导航指引</h2>

    <div class="map-content">
      <div class="map-card" @click="openMap">
        <div class="map-icon">🗺️</div>
        <div class="map-text">
          <p class="map-label">点击查看地图</p>
          <p class="map-address">{{ config.partyAddress }}</p>
        </div>
        <div class="map-arrow">→</div>
      </div>
    </div>

    <div class="scroll-hint">
      <span>向下滑动</span>
      <div class="arrow"></div>
    </div>
  </div>
</template>

<script setup>
import config from '../config'

const openMap = () => {
  window.open(config.mapLink, '_blank')
}
</script>

<style scoped>
.map-content {
  width: 100%;
  max-width: 400px;
  z-index: 2;
  animation: fadeInContent 0.8s ease-out 0.2s both;
}

.map-card {
  background: rgba(255, 252, 250, 0.45);
  border-radius: 18px;
  padding: 1.8rem;
  display: flex;
  align-items: center;
  gap: 1.2rem;
  box-shadow: 0 4px 18px rgba(126, 200, 227, 0.08);
  cursor: pointer;
  transition: transform 0.3s, box-shadow 0.3s;
  border: 1px solid rgba(200, 220, 235, 0.2);
  backdrop-filter: blur(12px);
}

.map-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(126, 200, 227, 0.12);
}

.map-icon {
  font-size: 2.8rem;
}

.map-text {
  flex: 1;
}

.map-label {
  font-size: 1.1rem;
  color: #1A4A6A;
  font-weight: 600;
  margin-bottom: 0.5rem;
  text-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
}

.map-address {
  font-size: 1rem;
  color: #3A5A6A;
  line-height: 1.5;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.06);
}

.map-arrow {
  font-size: 1.8rem;
  color: #5BA5C5;
}

.page-title {
  font-size: 2.5rem;
  color: #2C6080;
  text-align: center;
  z-index: 2;
  font-weight: 600;
  animation: fadeInContent 0.8s ease-out both;
  text-shadow: 0 2px 6px rgba(26, 74, 106, 0.15);
}

.scroll-hint {
  position: absolute;
  bottom: 50px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  color: #5A7A8A;
  font-size: 1rem;
  z-index: 2;
  animation: fadeInHint 0.8s ease-out 0.5s both;
}

.arrow {
  width: 28px;
  height: 28px;
  border-right: 3px solid #5A7A8A;
  border-bottom: 3px solid #5A7A8A;
  transform: rotate(45deg);
  margin-top: 16px;
  animation: bounce 2s ease-in-out infinite;
}

@keyframes bounce {
  0%, 100% { transform: rotate(45deg) translateY(0); }
  50% { transform: rotate(45deg) translateY(8px); }
}

@keyframes fadeInContent {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes fadeInHint {
  from { opacity: 0; transform: translateX(-50%) translateY(30px); }
  to { opacity: 1; transform: translateX(-50%) translateY(0); }
}
</style>
