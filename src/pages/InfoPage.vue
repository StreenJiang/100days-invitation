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
.info-page {
  /* 背景透明 */
}

.info-cards {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  margin-top: 2rem;
  width: 100%;
  max-width: 360px;
  z-index: 2;
  animation: fadeInUp 0.8s ease-out 0.2s both;
}

.info-card {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 22px;
  padding: 1.8rem;
  text-align: center;
  box-shadow: 0 8px 30px rgba(126, 200, 227, 0.2);
  transition: transform 0.35s, box-shadow 0.35s;
  border: 1px solid rgba(168, 216, 234, 0.3);
}

.info-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 40px rgba(126, 200, 227, 0.28);
}

.info-icon {
  font-size: 2.4rem;
  margin-bottom: 0.6rem;
}

.info-label {
  font-size: 0.9rem;
  color: #8BA5B5;
  margin-bottom: 0.4rem;
}

.info-value {
  font-size: 1.2rem;
  color: #4A7A8A;
  font-weight: 600;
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
