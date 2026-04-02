<template>
  <div class="page welcome-page">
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
  /* 背景透明 */
}

.welcome-content {
  text-align: center;
  z-index: 2;
  animation: fadeInUp 0.8s ease-out both;
}

.photo-frame {
  width: 200px;
  height: 200px;
  border-radius: 50%;
  overflow: hidden;
  margin: 0 auto 2rem;
  box-shadow: 0 15px 50px rgba(126, 200, 227, 0.4);
  border: 4px solid rgba(255, 255, 255, 0.9);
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

.scroll-hint {
  position: absolute;
  bottom: 40px;
  display: flex;
  flex-direction: column;
  align-items: center;
  color: #8BB0C0;
  font-size: 0.85rem;
  z-index: 2;
  animation: fadeInUp 0.8s ease-out 0.5s both;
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
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
