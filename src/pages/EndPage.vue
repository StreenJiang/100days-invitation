<template>
  <div class="page end-page">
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
  background: linear-gradient(180deg, #C5E0ED 0%, #B8D8E8 50%, #C8E0E8 100%);
  overflow: hidden;
}

.end-content {
  text-align: center;
  z-index: 1;
}

.thank-you {
  font-size: 2.5rem;
  color: #5BA5C5;
  margin-bottom: 1.5rem;
  font-weight: 600;
  text-shadow: 0 3px 15px rgba(91, 165, 197, 0.25);
}

.end-text {
  font-size: 1.05rem;
  line-height: 1.9;
  color: #6A8A9A;
  margin-bottom: 2rem;
}

.contact-section {
  background: white;
  border-radius: 20px;
  padding: 1.8rem 2.5rem;
  margin-bottom: 2rem;
  box-shadow: 0 8px 30px rgba(126, 200, 227, 0.2);
  border: 1px solid rgba(168, 216, 234, 0.25);
}

.contact-label {
  font-size: 0.9rem;
  color: #8BA5B5;
  margin-bottom: 0.4rem;
}

.contact-value {
  font-size: 1.15rem;
  color: #4A7A8A;
  font-weight: 600;
}

.footer {
  color: #7A9BA5;
  font-size: 0.9rem;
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
  width: 200px;
  height: 200px;
  top: 50%;
  right: -80px;
  animation: float 7s ease-in-out infinite;
}

.circle-4 {
  width: 150px;
  height: 150px;
  bottom: 15%;
  left: 5%;
  animation: float 9s ease-in-out infinite reverse;
}

/* 照片装饰 */
.bg-photo {
  position: absolute;
  z-index: 0;
}

.bg-photo-1 {
  top: 12%;
  left: 10%;
  animation: float 7s ease-in-out infinite;
}

.bg-photo-2 {
  bottom: 18%;
  right: 12%;
  animation: float 8s ease-in-out infinite reverse;
}

.bg-photo-3 {
  top: 50%;
  left: 6%;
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
  height: 105px;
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
  top: 22%;
  right: 20%;
  font-size: 1.3rem;
  animation-delay: 0s;
}

.star-2 {
  top: 38%;
  left: 16%;
  font-size: 1rem;
  animation-delay: 0.6s;
}

.star-3 {
  bottom: 28%;
  left: 30%;
  font-size: 1.1rem;
  animation-delay: 1.2s;
}

.star-4 {
  bottom: 20%;
  right: 25%;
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
  top: 28%;
  left: 12%;
  font-size: 1rem;
}

.heart-2 {
  bottom: 30%;
  right: 18%;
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
