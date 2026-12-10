---
layout: home

title: Wit-ui
titleTemplate: AI 全栈融合体：契约、代码与交付的一体化构建体系。以接口契约为基准对齐前后端，在 Monorepo 中集中管理全栈代码，由 AI 驱动代码生成与自动联调，统一交付多端应用与 Spring Cloud 微服务架构。

hero:
  name: Wit-ui
  text: "AI 全栈融合体\n契约、代码与交付的一体化构建体系"
  tagline: "以接口契约为基准对齐前后端，在 Monorepo 中集中管理全栈代码，由 AI 驱动代码生成与自动联调，统一交付多端应用与 Spring Cloud 微服务架构"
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
  - title: 🎨 设计到代码（Design-to-Code）
    details: 把设计稿或原型喂给 AI，直接生成各端页面代码，样式风格自动保持统一。设计一确定，代码就出来，设计和开发不用再来回对接。
  - title: ⚙️ 契约驱动的前后端协同
    details: 接口定义是唯一标准，后端和前端代码都从它生成。接口改了，前端类型马上跟着变，编译时就能发现问题，不用等联调才吵起来。
  - title: 🚀 AI 增强的持续交付
    details: 改了哪块就构建哪块，没动过的部分直接跳过。接口测试和页面测试在流水线里自动跑，问题在上线前就被拦住，AI 还能帮忙写测试、查代码。
  - title: 🏗️ 多端统一全栈架构
    details: 网页、手机、桌面、小程序共用同一套后端服务，按业务拆成独立的小服务，各自部署、各自迭代，改一个功能不用回归整个系统。
  - title: ☁️ 云原生基础设施
    details: 容器化部署，环境一键复现，再也不说"在我电脑上是好的"。流量大了自动扩容，服务挂了自动恢复，不用半夜爬起来手工重启。
  - title: 🧩 Monorepo 统一工程管理
    details: 前端、后端、接口定义都在同一个仓库里，改一个共享类型不用再跑三个仓库各改一遍。AI 能看到全部代码，一次改动就能贯穿前后端。
  - title: 🔗 三态协同联调
    details: 数据库加个字段，AI 自动把后端实体、接口定义、前端类型全部同步改好。联调不再是三个人约时间对接口，提交前就自动验证三方一致。
  - title: 💎 全链路自验证兜底
    details: 数据库变更从最怕的事变成可控的事，回归范围精确计算不用全量猜，AI 改完的代码有自动测试兜底验证——人只管审查，不用当"人肉同步器"。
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
