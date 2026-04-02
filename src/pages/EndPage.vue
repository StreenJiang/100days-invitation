<template>
  <div class="page end-page">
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
  /* 背景透明 */
}

.end-content {
  text-align: center;
  z-index: 2;
  animation: fadeInUp 0.8s ease-out both;
}

.thank-you {
  font-size: 2.8rem;
  color: #5BA5C5;
  margin-bottom: 1.5rem;
  font-weight: 700;
  text-shadow: 0 4px 20px rgba(91, 165, 197, 0.3);
}

.end-text {
  font-size: 1.1rem;
  line-height: 1.9;
  color: #6A8A9A;
  margin-bottom: 2rem;
}

.contact-section {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 22px;
  padding: 2rem 2.5rem;
  margin-bottom: 2rem;
  box-shadow: 0 10px 35px rgba(126, 200, 227, 0.22);
  border: 1px solid rgba(168, 216, 234, 0.3);
}

.contact-label {
  font-size: 0.9rem;
  color: #8BA5B5;
  margin-bottom: 0.4rem;
}

.contact-value {
  font-size: 1.2rem;
  color: #4A7A8A;
  font-weight: 600;
}

.footer {
  color: #7A9BA5;
  font-size: 0.95rem;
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
