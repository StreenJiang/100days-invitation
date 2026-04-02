<template>
  <div class="page welcome-page">
    <!-- 背景装饰圆形 -->
    <div class="decorative-circle circle-1"></div>
    <div class="decorative-circle circle-2"></div>
    <div class="decorative-circle circle-3"></div>
    <div class="decorative-circle circle-4"></div>

    <!-- 背景照片装饰 -->
    <div class="bg-photo bg-photo-1">
      <div class="photo-shape oval">
        <span>照片1</span>
      </div>
    </div>
    <div class="bg-photo bg-photo-2">
      <div class="photo-shape rect">
        <span>照片2</span>
      </div>
    </div>
    <div class="bg-photo bg-photo-3">
      <div class="photo-shape circle">
        <span>照片3</span>
      </div>
    </div>
    <div class="bg-photo bg-photo-4">
      <div class="photo-shape diamond">
        <span>照片4</span>
      </div>
    </div>
    <div class="bg-photo bg-photo-5">
      <div class="photo-shape rect-round">
        <span>照片5</span>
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

    <div class="welcome-content">
      <div class="photo-frame">
        <div class="photo-placeholder">
          <span>宝宝照片</span>
        </div>
      </div>

      <h2 class="welcome-title">欢迎来到这个世界</h2>
      <p class="welcome-text">
        感谢您见证 {{ config.babyName }} 的成长<br>
        100天的旅程，因有您而更加温暖
      </p>
    </div>
  </div>
</template>

<script setup>
import config from '../config'
</script>

<style scoped>
.welcome-page {
  background: linear-gradient(180deg, #F0F7FA 0%, #E8F4F8 50%, #DCEF8F 100%);
  overflow: hidden;
}

.decorative-circle {
  position: absolute;
  border-radius: 50%;
  background: linear-gradient(135deg, rgba(168, 216, 234, 0.35) 0%, rgba(126, 200, 227, 0.25) 100%);
}

.circle-1 {
  width: 350px;
  height: 350px;
  top: -120px;
  left: -100px;
  animation: float 9s ease-in-out infinite;
}

.circle-2 {
  width: 280px;
  height: 280px;
  bottom: -80px;
  right: -80px;
  animation: float 7s ease-in-out infinite reverse;
}

.circle-3 {
  width: 180px;
  height: 180px;
  top: 45%;
  left: -50px;
  animation: float 6s ease-in-out infinite;
}

.circle-4 {
  width: 120px;
  height: 120px;
  top: 10%;
  right: 10%;
  animation: float 8s ease-in-out infinite reverse;
}

/* 照片装饰 */
.bg-photo {
  position: absolute;
  z-index: 0;
}

.bg-photo-1 {
  top: 8%;
  right: 10%;
  animation: float 7s ease-in-out infinite;
}

.bg-photo-2 {
  top: 25%;
  left: 6%;
  animation: float 6s ease-in-out infinite reverse;
}

.bg-photo-3 {
  bottom: 18%;
  right: 18%;
  animation: float 8s ease-in-out infinite;
}

.bg-photo-4 {
  bottom: 12%;
  left: 18%;
  animation: float 7s ease-in-out infinite reverse;
}

.bg-photo-5 {
  top: 50%;
  right: 6%;
  animation: float 9s ease-in-out infinite;
}

.photo-shape {
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 12px 40px rgba(100, 150, 180, 0.25);
  opacity: 0.85;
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

.diamond {
  width: 120px;
  height: 120px;
  border-radius: 18px;
  transform: rotate(45deg);
  background: linear-gradient(145deg, #C5E5F5 0%, #A8D8EA 50%, #8CCBE0 100%);
}

.circle {
  width: 130px;
  height: 130px;
  border-radius: 50%;
  background: linear-gradient(145deg, #D4EEF5 0%, #B8E0F0 50%, #9CD0E8 100%);
}

.rect-round {
  width: 110px;
  height: 150px;
  border-radius: 55px 55px 18px 18px;
  background: linear-gradient(145deg, #E0F0F8 0%, #C5E8F2 50%, #A8DCEA 100%);
}

.photo-shape span {
  color: white;
  font-size: 0.8rem;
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
}

.star-1 {
  top: 12%;
  left: 18%;
  font-size: 1.3rem;
  animation-delay: 0s;
}

.star-2 {
  top: 35%;
  right: 16%;
  font-size: 1rem;
  animation-delay: 0.7s;
}

.star-3 {
  bottom: 28%;
  left: 32%;
  font-size: 1.1rem;
  animation-delay: 1.4s;
}

.star-4 {
  bottom: 18%;
  right: 28%;
  font-size: 0.9rem;
  animation-delay: 2s;
}

/* 爱心装饰 */
.heart {
  position: absolute;
  color: #FFB6C1;
  opacity: 0.4;
  animation: pulse 4s ease-in-out infinite;
}

.heart-1 {
  top: 22%;
  left: 12%;
  font-size: 1.1rem;
}

.heart-2 {
  bottom: 25%;
  right: 10%;
  font-size: 0.9rem;
  animation-delay: 1.5s;
}

@keyframes twinkle {
  0%, 100% { opacity: 0.5; transform: scale(1); }
  50% { opacity: 0.8; transform: scale(1.15); }
}

@keyframes pulse {
  0%, 100% { opacity: 0.4; transform: scale(1); }
  50% { opacity: 0.6; transform: scale(1.1); }
}

@keyframes float {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-20px) rotate(3deg); }
}

.welcome-content {
  text-align: center;
  z-index: 1;
}

.photo-frame {
  margin-bottom: 2rem;
}

.photo-placeholder {
  width: 200px;
  height: 200px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-accent) 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto;
  box-shadow: 0 12px 40px rgba(126, 200, 227, 0.35);
}

.photo-placeholder span {
  color: white;
  font-size: 0.9rem;
  opacity: 0.9;
}

.welcome-title {
  font-size: 2rem;
  color: #5BA5C5;
  margin-bottom: 1rem;
  text-shadow: 0 3px 12px rgba(91, 165, 197, 0.2);
  font-weight: 600;
}

.welcome-text {
  font-size: 1.05rem;
  line-height: 1.9;
  color: #6A8A9A;
}
</style>
