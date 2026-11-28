# witPlayer 视频播放器组件 %{#witPlayer}%

`witPlayer`是一个轻量级视频播放器组件，支持 MP4、HLS/M3U8、直播流，完美适配移动端。支持 P2P 加速：免费公共 tracker 零成本开启，swarm 增长后可一行配置切换自建 tracker；AI 动态去水印：OCR 自动识别画面广告水印并实时高斯模糊打码，还原干净观看画面；AI 动态语言转字幕：自动识别视频语音内容并实时生成字幕。体积小巧仅249KB（Gzipped），零依赖，100% TypeScript编写，提供简洁易用的API接口。[查看效果>>](https://www.wit-ui.com/witplayer/#demo)

## 特性 %{#features}%

- **多格式支持**：支持 MP4、HLS/M3U8、FLV 等主流视频格式
- **直播支持**：完美支持 HLS 直播流，低延迟播放
- **P2P 加速**：⚡ 内置免费公共 tracker，`p2p: true` 一行配置零成本开启，节省带宽；swarm 规模增长后可通过 `p2pTrackers` 一行配置切换自建 tracker（支持与公共 tracker 混用）
- **AI 动态去水印**：🧹 OCR 自动识别画面中的广告文字水印（棋牌/捕鱼/注册等）并实时高斯模糊打码，还原干净观看画面
- **AI 动态语言转字幕**：🗣️ 自动识别视频语音内容并实时生成字幕
- **移动端适配**：触摸交互流畅，响应式布局
- **轻量易用**：体积小巧，API 简洁，快速集成
- **弹幕支持**：支持发送弹幕功能

## 用法实例 %{#dome}%

### 基础用法

```html
<!-- 1. 引入播放器 -->
<script src="https://www.wit-ui.com/witplayer/witplayer.js"></script>

<!-- 2. 创建容器 -->
<div id="player"></div>

<!-- 3. 初始化播放器 -->
<script>
  const player = new witplayer({
    container: '#player',
    src: 'video.m3u8',
    isM3u8: true,
    p2p: true,              // 开启 P2P 加速（可选）
    onP2pStats: s => {      // 每秒回调加速数据（可选）
      console.log(s.percent, s.speed, s.peers)
    }
  })

  // API 方法
  player.play()       // 播放
  player.pause()      // 暂停
  player.stop()       // 停止
  player.seek(30)     // 跳转
  player.setVolume(0.5) // 音量
  player.destroy()    // 销毁
</script>
```

### MP4视频播放

```html
<script>
  const player = new witplayer({
    container: '#player',
    src: 'video.mp4',
    isM3u8: false
  })
</script>
```

### 直播流播放

```html
<script>
  const player = new witplayer({
    container: '#player',
    src: 'https://example.com/live/stream.m3u8',
    isM3u8: true,
    live: true
  })
</script>
```

### P2P 加速播放 %{#p2p}%

业务系统无需集成代码，直接用链接调起播放页（默认开启 P2P 加速，自动识别 m3u8 / mp4）：

```
http://b2b.wit-ui.com/?url=https://example.com/video.m3u8
```

参数说明：`url` 为视频地址；加 `&p2p=0` 可关闭 P2P 加速。

默认使用公共 tracker（`tracker.novage.com.ua` 等），无需任何配置即可互连。当 swarm 规模上来后，建议自建 tracker 提升命中率与首连速度——部署好后通过 `p2pTrackers` 一行配置即可切换：

```html
<script>
  const player = new witplayer({
    container: '#player',
    src: 'video.m3u8',
    isM3u8: true,
    p2p: true,
    // 自建 tracker（wss 地址），支持与公共 tracker 混用，提升容灾
    p2pTrackers: ['wss://tracker.your-domain.com/announce']
  })
</script>
```

数组内可同时填写多个地址：自建 tracker 放第一位优先使用，保留公共 tracker 兜底。

:::tip
P2P 加速来自观看同一视频的观众互连，单窗口无节点属正常；用两台设备/浏览器打开同一地址即可看到加速效果。点击播放器左上角 P2P 徽标可查看加速详情。
:::

### AI 动态去水印 %{#aiWatermark}%

开启后播放器自动识别画面中的广告文字水印（棋牌/捕鱼/注册等）并实时高斯模糊打码，还原干净的观看画面。播放器左上角「AI去水印」徽标实时显示状态：AI去水印扫描中 / AI去水印中。

开关 `aiWatermark` 打开时，`tesseractCdn` 与 `langPath` 必填；关键词与白名单不传使用内置默认：

```html
<script>
  const player = new witplayer({
    container: '#player',
    src: 'video.m3u8',
    isM3u8: true,
    aiWatermark: true,
    aiWatermarkConfig: {
      // [必填] OCR 引擎与中文精简语言包 CDN
      tesseractCdn: 'https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js',
      langPath: 'https://cdn.jsdelivr.net/npm/@tesseract.js-data/chi_sim/4.0.0_best_int',
      // [可选] 广告关键词
      keywords: ['棋牌', '捕鱼', '注册', '开元', '.com', '网址']
    }
  })
</script>
```

:::tip
首次开启需下载约 1.6MB 中文语言包；识别为后台低频截帧，不影响播放流畅度。若视频服务器禁止跨域读取像素（原生 mp4 / Safari 原生 HLS），徽标会红字提示。
:::

## API

### 初始化配置

| 属性名 | 类型 | 默认值 | 描述 |
| :------ | :------ | :------ | :------ |
| `container` | [`String, HTMLElement`] | - | 播放器容器，支持选择器字符串或DOM元素 |
| `src` | [`String`] | - | 视频地址 |
| `isM3u8` | [`Boolean`] | `false` | 是否为M3U8格式 |
| `live` | [`Boolean`] | `false` | 是否为直播流 |
| `autoplay` | [`Boolean`] | `false` | 是否自动播放 |
| `poster` | [`String`] | - | 视频封面图 |
| `volume` | [`Number`] | `1` | 初始音量（0-1） |
| `p2p` | [`Boolean`] | `false` | 开启 P2P 加速并接收实时统计 |
| `p2pTrackers` | [`Array`] | - | 自建 tracker（wss 地址）列表，放第一位优先使用，支持与公共 tracker 混用 |
| `onP2pStats` | [`Function`] | - | P2P 加速数据回调，每秒触发（`percent` 加速占比、`speed` P2P速度、`peers` 节点数等） |
| `aiWatermark` | [`Boolean`] | `false` | 开启 AI 动态去水印 |
| `aiWatermarkConfig` | [`Object`] | - | AI 去水印配置：`tesseractCdn`（必填，OCR 引擎 CDN）、`langPath`（必填，中文语言包 CDN）、`keywords`（可选，广告关键词） |

### 方法

| 方法名 | 描述 | 参数 |
| :------ | :------ | :------ |
| `play()` | 播放视频 | - |
| `pause()` | 暂停视频 | - |
| `stop()` | 停止播放 | - |
| `seek(time)` | 跳转到指定时间点 | `time`: 时间（秒） |
| `setVolume(value)` | 设置音量 | `value`: 音量值（0-1） |
| `sendDanmaku(text)` | 发送弹幕 | `text`: 弹幕内容 |
| `destroy()` | 销毁播放器实例 | - |

### 事件

| 事件名 | 描述 | 回调参数 |
| :------ | :------ | :------ |
| `play` | 视频开始播放时触发 | - |
| `pause` | 视频暂停时触发 | - |
| `ended` | 视频播放结束时触发 | - |
| `error` | 播放出错时触发 | `error`: 错误信息 |
| `timeupdate` | 播放时间更新时触发 | `currentTime`: 当前播放时间 |

:::tip
1. 播放器支持HLS/M3U8格式需要浏览器支持或引入hls.js库
2. 移动端自动适配触摸交互，支持手势控制
3. 播放器体积小巧，仅249KB（Gzipped），零依赖
4. 完整的TypeScript类型定义，提供更好的开发体验
5. 更多配置选项和高级用法请参考官方文档
6. P2P 加速来自观看同一视频的观众互连，两台设备/浏览器打开同一地址即可看到加速效果
7. AI 去水印首次开启需下载约 1.6MB 中文语言包，识别为后台低频截帧，不影响播放流畅度
:::
