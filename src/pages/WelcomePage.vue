<template>
  <div class="page welcome-page">
    <!-- 卡通背景 -->
    <div class="cartoon-bg">
      <img src="https://images.unsplash.com/photo-1476703993599-0035a21b17a9?w=400&h=400&fit=crop&auto=format" class="bg-cute-1" alt="">
      <img src="https://images.unsplash.com/photo-1517486808906-6ca8b3f04846?w=300&h=300&fit=crop&auto=format" class="bg-cute-2" alt="">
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

    <div class="welcome-content">
      <div class="photo-frame">
        <img src="https://images.unsplash.com/photo-1519681393784-d120267933ba?w=400&h=400&fit=crop&auto=format" class="main-photo" alt="宝宝照片">
      </div>

      <h2 class="welcome-title">欢迎来到这个世界</h2>
      <p class="welcome-text">
        感谢您见证 {{ config.babyName }} 的成长<br>
        100天的旅程，因有您而更加温暖
      </p>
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
.welcome-page {
  background: linear-gradient(180deg, #F0F7FA 0%, #E5F2F8 50%, #DCEEF5 100%);
  overflow: hidden;
}

/* 卡通背景 */
.cartoon-bg {
  position: absolute;
  inset: 0;
  overflow: hidden;
  opacity: 0.12;
  z-index: 0;
}

.cartoon-bg img {
  position: absolute;
  object-fit: cover;
}

.bg-cute-1 {
  width: 320px;
  height: 320px;
  top: -60px;
  left: -60px;
  border-radius: 40%;
  animation: slowMove 20s ease-in-out infinite;
}

.bg-cute-2 {
  width: 280px;
  height: 280px;
  bottom: -50px;
  right: -50px;
  border-radius: 50%;
  animation: slowMove 18s ease-in-out infinite reverse;
}

@keyframes slowMove {
  0%, 100% { transform: translate(0, 0) rotate(0deg); }
  33% { transform: translate(8px, -8px) rotate(4deg); }
  66% { transform: translate(-4px, 4px) rotate(-2deg); }
}

.decorative-circle {
  position: absolute;
  border-radius: 50%;
  background: linear-gradient(135deg, rgba(168, 216, 234, 0.45) 0%, rgba(126, 200, 227, 0.3) 100%);
  z-index: 1;
}

.circle-1 {
  width: 300px;
  height: 300px;
  top: -100px;
  right: -80px;
  animation: float 10s ease-in-out infinite;
}

.circle-2 {
  width: 220px;
  height: 220px;
  bottom: -60px;
  left: -60px;
  animation: float 8s ease-in-out infinite reverse;
}

.circle-3 {
  width: 140px;
  height: 140px;
  top: 50%;
  left: -30px;
  animation: float 7s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-20px) rotate(4deg); }
}

.welcome-content {
  text-align: center;
  z-index: 2;
}

.photo-frame {
  width: 200px;
  height: 200px;
  border-radius: 50%;
  overflow: hidden;
  margin: 0 auto 2rem;
  box-shadow: 0 15px 50px rgba(126, 200, 227, 0.4);
  border: 4px solid rgba(255, 255, 255, 0.8);
}

.main-photo {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.welcome-title {
  font-size: 2.1rem;
  color: #5BA5C5;
  margin-bottom: 1rem;
  text-shadow: 0 3px 15px rgba(91, 165, 197, 0.25);
  font-weight: 700;
}

.welcome-text {
  font-size: 1.1rem;
  line-height: 1.9;
  color: #6A8A9A;
}

.star {
  position: absolute;
  color: #7EC8E3;
  opacity: 0.6;
  animation: twinkle 3s ease-in-out infinite;
  text-shadow: 0 0 12px rgba(126, 200, 227, 0.4);
  z-index: 2;
}

.star-1 {
  top: 15%;
  left: 20%;
  font-size: 1.3rem;
  animation-delay: 0s;
}

.star-2 {
  top: 38%;
  right: 18%;
  font-size: 1rem;
  animation-delay: 0.6s;
}

.star-3 {
  bottom: 28%;
  left: 32%;
  font-size: 1.1rem;
  animation-delay: 1.2s;
}

.heart {
  position: absolute;
  color: #FFB6C1;
  opacity: 0.5;
  animation: pulse 4s ease-in-out infinite;
  z-index: 2;
}

.heart-1 {
  top: 25%;
  right: 15%;
  font-size: 1.1rem;
}

.heart-2 {
  bottom: 25%;
  left: 12%;
  font-size: 0.9rem;
  animation-delay: 1.2s;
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
