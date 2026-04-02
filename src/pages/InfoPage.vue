<template>
  <div class="page info-page">
    <h2 class="page-title">宴会信息</h2>

    <div class="info-cards">
      <div class="info-card">
        <div class="info-icon">📅</div>
        <div class="info-label">日期</div>
        <div class="info-value">{{ config.partyDate }}</div>
      </div>

      <div class="info-card">
        <div class="info-icon">⏰</div>
        <div class="info-label">时间</div>
        <div class="info-value">{{ config.partyTime }}</div>
      </div>

      <div class="info-card">
        <div class="info-icon">📍</div>
        <div class="info-label">地点</div>
        <div class="info-value">{{ config.partyAddress }}</div>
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
.info-cards {
  display: flex;
  flex-direction: column;
  gap: 1.2rem;
  width: 100%;
  max-width: 380px;
  z-index: 2;
  animation: fadeInContent 0.8s ease-out 0.2s both;
}

.info-card {
  background: rgba(255, 252, 250, 0.45);
  border-radius: 18px;
  padding: 1.6rem;
  text-align: center;
  box-shadow: 0 3px 15px rgba(126, 200, 227, 0.08);
  transition: transform 0.3s, box-shadow 0.3s;
  border: 1px solid rgba(200, 220, 235, 0.2);
  backdrop-filter: blur(12px);
}

.info-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(126, 200, 227, 0.12);
}

.info-icon {
  font-size: 2.2rem;
  margin-bottom: 0.5rem;
}

.info-label {
  font-size: 1rem;
  color: #5A7A8A;
  margin-bottom: 0.4rem;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.06);
}

.info-value {
  font-size: 1.25rem;
  color: #1A4A6A;
  font-weight: 600;
  text-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
}

.page-title {
  font-size: 2.5rem;
  color: #2C6080;
  text-align: center;
  z-index: 2;
  font-weight: 600;
  animation: fadeInContent 0.8s ease-out both;
  text-shadow: 0 2px 6px rgba(26, 74, 106, 0.15);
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
