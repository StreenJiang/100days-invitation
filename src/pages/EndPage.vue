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
.end-content {
  text-align: center;
  z-index: 2;
  animation: fadeInUp 0.8s ease-out both;
}

.thank-you {
  font-size: 3.2rem;
  color: #1A4A6A;
  margin-bottom: 1.6rem;
  font-weight: bold;
  text-shadow: 0 2px 8px rgba(26, 74, 106, 0.2);
}

.end-text {
  font-size: 1.35rem;
  line-height: 2.1;
  color: #2A4A5A;
  margin-bottom: 2rem;
  text-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
}

.contact-section {
  background: rgba(255, 252, 250, 0.45);
  border-radius: 18px;
  padding: 1.8rem 2.2rem;
  margin-bottom: 2rem;
  box-shadow: 0 4px 18px rgba(126, 200, 227, 0.08);
  border: 1px solid rgba(200, 220, 235, 0.2);
  backdrop-filter: blur(12px);
}

.contact-label {
  font-size: 1rem;
  color: #5A7A8A;
  margin-bottom: 0.5rem;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.06);
}

.contact-value {
  font-size: 1.25rem;
  color: #1A4A6A;
  font-weight: 600;
  text-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
}

.footer {
  color: #4A6A7A;
  font-size: 1.1rem;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.06);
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
