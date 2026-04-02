<template>
  <div class="page cover-page">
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
  /* 背景透明，让连续背景显示 */
}

.cover-content {
  text-align: center;
  z-index: 2;
  animation: fadeInUp 0.8s ease-out both;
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
