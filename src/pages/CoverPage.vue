<template>
  <div class="page cover-page">
    <div class="cover-content">
      <div class="title-wrapper">
        <p class="invite-text">诚邀您参加</p>
        <h1 class="title">{{ config.babyName }}百日宴</h1>
        <p class="subtitle">Baby's 100th Day Celebration</p>
      </div>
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
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100%;
}

.title-wrapper {
  will-change: transform, opacity;
  animation: gentleFadeIn 1.2s cubic-bezier(0.25, 0.1, 0.25, 1) both;
  backface-visibility: hidden;
}

.invite-text {
  font-size: 1.4rem;
  color: #4A6A7A;
  margin-bottom: 1rem;
  letter-spacing: 5px;
  text-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.title {
  font-size: 4rem;
  color: #1A4A6A;
  margin-bottom: 1rem;
  text-shadow: 0 2px 8px rgba(26, 74, 106, 0.25);
  font-weight: bold;
}

.subtitle {
  font-size: 1.3rem;
  color: #5A7A8A;
  letter-spacing: 6px;
  text-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

@keyframes gentleFadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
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
  animation: fadeInHint 0.8s ease-out 1.5s both;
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
