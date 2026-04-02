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
.welcome-content {
  text-align: center;
  z-index: 2;
  animation: fadeInContent 0.8s ease-out both;
}

.photo-frame {
  width: 200px;
  height: 200px;
  border-radius: 50%;
  overflow: hidden;
  margin: 0 auto 2rem;
  box-shadow: 0 10px 35px rgba(126, 200, 227, 0.3);
  border: 4px solid rgba(255, 255, 255, 0.85);
}

.main-photo {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.welcome-title {
  font-size: 2.4rem;
  color: #1A4A6A;
  margin-bottom: 1.2rem;
  text-shadow: 0 2px 8px rgba(26, 74, 106, 0.2);
  font-weight: bold;
}

.welcome-text {
  font-size: 1.3rem;
  line-height: 2;
  color: #2A4A5A;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.08);
}

.scroll-hint {
  position: absolute;
  bottom: 50px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  color: #5A7A8A;
  font-size: 1rem;
  z-index: 2;
  animation: fadeInHint 0.8s ease-out 0.5s both;
}

.arrow {
  width: 28px;
  height: 28px;
  border-right: 3px solid #5A7A8A;
  border-bottom: 3px solid #5A7A8A;
  transform: rotate(45deg);
  margin-top: 16px;
  animation: bounce 2s ease-in-out infinite;
}

@keyframes bounce {
  0%, 100% { transform: rotate(45deg) translateY(0); }
  50% { transform: rotate(45deg) translateY(8px); }
}

@keyframes fadeInContent {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes fadeInHint {
  from { opacity: 0; transform: translateX(-50%) translateY(30px); }
  to { opacity: 1; transform: translateX(-50%) translateY(0); }
}
</style>
