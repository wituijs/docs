<template>
  <div class="sponsors_outer">
    <div class="license-statement">
      <span class="license-icon" aria-hidden="true">
        <svg viewBox="0 0 24 24" width="22" height="22">
          <path
            d="M12 1.75 3.5 5v6.06c0 5.5 3.79 10.64 8.5 11.94 4.71-1.3 8.5-6.44 8.5-11.94V5L12 1.75Z"
            fill="none"
            stroke="currentColor"
            stroke-width="1.5"
            stroke-linejoin="round"
          />
          <path
            d="m8.75 11.75 2.25 2.25 4.25-4.5"
            fill="none"
            stroke="currentColor"
            stroke-width="1.5"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        </svg>
      </span>
      <span class="license-text">
        本框架所集成的全部插件与依赖，均已获得
        <strong>正版授权</strong>，或来源于<strong>开源项目</strong>，
        许可合规、来源可溯，可放心用于商业项目。
      </span>
    </div>
    <p class="footer-note">本站致力于技术方案的分享与交流，内容仅供学习参考，不提供源码分享。</p>
  </div>
</template>

<style scoped>
.sponsors_outer {
  max-width: 1152px;
  margin: 24px auto 56px;
  padding: 0;
}

.license-statement {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 14px;
  margin: 0 auto;
  padding: 22px 36px;
  border-radius: 12px;
  background:
    linear-gradient(135deg, rgba(78, 136, 243, 0.06) 0%, transparent 55%),
    var(--vp-c-bg-soft);
  border: 1px solid var(--vp-c-divider);
  color: var(--vp-c-text-2);
  font-size: 17px;
  line-height: 1.9;
  text-align: center;
  transition: border-color 0.3s ease, box-shadow 0.3s ease;
}

.license-statement:hover {
  border-color: var(--vp-c-brand-1);
  box-shadow: 0 4px 20px rgba(78, 136, 243, 0.12);
}

/* 左侧品牌色竖条 */
.license-statement::before {
  content: '';
  position: absolute;
  left: 0;
  top: 14px;
  bottom: 14px;
  width: 3px;
  border-radius: 3px;
  background: linear-gradient(180deg, var(--vp-c-brand-1), var(--vp-c-brand-2));
  opacity: 0.85;
}

.license-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  width: 42px;
  height: 42px;
  border-radius: 50%;
  color: var(--vp-c-brand-1);
  background: var(--vp-c-brand-soft);
}

.license-text strong {
  color: var(--vp-c-brand-1);
  font-weight: 600;
}

.footer-note {
  margin: 14px auto 0;
  padding: 0 24px;
  max-width: 960px;
  text-align: center;
  color: var(--vp-c-text-3);
  font-size: 13px;
}

.dark .license-statement {
  background:
    linear-gradient(135deg, rgba(78, 136, 243, 0.1) 0%, transparent 55%),
    var(--vp-c-bg-soft);
}

@media (max-width: 768px) {
  .sponsors_outer {
    margin: 16px 16px 40px;
  }

  .license-statement {
    flex-direction: column;
    gap: 12px;
    padding: 20px 20px 20px 26px;
    font-size: 14px;
    line-height: 1.8;
    border-radius: 10px;
    text-align: left;
  }

  .license-statement::before {
    top: 12px;
    bottom: 12px;
  }

  .license-icon {
    width: 36px;
    height: 36px;
  }

  .license-icon svg {
    width: 18px;
    height: 18px;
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

  .license-statement {
    padding: 16px 14px 16px 22px;
    font-size: 13px;
  }
}
</style>
