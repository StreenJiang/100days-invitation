<template>
  <div class="page cover-page">
    <!-- 卡通背景装饰 -->
    <div class="cartoon-bg">
      <img src="https://images.unsplash.com/photo-1558618666-fcd25c85cd64?w=400&h=400&fit=crop&auto=format" class="bg-cute-1" alt="">
      <img src="https://images.unsplash.com/photo-1519681393784-d120267933ba?w=300&h=300&fit=crop&auto=format" class="bg-cute-2" alt="">
      <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=250&h=250&fit=crop&auto=format" class="bg-cute-3" alt="">
    </div>

    <!-- 装饰圆形 -->
    <div class="decorative-circle circle-1"></div>
    <div class="decorative-circle circle-2"></div>
    <div class="decorative-circle circle-3"></div>

    <!-- 主内容 -->
    <div class="cover-content">
      <p class="invite-text">诚邀您参加</p>
      <h1 class="title">{{ config.babyName }}百日宴</h1>
      <p class="subtitle">Baby's 100th Day Celebration</p>
    </div>

    <!-- 装饰星星 -->
    <div class="star star-1">✦</div>
    <div class="star star-2">✦</div>
    <div class="star star-3">✧</div>

    <!-- 爱心 -->
    <div class="heart heart-1">♥</div>
    <div class="heart heart-2">♥</div>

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
.cover-page {
  background: linear-gradient(135deg, #E8F4F8 0%, #D4E8F2 50%, #C8E0ED 100%);
  overflow: hidden;
}

/* 卡通背景 */
.cartoon-bg {
  position: absolute;
  inset: 0;
  overflow: hidden;
  opacity: 0.15;
  z-index: 0;
}

.cartoon-bg img {
  position: absolute;
  object-fit: cover;
}

.bg-cute-1 {
  width: 350px;
  height: 350px;
  top: -80px;
  right: -80px;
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

.bg-cute-3 {
  width: 200px;
  height: 200px;
  top: 40%;
  left: 5%;
  border-radius: 60%;
  animation: slowMove 22s ease-in-out infinite;
}

@keyframes slowMove {
  0%, 100% { transform: translate(0, 0) rotate(0deg); }
  33% { transform: translate(10px, -10px) rotate(5deg); }
  66% { transform: translate(-5px, 5px) rotate(-3deg); }
}

.decorative-circle {
  position: absolute;
  border-radius: 50%;
  background: linear-gradient(135deg, rgba(168, 216, 234, 0.5) 0%, rgba(126, 200, 227, 0.35) 100%);
  z-index: 1;
}

.circle-1 {
  width: 350px;
  height: 350px;
  top: -120px;
  right: -100px;
  animation: float 12s ease-in-out infinite;
}

.circle-2 {
  width: 250px;
  height: 250px;
  bottom: 80px;
  left: -80px;
  animation: float 10s ease-in-out infinite reverse;
}

.circle-3 {
  width: 150px;
  height: 150px;
  bottom: 180px;
  right: 60px;
  animation: float 8s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-25px) rotate(5deg); }
}

.cover-content {
  text-align: center;
  z-index: 2;
}

.invite-text {
  font-size: 1.1rem;
  color: #7A9BA8;
  margin-bottom: 0.6rem;
  letter-spacing: 3px;
}

.title {
  font-size: 3.2rem;
  color: #5BA5C5;
  margin-bottom: 0.6rem;
  text-shadow: 0 4px 20px rgba(91, 165, 197, 0.3);
  font-weight: 700;
}

.subtitle {
  font-size: 1rem;
  color: #8BB0C0;
  letter-spacing: 4px;
}

.star {
  position: absolute;
  color: #7EC8E3;
  opacity: 0.6;
  animation: twinkle 3s ease-in-out infinite;
  text-shadow: 0 0 15px rgba(126, 200, 227, 0.4);
  z-index: 2;
}

.star-1 {
  top: 20%;
  left: 25%;
  font-size: 1.5rem;
  animation-delay: 0s;
}

.star-2 {
  top: 35%;
  right: 25%;
  font-size: 1.2rem;
  animation-delay: 0.5s;
}

.star-3 {
  bottom: 35%;
  left: 30%;
  font-size: 1rem;
  animation-delay: 1s;
}

.heart {
  position: absolute;
  color: #FFB6C1;
  opacity: 0.5;
  animation: pulse 4s ease-in-out infinite;
  z-index: 2;
}

.heart-1 {
  top: 30%;
  right: 18%;
  font-size: 1.3rem;
}

.heart-2 {
  bottom: 30%;
  left: 20%;
  font-size: 1rem;
  animation-delay: 1s;
}

@keyframes twinkle {
  0%, 100% { opacity: 0.6; transform: scale(1); }
  50% { opacity: 0.9; transform: scale(1.2); }
}

@keyframes pulse {
  0%, 100% { opacity: 0.5; transform: scale(1); }
  50% { opacity: 0.7; transform: scale(1.15); }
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
