<template>
  <div class="page info-page">
    <!-- 背景装饰圆形 -->
    <div class="decorative-circle circle-1"></div>
    <div class="decorative-circle circle-2"></div>
    <div class="decorative-circle circle-3"></div>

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
    <div class="bg-photo bg-photo-3">
      <div class="photo-shape circle">
        <span>照片</span>
      </div>
    </div>

    <!-- 星星装饰 -->
    <div class="star star-1">✦</div>
    <div class="star star-2">✧</div>
    <div class="star star-3">✦</div>
    <div class="star star-4">✧</div>

    <!-- 爱心装饰 -->
    <div class="heart heart-1">♥</div>
    <div class="heart heart-2">♥</div>

    <h2 class="page-title">宴会信息</h2>

    <div class="info-cards">
      <div class="info-card">
        <div class="info-icon">📅</div>
        <div class="info-label">日期</div>
        <div class="info-value">{{ config.partyDate }}</div>
      </div>

      <div class="info-card">
        <div class="info-icon">⏰</div>
        <div class="info-label">时间</div>
        <div class="info-value">{{ config.partyTime }}</div>
      </div>

      <div class="info-card">
        <div class="info-icon">📍</div>
        <div class="info-label">地点</div>
        <div class="info-value">{{ config.partyAddress }}</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import config from '../config'
</script>

<style scoped>
.info-page {
  background: linear-gradient(180deg, #E8F4F8 0%, #D4E8F2 60%, #E0E8F0 100%);
  overflow: hidden;
}

.info-cards {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  margin-top: 2rem;
  width: 100%;
  max-width: 340px;
  z-index: 1;
}

.info-card {
  background: white;
  border-radius: 20px;
  padding: 1.8rem;
  text-align: center;
  box-shadow: 0 6px 25px rgba(126, 200, 227, 0.18);
  transition: transform 0.3s, box-shadow 0.3s;
  border: 1px solid rgba(168, 216, 234, 0.2);
}

.info-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 35px rgba(126, 200, 227, 0.25);
}

.info-icon {
  font-size: 2.2rem;
  margin-bottom: 0.6rem;
}

.info-label {
  font-size: 0.9rem;
  color: #8BA5B5;
  margin-bottom: 0.4rem;
}

.info-value {
  font-size: 1.15rem;
  color: #4A7A8A;
  font-weight: 600;
}

.decorative-circle {
  position: absolute;
  border-radius: 50%;
  background: linear-gradient(135deg, rgba(168, 216, 234, 0.3) 0%, rgba(126, 200, 227, 0.2) 100%);
}

.circle-1 {
  width: 400px;
  height: 400px;
  top: -150px;
  right: -120px;
  animation: float 10s ease-in-out infinite;
}

.circle-2 {
  width: 300px;
  height: 300px;
  bottom: -100px;
  left: -120px;
  animation: float 8s ease-in-out infinite reverse;
}

.circle-3 {
  width: 150px;
  height: 150px;
  top: 50%;
  left: -40px;
  animation: float 6s ease-in-out infinite;
}

/* 照片装饰 */
.bg-photo {
  position: absolute;
  z-index: 0;
}

.bg-photo-1 {
  top: 10%;
  left: 8%;
  animation: float 7s ease-in-out infinite;
}

.bg-photo-2 {
  bottom: 15%;
  right: 10%;
  animation: float 8s ease-in-out infinite reverse;
}

.bg-photo-3 {
  top: 55%;
  right: 6%;
  animation: float 9s ease-in-out infinite;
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
  width: 120px;
  height: 160px;
  border-radius: 18px;
  background: linear-gradient(145deg, #B8E0F0 0%, #9DD0E8 50%, #7EC0D8 100%);
}

.oval {
  width: 140px;
  height: 100px;
  border-radius: 50%;
  background: linear-gradient(145deg, #C5E5F5 0%, #A8D8EA 50%, #8CCBE0 100%);
}

.circle {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  background: linear-gradient(145deg, #D4EEF5 0%, #B8E0F0 50%, #9CD0E8 100%);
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
  top: 20%;
  right: 18%;
  font-size: 1.3rem;
  animation-delay: 0s;
}

.star-2 {
  top: 40%;
  left: 12%;
  font-size: 1rem;
  animation-delay: 0.6s;
}

.star-3 {
  bottom: 30%;
  right: 22%;
  font-size: 1.1rem;
  animation-delay: 1.2s;
}

.star-4 {
  top: 60%;
  left: 8%;
  font-size: 0.9rem;
  animation-delay: 1.8s;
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
  top: 30%;
  left: 15%;
  font-size: 1rem;
}

.heart-2 {
  bottom: 25%;
  right: 20%;
  font-size: 0.85rem;
  animation-delay: 1.5s;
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
