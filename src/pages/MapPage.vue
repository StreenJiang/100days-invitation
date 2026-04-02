<template>
  <div class="page map-page">
    <!-- 卡通背景 -->
    <div class="cartoon-bg">
      <img src="https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=400&h=400&fit=crop&auto=format" class="bg-cute-1" alt="">
      <img src="https://images.unsplash.com/photo-1501854140801-50d01698950b?w=300&h=300&fit=crop&auto=format" class="bg-cute-2" alt="">
    </div>

    <!-- 装饰圆形 -->
    <div class="decorative-circle circle-1"></div>
    <div class="decorative-circle circle-2"></div>
    <div class="decorative-circle circle-3"></div>

    <!-- 星星 -->
    <div class="star star-1">✦</div>
    <div class="star star-2">✧</div>
    <div class="star star-3">✦</div>

    <!-- 爱心 -->
    <div class="heart heart-1">♥</div>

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
  background: linear-gradient(180deg, #D8EDF5 0%, #C8E5F0 50%, #B8DDE8 100%);
  overflow: hidden;
}

/* 卡通背景 */
.cartoon-bg {
  position: absolute;
  inset: 0;
  overflow: hidden;
  opacity: 0.1;
  z-index: 0;
}

.cartoon-bg img {
  position: absolute;
  object-fit: cover;
}

.bg-cute-1 {
  width: 350px;
  height: 350px;
  top: -70px;
  right: -70px;
  border-radius: 50%;
  animation: slowMove 20s ease-in-out infinite;
}

.bg-cute-2 {
  width: 280px;
  height: 280px;
  bottom: -60px;
  left: -60px;
  border-radius: 40%;
  animation: slowMove 18s ease-in-out infinite reverse;
}

@keyframes slowMove {
  0%, 100% { transform: translate(0, 0) rotate(0deg); }
  33% { transform: translate(6px, -6px) rotate(3deg); }
  66% { transform: translate(-3px, 3px) rotate(-2deg); }
}

.map-content {
  margin-top: 2rem;
  width: 100%;
  max-width: 400px;
  z-index: 2;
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

.decorative-circle {
  position: absolute;
  border-radius: 50%;
  background: linear-gradient(135deg, rgba(168, 216, 234, 0.4) 0%, rgba(126, 200, 227, 0.25) 100%);
  z-index: 1;
}

.circle-1 {
  width: 380px;
  height: 380px;
  top: -140px;
  left: -120px;
  animation: float 12s ease-in-out infinite;
}

.circle-2 {
  width: 300px;
  height: 300px;
  bottom: -100px;
  right: -100px;
  animation: float 10s ease-in-out infinite reverse;
}

.circle-3 {
  width: 150px;
  height: 150px;
  top: 55%;
  right: -50px;
  animation: float 8s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-22px) rotate(4deg); }
}

.star {
  position: absolute;
  color: #7EC8E3;
  opacity: 0.55;
  animation: twinkle 3s ease-in-out infinite;
  text-shadow: 0 0 12px rgba(126, 200, 227, 0.35);
  z-index: 2;
}

.star-1 {
  top: 22%;
  left: 18%;
  font-size: 1.2rem;
  animation-delay: 0s;
}

.star-2 {
  top: 42%;
  right: 20%;
  font-size: 1rem;
  animation-delay: 0.6s;
}

.star-3 {
  bottom: 28%;
  left: 26%;
  font-size: 1.1rem;
  animation-delay: 1.2s;
}

.heart {
  position: absolute;
  color: #FFB6C1;
  opacity: 0.45;
  animation: pulse 4s ease-in-out infinite;
  z-index: 2;
}

.heart-1 {
  top: 32%;
  right: 14%;
  font-size: 1rem;
  animation-delay: 0.4s;
}

@keyframes twinkle {
  0%, 100% { opacity: 0.55; transform: scale(1); }
  50% { opacity: 0.85; transform: scale(1.18); }
}

@keyframes pulse {
  0%, 100% { opacity: 0.45; transform: scale(1); }
  50% { opacity: 0.65; transform: scale(1.12); }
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
  animation: fadeInUp 1s ease-out 0.5s both;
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
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
