---
layout: home

title: Wit-ui
titleTemplate: AI 全栈融合体：契约、代码与交付的一体化构建体系。以契约为单一事实来源，以 Monorepo 为统一视图，以 AI 为跨端执行引擎，融合微前端多端统一与 Spring Cloud 微服务架构。

hero:
  name: Wit-ui
  text: "AI 全栈融合体\n契约、代码与交付的一体化构建体系"
  tagline: "以契约为单一事实来源，以 Monorepo 为统一视图，以 AI 为跨端执行引擎，融合微前端多端统一与 Spring Cloud 微服务架构"
  image:
    src: /logokai.png
    alt: Wit-ui
    id: "image-src-kai"
  actions:
    - theme: brand
      text: 开始使用
      link: /introduction.html
    - theme: cta vueschool
      text: 观看视频介绍
      link: https://www.bilibili.com/video/BV1bD2UBiEMS/
    # - theme: cta vue-mastery
    #   text: 获取 Pinia 速查表
    #   link: https://www.vuemastery.com/pinia?coupon=PINIA-DOCS&via=eduardo

features:
  - title: 🎨 产品设计层 · Design-to-Code
    details: 设计稿/原型直接输入AI生成多端页面代码，设计令牌与组件规范随生成复用，多端风格一致，设计定稿即触发生成，设计与开发并行。
  - title: ⚙️ 工程实现层 · 契约驱动生成
    details: OpenAPI契约为单一事实来源，Java→契约→TS单向生成，契约变更触发codegen，编译期暴露类型不一致，AI一次任务完成跨端原子变更。
  - title: 🚀 交付流水线层 · AI增强DevOps
    details: 双流水线+契约触发联动，affected只构建受影响部分，契约测试+E2E在流水线验证融合体一致性，AI生成测试、审查代码与部署配置。
  - title: 🏗️ 目标架构层 · 多端统一全栈架构
    details: 微前端统一多端，Spring Cloud微服务按业务域拆分，BFF适配各端，一套后端服务多端消费，微应用/微服务独立部署并行迭代。
  - title: ☁️ 基础设施层 · 云原生架构
    details: K8s编排+服务网格+IaC，环境配置代码化、可复现，弹性伸缩自动触发，滚动更新与自愈，支撑微服务与多端产物的弹性治理。
  - title: 🧩 工程协同层 · Monorepo
    details: pnpm workspace+Gradle多模块+Nx统一仓库，workspace:*软链即时生效，一次提交覆盖前后端与契约，AI在完整全栈上下文中做原子化跨端变更。
  - title: 🔗 三态协同联调 · 全端AI驱动
    details: 前端、后端与数据库在同一契约与同一代码视图中，由AI同步生成、同步变更、同步验证，联调前移至提交前，流水线自动验证三态一致。
  - title: 💎 确定性 · 自验证兜底
    details: 让数据库变更从最怕的事变成可控的事，回归范围从全量猜变成精确算，前后端争议回到事实来源，契约与Schema成为多端复用资产，AI产出有自动验证兜底——用人当同步器的成本换成融合体自验证的确定性。
---

<script setup lang="ts">
import { ref, onMounted, watch } from 'vue'
import HomeSponsors from '@theme/components/HomeSponsors.vue'

const eyeState = ref(0)
const isBlinking = ref(false)
const rotation = ref(0)

// 执行单次眨眼动画
async function blinkOnce() {
  isBlinking.value = true

  // 闭眼
  eyeState.value = 1
  await sleep(260) // 闭眼持续时间

  // 睁眼
  eyeState.value = 0
  await sleep(260) // 睁眼持续时间

  isBlinking.value = false
}

// 随机时间后触发眨眼
function scheduleBlink() {
  if (isBlinking.value) return

  // 随机间隔时间（1-3秒）
  const randomDelay = 1000 + Math.random() * 2000
  setTimeout(() => {
    doubleBlink().then(scheduleBlink)
  }, randomDelay)
}

// 执行连续两次眨眼
async function doubleBlink() {
  if (isBlinking.value) return

  await blinkOnce()
  await sleep(50) // 两次眨眼之间的间隔
  await blinkOnce()
}

// 辅助函数：模拟sleep
function sleep(ms: any) {
  return new Promise((resolve) => setTimeout(resolve, ms))
}

watch(eyeState, (newState) => {
  if (newState === 1) {
    // 闭眼时
    if (document.querySelector('#image-src-kai') &&  document.querySelector('#image-src-bi')){
      document.querySelector('#image-src-kai').style.display = 'none'
      document.querySelector('#image-src-bi').style.display = 'block'
    }
  } else {
    // 睁眼时
    if (document.querySelector('#image-src-kai') &&  document.querySelector('#image-src-bi')){
     document.querySelector('#image-src-kai').style.display = 'block'
     document.querySelector('#image-src-bi').style.display = 'none'
    }
  }
})

onMounted(() => {
  if(!document.querySelector('.image-src-bi')) {
    const container = document.querySelector('.image-container');
    const firstChild = container.firstElementChild;
    const img = document.createElement('img');
    img.src = '/logobi.png';  
    img.alt = 'Wit-ui';
    img.className = 'VPImage image-src';
    img.id = 'image-src-bi';

    const secondChild = firstChild.nextElementSibling;
    container.insertBefore(img, secondChild);
  }
  scheduleBlink()
})
</script>

<HomeSponsors />
