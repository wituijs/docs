<template>
  <div class="sponsors_outer">
    <HomeSponsorsGroup name="Silver" size="30" />
    <p class="footer-note">本站致力于技术方案的分享与交流，内容仅供学习参考，不提供源码分享。</p>
    <StatementModal />
  </div>
</template>

<script setup lang="ts">
import HomeSponsorsGroup from './HomeSponsorsGroup.vue'
import StatementModal from './StatementModal.vue'
</script>

<style scoped>
.sponsors_outer {
  max-width: 1152px;
  margin: 24px auto 56px;
  padding: 0;
}

.footer-note {
  margin: 14px auto 0;
  padding: 0 24px;
  max-width: 960px;
  text-align: center;
  color: var(--vp-c-text-3);
  font-size: 13px;
}

@media (max-width: 768px) {
  .sponsors_outer {
    margin: 16px 16px 40px;
  }

  .footer-note {
    margin-top: 10px;
    padding: 0 8px;
    font-size: 12px;
  }
}

@media (max-width: 480px) {
  .sponsors_outer {
    margin: 12px 12px 32px;
  }
}
</style>
