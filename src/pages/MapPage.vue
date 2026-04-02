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
.map-page {
  /* 背景透明 */
}

.map-content {
  margin-top: 2rem;
  width: 100%;
  max-width: 400px;
  z-index: 2;
  animation: fadeInUp 0.8s ease-out 0.2s both;
}

.map-card {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 22px;
  padding: 2rem;
  display: flex;
  align-items: center;
  gap: 1.3rem;
  box-shadow: 0 10px 35px rgba(126, 200, 227, 0.22);
  cursor: pointer;
  transition: transform 0.35s, box-shadow 0.35s;
  border: 1px solid rgba(168, 216, 234, 0.3);
}

.map-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 14px 45px rgba(126, 200, 227, 0.3);
}

.map-icon {
  font-size: 3rem;
}

.map-text {
  flex: 1;
}

.map-label {
  font-size: 1.05rem;
  color: #5BA5C5;
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.map-address {
  font-size: 0.95rem;
  color: #6A8A9A;
  line-height: 1.5;
}

.map-arrow {
  font-size: 2rem;
  color: #5BA5C5;
}

.scroll-hint {
  position: absolute;
  bottom: 40px;
  display: flex;
  flex-direction: column;
  align-items: center;
  color: #8BB0C0;
  font-size: 0.85rem;
  z-index: 2;
  animation: fadeInUp 0.8s ease-out 0.5s both;
}

.arrow {
  width: 24px;
  height: 24px;
  border-right: 2.5px solid #8BB0C0;
  border-bottom: 2.5px solid #8BB0C0;
  transform: rotate(45deg);
  margin-top: 12px;
  animation: bounce 2s ease-in-out infinite;
}

@keyframes bounce {
  0%, 100% { transform: rotate(45deg) translateY(0); }
  50% { transform: rotate(45deg) translateY(8px); }
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
