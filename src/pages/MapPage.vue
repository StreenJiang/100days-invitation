<template>
  <div class="page map-page">
    <!-- 背景装饰圆形 -->
    <div class="decorative-circle circle-1"></div>
    <div class="decorative-circle circle-2"></div>
    <div class="decorative-circle circle-3"></div>
    <div class="decorative-circle circle-4"></div>

    <!-- 背景照片装饰 -->
    <div class="bg-photo bg-photo-1">
      <div class="photo-shape rect">
        <span>照片</span>
      </div>
    </div>
    <div class="bg-photo bg-photo-2">
      <div class="photo-shape oval">
        <span>照片</span>
      </div>
    </div>

    <!-- 星星装饰 -->
    <div class="star star-1">✦</div>
    <div class="star star-2">✧</div>
    <div class="star star-3">✦</div>

    <!-- 爱心装饰 -->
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
  background: linear-gradient(180deg, #D4E8F2 0%, #C8E0ED 50%, #D8E8F0 100%);
  overflow: hidden;
}

.map-content {
  margin-top: 2rem;
  width: 100%;
  max-width: 380px;
  z-index: 1;
}

.map-card {
  background: white;
  border-radius: 20px;
  padding: 1.8rem;
  display: flex;
  align-items: center;
  gap: 1.2rem;
  box-shadow: 0 8px 30px rgba(126, 200, 227, 0.2);
  cursor: pointer;
  transition: transform 0.3s, box-shadow 0.3s;
  border: 1px solid rgba(168, 216, 234, 0.25);
}

.map-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 40px rgba(126, 200, 227, 0.3);
}

.map-icon {
  font-size: 2.8rem;
}

.map-text {
  flex: 1;
}

.map-label {
  font-size: 1rem;
  color: #5BA5C5;
  font-weight: 600;
  margin-bottom: 0.4rem;
}

.map-address {
  font-size: 0.9rem;
  color: #6A8A9A;
  line-height: 1.5;
}

.map-arrow {
  font-size: 1.8rem;
  color: #5BA5C5;
}

.decorative-circle {
  position: absolute;
  border-radius: 50%;
  background: linear-gradient(135deg, rgba(168, 216, 234, 0.35) 0%, rgba(126, 200, 227, 0.25) 100%);
}

.circle-1 {
  width: 400px;
  height: 400px;
  top: -150px;
  left: -120px;
  animation: float 10s ease-in-out infinite;
}

.circle-2 {
  width: 300px;
  height: 300px;
  bottom: -100px;
  right: -100px;
  animation: float 8s ease-in-out infinite reverse;
}

.circle-3 {
  width: 180px;
  height: 180px;
  top: 50%;
  right: -60px;
  animation: float 7s ease-in-out infinite;
}

.circle-4 {
  width: 120px;
  height: 120px;
  bottom: 20%;
  left: -40px;
  animation: float 6s ease-in-out infinite reverse;
}

/* 照片装饰 */
.bg-photo {
  position: absolute;
  z-index: 0;
}

.bg-photo-1 {
  top: 15%;
  right: 12%;
  animation: float 7s ease-in-out infinite;
}

.bg-photo-2 {
  bottom: 18%;
  left: 10%;
  animation: float 8s ease-in-out infinite reverse;
}

.photo-shape {
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 12px 40px rgba(100, 150, 180, 0.25);
  opacity: 0.8;
  transition: transform 0.3s;
}

.photo-shape:hover {
  transform: scale(1.05);
}

.rect {
  width: 130px;
  height: 170px;
  border-radius: 18px;
  background: linear-gradient(145deg, #A8D8EA 0%, #7EC8E3 50%, #5BB5D3 100%);
}

.oval {
  width: 150px;
  height: 110px;
  border-radius: 50%;
  background: linear-gradient(145deg, #B8E0F0 0%, #9DD0E8 50%, #7EC0D8 100%);
}

.photo-shape span {
  color: white;
  font-size: 0.75rem;
  opacity: 0.9;
  text-shadow: 0 1px 3px rgba(0,0,0,0.1);
}

/* 星星装饰 */
.star {
  position: absolute;
  color: #7EC8E3;
  opacity: 0.5;
  animation: twinkle 3s ease-in-out infinite;
  text-shadow: 0 0 10px rgba(126, 200, 227, 0.3);
  z-index: 0;
}

.star-1 {
  top: 25%;
  left: 18%;
  font-size: 1.2rem;
  animation-delay: 0s;
}

.star-2 {
  top: 45%;
  right: 20%;
  font-size: 1rem;
  animation-delay: 0.7s;
}

.star-3 {
  bottom: 30%;
  left: 25%;
  font-size: 1.1rem;
  animation-delay: 1.4s;
}

/* 爱心装饰 */
.heart {
  position: absolute;
  color: #FFB6C1;
  opacity: 0.4;
  animation: pulse 4s ease-in-out infinite;
  z-index: 0;
}

.heart-1 {
  top: 35%;
  right: 15%;
  font-size: 1rem;
  animation-delay: 0.5s;
}

@keyframes float {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-20px) rotate(3deg); }
}

@keyframes twinkle {
  0%, 100% { opacity: 0.5; transform: scale(1); }
  50% { opacity: 0.8; transform: scale(1.15); }
}

@keyframes pulse {
  0%, 100% { opacity: 0.4; transform: scale(1); }
  50% { opacity: 0.6; transform: scale(1.1); }
}
</style>
