<template>
  <div class="page end-page">
    <!-- 卡通背景 -->
    <div class="cartoon-bg">
      <img src="https://images.unsplash.com/photo-1518837695005-2083093ee35b?w=400&h=400&fit=crop&auto=format" class="bg-cute-1" alt="">
      <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=300&h=300&fit=crop&auto=format" class="bg-cute-2" alt="">
    </div>

    <!-- 装饰圆形 -->
    <div class="decorative-circle circle-1"></div>
    <div class="decorative-circle circle-2"></div>
    <div class="decorative-circle circle-3"></div>

    <!-- 星星 -->
    <div class="star star-1">✦</div>
    <div class="star star-2">✧</div>
    <div class="star star-3">✦</div>
    <div class="star star-4">✧</div>

    <!-- 爱心 -->
    <div class="heart heart-1">♥</div>
    <div class="heart heart-2">♥</div>

    <div class="end-content">
      <div class="thank-you">感恩有你</div>
      <p class="end-text">
        期待与您相见<br>
        共同庆祝这特别的日子
      </p>

      <div class="contact-section">
        <p class="contact-label">联系我们</p>
        <p class="contact-value">{{ config.contact }}</p>
      </div>

      <div class="footer">
        <p>{{ config.babyName }}的百日宴</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import config from '../config'
</script>

<style scoped>
.end-page {
  background: linear-gradient(180deg, #C8E5F0 0%, #B8DDE8 50%, #A8D5E0 100%);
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
  width: 380px;
  height: 380px;
  top: -80px;
  right: -80px;
  border-radius: 50%;
  animation: slowMove 20s ease-in-out infinite;
}

.bg-cute-2 {
  width: 300px;
  height: 300px;
  bottom: -60px;
  left: -60px;
  border-radius: 40%;
  animation: slowMove 18s ease-in-out infinite reverse;
}

@keyframes slowMove {
  0%, 100% { transform: translate(0, 0) rotate(0deg); }
  33% { transform: translate(8px, -8px) rotate(4deg); }
  66% { transform: translate(-4px, 4px) rotate(-2deg); }
}

.end-content {
  text-align: center;
  z-index: 2;
}

.thank-you {
  font-size: 2.8rem;
  color: #5BA5C5;
  margin-bottom: 1.5rem;
  font-weight: 700;
  text-shadow: 0 4px 20px rgba(91, 165, 197, 0.3);
}

.end-text {
  font-size: 1.1rem;
  line-height: 1.9;
  color: #6A8A9A;
  margin-bottom: 2rem;
}

.contact-section {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 22px;
  padding: 2rem 2.5rem;
  margin-bottom: 2rem;
  box-shadow: 0 10px 35px rgba(126, 200, 227, 0.22);
  border: 1px solid rgba(168, 216, 234, 0.3);
}

.contact-label {
  font-size: 0.9rem;
  color: #8BA5B5;
  margin-bottom: 0.4rem;
}

.contact-value {
  font-size: 1.2rem;
  color: #4A7A8A;
  font-weight: 600;
}

.footer {
  color: #7A9BA5;
  font-size: 0.95rem;
}

.decorative-circle {
  position: absolute;
  border-radius: 50%;
  background: linear-gradient(135deg, rgba(168, 216, 234, 0.45) 0%, rgba(126, 200, 227, 0.3) 100%);
  z-index: 1;
}

.circle-1 {
  width: 400px;
  height: 400px;
  top: -150px;
  right: -120px;
  animation: float 12s ease-in-out infinite;
}

.circle-2 {
  width: 320px;
  height: 320px;
  bottom: -100px;
  left: -120px;
  animation: float 10s ease-in-out infinite reverse;
}

.circle-3 {
  width: 180px;
  height: 180px;
  top: 50%;
  right: -70px;
  animation: float 8s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-25px) rotate(5deg); }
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
  right: 22%;
  font-size: 1.4rem;
  animation-delay: 0s;
}

.star-2 {
  top: 38%;
  left: 18%;
  font-size: 1rem;
  animation-delay: 0.6s;
}

.star-3 {
  bottom: 28%;
  left: 32%;
  font-size: 1.2rem;
  animation-delay: 1.2s;
}

.star-4 {
  bottom: 20%;
  right: 28%;
  font-size: 0.9rem;
  animation-delay: 1.8s;
}

.heart {
  position: absolute;
  color: #FFB6C1;
  opacity: 0.5;
  animation: pulse 4s ease-in-out infinite;
  z-index: 2;
}

.heart-1 {
  top: 28%;
  left: 14%;
  font-size: 1.1rem;
}

.heart-2 {
  bottom: 32%;
  right: 18%;
  font-size: 0.9rem;
  animation-delay: 1.4s;
}

@keyframes twinkle {
  0%, 100% { opacity: 0.6; transform: scale(1); }
  50% { opacity: 0.9; transform: scale(1.2); }
}

@keyframes pulse {
  0%, 100% { opacity: 0.5; transform: scale(1); }
  50% { opacity: 0.7; transform: scale(1.15); }
}
</style>
