<template>
  <div class="page cover-page">
    <!-- 背景装饰圆形 -->
    <div class="decorative-circle circle-1"></div>
    <div class="decorative-circle circle-2"></div>
    <div class="decorative-circle circle-3"></div>
    <div class="decorative-circle circle-4"></div>

    <!-- 背景照片装饰 - 更大尺寸，多种形状 -->
    <div class="bg-photo bg-photo-1">
      <div class="photo-shape rect">
        <span>照片1</span>
      </div>
    </div>
    <div class="bg-photo bg-photo-2">
      <div class="photo-shape oval">
        <span>照片2</span>
      </div>
    </div>
    <div class="bg-photo bg-photo-3">
      <div class="photo-shape diamond">
        <span>照片3</span>
      </div>
    </div>
    <div class="bg-photo bg-photo-4">
      <div class="photo-shape rect-round">
        <span>照片4</span>
      </div>
    </div>
    <div class="bg-photo bg-photo-5">
      <div class="photo-shape circle">
        <span>照片5</span>
      </div>
    </div>

    <!-- 装饰星星 -->
    <div class="star star-1">✦</div>
    <div class="star star-2">✦</div>
    <div class="star star-3">✧</div>
    <div class="star star-4">✦</div>
    <div class="star star-5">✧</div>

    <!-- 装饰爱心 -->
    <div class="heart heart-1">♥</div>
    <div class="heart heart-2">♥</div>

    <!-- 主内容 -->
    <div class="cover-content">
      <p class="invite-text">诚邀您参加</p>
      <h1 class="title">{{ config.babyName }}百日宴</h1>
      <p class="subtitle">Baby's 100th Day Celebration</p>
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
.cover-page {
  background: linear-gradient(135deg, #E8F4F8 0%, #D4E8F2 50%, #C5E0ED 100%);
  overflow: hidden;
}

.decorative-circle {
  position: absolute;
  border-radius: 50%;
  background: linear-gradient(135deg, rgba(168, 216, 234, 0.4) 0%, rgba(126, 200, 227, 0.3) 100%);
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
  bottom: 100px;
  left: -100px;
  animation: float 8s ease-in-out infinite reverse;
}

.circle-3 {
  width: 200px;
  height: 200px;
  top: 200px;
  right: 50px;
  animation: float 7s ease-in-out infinite;
}

.circle-4 {
  width: 150px;
  height: 150px;
  bottom: 200px;
  left: 30%;
  animation: float 9s ease-in-out infinite reverse;
}

@keyframes float {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-30px) rotate(5deg); }
}

/* 照片装饰 - 更大尺寸 */
.bg-photo {
  position: absolute;
  z-index: 0;
}

.bg-photo-1 {
  top: 12%;
  left: 6%;
  animation: float 7s ease-in-out infinite;
}

.bg-photo-2 {
  top: 20%;
  right: 8%;
  animation: float 6s ease-in-out infinite reverse;
}

.bg-photo-3 {
  bottom: 22%;
  left: 12%;
  animation: float 8s ease-in-out infinite;
}

.bg-photo-4 {
  bottom: 15%;
  right: 12%;
  animation: float 7s ease-in-out infinite reverse;
}

.bg-photo-5 {
  top: 55%;
  left: 5%;
  animation: float 9s ease-in-out infinite;
}

.photo-shape {
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 12px 40px rgba(100, 150, 180, 0.25);
  opacity: 0.9;
  transition: transform 0.3s;
}

.photo-shape:hover {
  transform: scale(1.05);
}

/* 矩形 */
.rect {
  width: 140px;
  height: 180px;
  border-radius: 20px;
  background: linear-gradient(145deg, #A8D8EA 0%, #7EC8E3 50%, #5BB5D3 100%);
}

/* 椭圆形 */
.oval {
  width: 160px;
  height: 120px;
  border-radius: 50%;
  background: linear-gradient(145deg, #B8E0F0 0%, #9DD0E8 50%, #7EC0D8 100%);
}

/* 钻石形 */
.diamond {
  width: 130px;
  height: 130px;
  border-radius: 20px;
  transform: rotate(45deg);
  background: linear-gradient(145deg, #C5E5F5 0%, #A8D8EA 50%, #8CCBE0 100%);
}

/* 圆角矩形 */
.rect-round {
  width: 120px;
  height: 160px;
  border-radius: 60px 60px 20px 20px;
  background: linear-gradient(145deg, #D4EEF5 0%, #B8E0F0 50%, #9CD0E8 100%);
}

/* 圆形 */
.circle {
  width: 140px;
  height: 140px;
  border-radius: 50%;
  background: linear-gradient(145deg, #E0F0F8 0%, #C5E8F2 50%, #A8DCEA 100%);
}

.photo-shape span {
  color: white;
  font-size: 0.85rem;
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
  top: 18%;
  left: 22%;
  font-size: 1.5rem;
  animation-delay: 0s;
}

.star-2 {
  top: 32%;
  right: 22%;
  font-size: 1.2rem;
  animation-delay: 0.5s;
}

.star-3 {
  bottom: 38%;
  left: 28%;
  font-size: 1rem;
  animation-delay: 1s;
}

.star-4 {
  bottom: 22%;
  right: 28%;
  font-size: 1.3rem;
  animation-delay: 1.5s;
}

.star-5 {
  top: 48%;
  left: 18%;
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
  top: 28%;
  right: 18%;
  font-size: 1.2rem;
}

.heart-2 {
  bottom: 32%;
  left: 20%;
  font-size: 1rem;
  animation-delay: 1s;
}

@keyframes twinkle {
  0%, 100% { opacity: 0.5; transform: scale(1); }
  50% { opacity: 0.8; transform: scale(1.15); }
}

@keyframes pulse {
  0%, 100% { opacity: 0.4; transform: scale(1); }
  50% { opacity: 0.6; transform: scale(1.1); }
}

.cover-content {
  text-align: center;
  z-index: 1;
}

.invite-text {
  font-size: 1.1rem;
  color: #7A9BA8;
  margin-bottom: 0.6rem;
  letter-spacing: 2px;
}

.title {
  font-size: 3rem;
  color: #5BA5C5;
  margin-bottom: 0.6rem;
  text-shadow: 0 3px 15px rgba(91, 165, 197, 0.25);
  font-weight: 600;
}

.subtitle {
  font-size: 1rem;
  color: #8BB0C0;
  letter-spacing: 3px;
}

.scroll-hint {
  position: absolute;
  bottom: 40px;
  display: flex;
  flex-direction: column;
  align-items: center;
  color: #8BB0C0;
  font-size: 0.85rem;
  z-index: 1;
}

.arrow {
  width: 22px;
  height: 22px;
  border-right: 2px solid #8BB0C0;
  border-bottom: 2px solid #8BB0C0;
  transform: rotate(45deg);
  margin-top: 10px;
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 100% { transform: rotate(45deg) translateY(0); }
  50% { transform: rotate(45deg) translateY(6px); }
}
</style>
