<template>
  <div class="page cover-page">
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
.cover-content {
  text-align: center;
  z-index: 2;
  animation: fadeInContent 0.8s ease-out both;
}

.invite-text {
  font-size: 1.4rem;
  color: #4A6A7A;
  margin-bottom: 1rem;
  letter-spacing: 5px;
}

.title {
  font-size: 4rem;
  color: #1A4A6A;
  margin-bottom: 1rem;
  text-shadow: 0 3px 15px rgba(26, 74, 106, 0.2);
  font-weight: bold;
}

.subtitle {
  font-size: 1.3rem;
  color: #5A7A8A;
  letter-spacing: 6px;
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
