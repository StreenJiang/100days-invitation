<template>
  <div class="page info-page">
    <!-- 卡通背景 -->
    <div class="cartoon-bg">
      <img src="https://images.unsplash.com/photo-1502082553048-f009c37129b9?w=350&h=350&fit=crop&auto=format" class="bg-cute-1" alt="">
      <img src="https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?w=300&h=300&fit=crop&auto=format" class="bg-cute-2" alt="">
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

    <div class="scroll-hint">
      <span>向下滑动</span>
      <div class="arrow"></div>
    </div>
  </div>
</template>

<script setup>
import config from '../config'
</script>

<style scoped>
.info-page {
  background: linear-gradient(180deg, #E8F4F8 0%, #D8EDF5 50%, #CCE5F0 100%);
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
  width: 300px;
  height: 300px;
  top: -50px;
  left: -50px;
  border-radius: 40%;
  animation: slowMove 20s ease-in-out infinite;
}

.bg-cute-2 {
  width: 250px;
  height: 250px;
  bottom: -40px;
  right: -40px;
  border-radius: 50%;
  animation: slowMove 18s ease-in-out infinite reverse;
}

@keyframes slowMove {
  0%, 100% { transform: translate(0, 0) rotate(0deg); }
  33% { transform: translate(6px, -6px) rotate(3deg); }
  66% { transform: translate(-3px, 3px) rotate(-2deg); }
}

.info-cards {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  margin-top: 2rem;
  width: 100%;
  max-width: 360px;
  z-index: 2;
}

.info-card {
  background: rgba(255, 255, 255, 0.92);
  border-radius: 22px;
  padding: 1.8rem;
  text-align: center;
  box-shadow: 0 8px 30px rgba(126, 200, 227, 0.2);
  transition: transform 0.35s, box-shadow 0.35s;
  border: 1px solid rgba(168, 216, 234, 0.3);
}

.info-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 40px rgba(126, 200, 227, 0.28);
}

.info-icon {
  font-size: 2.4rem;
  margin-bottom: 0.6rem;
}

.info-label {
  font-size: 0.9rem;
  color: #8BA5B5;
  margin-bottom: 0.4rem;
}

.info-value {
  font-size: 1.2rem;
  color: #4A7A8A;
  font-weight: 600;
}

.decorative-circle {
  position: absolute;
  border-radius: 50%;
  background: linear-gradient(135deg, rgba(168, 216, 234, 0.4) 0%, rgba(126, 200, 227, 0.25) 100%);
  z-index: 1;
}

.circle-1 {
  width: 350px;
  height: 350px;
  top: -130px;
  right: -100px;
  animation: float 12s ease-in-out infinite;
}

.circle-2 {
  width: 280px;
  height: 280px;
  bottom: -90px;
  left: -100px;
  animation: float 10s ease-in-out infinite reverse;
}

.circle-3 {
  width: 130px;
  height: 130px;
  top: 50%;
  left: -35px;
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
  top: 18%;
  right: 20%;
  font-size: 1.3rem;
  animation-delay: 0s;
}

.star-2 {
  top: 42%;
  left: 14%;
  font-size: 1rem;
  animation-delay: 0.6s;
}

.star-3 {
  bottom: 32%;
  right: 24%;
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
  top: 28%;
  left: 16%;
  font-size: 1rem;
}

.heart-2 {
  bottom: 26%;
  right: 18%;
  font-size: 0.85rem;
  animation-delay: 1.3s;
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
