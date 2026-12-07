<p align="center">
  <img alt="logo" src="https://www.wit-ui.com/logo.png" width="160">
</p>

<h1 align="center">Wit-ui</h1>

<p align="center">
  <strong>AI 全栈融合体：契约、代码与交付的一体化构建体系</strong><br>
  以契约为单一事实来源，以 Monorepo 为统一视图，以 AI 为跨端执行引擎，融合微前端多端统一与 Spring Cloud 微服务架构
</p>

<p align="center">
  <a href="https://www.wit-ui.com"><img src="https://img.shields.io/badge/官网-wit--ui.com-4e88f3?logo=googlechrome&logoColor=white" alt="官网"></a>
  <a href="https://www.wit-ui.com/introduction.html"><img src="https://img.shields.io/badge/文档-introduction-4e88f3?logo=readme&logoColor=white" alt="文档"></a>
  <a href="README_EN.md"><img src="https://img.shields.io/badge/语言-English-4e88f3?logo=translate&logoColor=white" alt="English"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Vue-3.x-42b883?logo=vuedotjs&logoColor=white" alt="Vue3">
  <img src="https://img.shields.io/badge/Pinia-2.x-f7d336?logo=vue&logoColor=black" alt="Pinia">
  <img src="https://img.shields.io/badge/Vite-5.x-646cff?logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/TypeScript-5.x-3178c6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Element_Plus-2.x-409eff?logo=element&logoColor=white" alt="Element Plus">
</p>

> **10w 级企业级全端全栈架构**，几十个知名企业中后台实践，2026 年最新 AI 全栈融合体系让开发效率提升 **8~10 倍**。
>
> **核心链路**：需求/原型 → AI 生成 UI 设计稿与设计规范 → Design-to-Code 生成微前端微应用与多端页面 → AI 生成 BFF/微服务骨架与接口契约 → AI 增强的 CI/CD 完成构建部署。
>
> 冰冻三尺，非一日之寒；积土成山，非斯须之作。十年磨剑终成锋，一朝破竹势如虹——纸上得来终觉浅，绝知此事要躬行。

> ⚠️ **声明**：本项目仅提供**架构思路参考与学习交流**，不提供任何源码分享、下载或商用授权，敬请谅解。

---

## 🏛️ 架构分层总览

| 层 | 模块 | 核心能力 |
| --- | --- | --- |
| **🎨 产品设计层** | Design-to-Code | 设计稿/原型直接输入 AI 生成多端页面代码，设计令牌与组件规范随生成复用，设计定稿即触发生成，设计与开发并行 |
| **⚙️ 工程实现层** | 契约驱动生成 | OpenAPI 契约为单一事实来源，Java → 契约 → TS 单向生成，契约变更触发 codegen，编译期暴露类型不一致，AI 完成跨端原子变更 |
| **🚀 交付流水线层** | AI 增强 DevOps | 双流水线 + 契约触发联动，affected 只构建受影响部分，契约测试 + E2E 验证融合体一致性，AI 生成测试、审查代码与部署配置 |
| **🏗️ 目标架构层** | 多端统一全栈架构 | 微前端统一多端，Spring Cloud 微服务按业务域拆分，BFF 适配各端，一套后端服务多端消费，独立部署并行迭代 |
| **☁️ 基础设施层** | 云原生架构 | K8s 编排 + 服务网格 + IaC，环境配置代码化、可复现，弹性伸缩、滚动更新与自愈 |
| **🧩 工程协同层** | Monorepo | pnpm workspace + Gradle 多模块 + Nx 统一仓库，一次提交覆盖前后端与契约，AI 在完整全栈上下文中做原子化跨端变更 |

> 研发态引入生成式 AI，形成从原型/UI 设计稿到代码、从微前端多端页面到微服务骨架的 **Design-to-Code** 与 **Prototype-to-Product** 流水线；目标系统采用 **微前端 + 多端统一 + 微服务 + BFF** 的全端全栈架构，依托云原生基础设施与 Monorepo 工程协同，显著压缩企业级系统的搭建周期。

### 传统开发 vs. AI 全栈融合体

| 层 | 传统开发 | AI 全栈融合体 | 核心差异 |
| --- | --- | --- | --- |
| 🎨 产品设计层 | 设计师出图，开发照着还原，常有色差 | 设计稿丢给 AI，直接出多端页面 | 设计稿直接变代码，不用人工翻译 |
| ⚙️ 工程实现层 | 前后端各写各的，接口靠口头同步 | 接口契约定好，代码自动生成 | 接口一改，前后端一起更新，不怕对不上 |
| 🚀 交付流水线层 | 各跑各的流水线，问题靠联调发现 | 自动测试 + 只构建改动部分 | 集成问题在提交时就暴露，不等上线 |
| 🏗️ 目标架构层 | 每个端建一套系统，重复造轮子 | 一套微服务撑起所有端 | 写一次业务逻辑，Web、App、小程序都能用 |
| ☁️ 基础设施层 | 手动装环境、手动扩容 | 容器自动部署、自动伸缩 | 环境配置写进代码，哪台机器跑都一样 |
| 🧩 工程协同层 | 代码分好几个仓库，来回搬运 | 所有代码一个仓库统一管理 | 改一处，前后端一起生效，不用发三次版 |

---

## 🔊 支持多端

> 全部方案均深度整合了 AI 编程助手 Skill 规范库，设计稿/原型 → AI 生成各端页面代码，多端统一由同一融合体输出。

| 端 | 技术栈 | 编辑器 |
| --- | --- | --- |
| **Web 前端** | Vue3 + Pinia + Vite + TS + Element Plus | VSCode |
| **移动端方案 1** | Uniapp + Vue3 + Pinia + Vite + TS | VSCode |
| **移动端方案 2** | Flutter + GetX | VSCode |
| **移动端方案 3** | ReactNative + Expo | VSCode |
| **小程序端** | Uniapp + Vue3 + Pinia + Vite + TS（微信/支付宝/抖音小程序） | VSCode |
| **桌面端** | Electron + Vue3 + Pinia + Vite + TS + Element Plus | VSCode |

## 📁 目录结构（双构建系统并存）

```text
wit-fusion/
├── pnpm-workspace.yaml          # 前端与共享包
├── nx.json                       # 跨 JS / Gradle 的项目图与任务编排
├── apps/                         # 前端：微前端基座、移动端、桌面端、小程序
│   ├── web-shell/                # 微前端基座
│   ├── web-sub-app-*/            # 微应用
│   ├── mobile/
│   ├── desktop/
│   └── miniapp/
├── services/                     # 后端：Spring Cloud 微服务
│   ├── pom.xml                   # 或 settings.gradle（父 POM / 多模块聚合）
│   ├── user-service/
│   ├── order-service/
│   └── gateway/
├── contracts/                    # 契约层：OpenAPI 规范（单一事实来源）
│   ├── user-api.yaml
│   └── order-api.yaml
└── packages/                     # 跨端共享（TS）
    ├── api-client/               # 由 contracts 生成的类型化客户端
    ├── ui/
    ├── types/                    # 由 contracts 生成的共享类型
    └── config/
```

> **全端 AI 驱动的三态协同联调**：前端、后端与数据库在同一契约与同一代码视图中，由 AI 同步生成、同步变更、同步验证。

#### 三态如何"同时协作联调"

| 态 | 传统联调 | AI 驱动三态协同 |
| --- | --- | --- |
| **数据态（数据库）** | 后端先建表，前端不知道字段，等接口文档 | Schema 变更即触发下游：AI 同步更新实体、DTO、契约、前端类型 |
| **后端态（Spring Cloud）** | Controller 写完再补文档，文档常滞后 | 契约由 Schema 派生，后端实现与契约同一次生成/修改 |
| **前端态（多端）** | 手写接口类型，字段对不上靠联调发现 | 类型由契约生成，Schema 改字段 → 前端编译期报错 |
| **联调时机** | 三方代码都写完，进测试环境联调 | 提交前在 Monorepo 内完成一致性验证，联调前移 |
| **联调验证** | 人工点页面、看日志、对字段 | 契约测试 + Schema 迁移测试 + E2E 自动验证 |

> **关键变化**：联调不再是"三个人约时间对接口"，而是 AI 在一次任务中把三态改完，流水线自动验证三态一致。人只需要审查 AI 的变更，而不是充当三态之间的"人肉同步器"。

#### 技术落点：三态之间的两条链

- **链一：Schema → 后端 → 契约** —— 数据库迁移脚本（Flyway/Liquibase）或 ORM 实体变更 → AI 同步生成/修改 Spring 实体、DTO、Repository、Controller → 由 springdoc-openapi 或契约优先方式产出 OpenAPI。
- **链二：契约 → 前端类型与调用** —— OpenAPI 契约 → openapi-typescript / orval 生成 TS 类型与 API 客户端 → 多端（Web、移动端、小程序、桌面端）统一消费 → 编译期暴露字段不一致。

AI 的执行闭环：**改 Schema → 改 Java 实体与 DTO → 更新契约 → 重新 codegen → 修复前端编译错误 → 跑契约测试与迁移测试 → 一次提交**。这条闭环在 Monorepo 中才能成立——三态代码、迁移脚本、契约文件、生成产物都在同一工作区，AI 拥有完整上下文。

## 🔊 安装说明

> 本项目是一个**前后端一体化全栈体系**，不仅包含前端多端应用，还包含 Spring Cloud 微服务后端，部署时需前后端同时部署。
>
> 后端采用 **Spring Cloud 标准架构若依管理系统**：<https://doc.ruoyi.vip/>

```bash
# ========== 环境准备（前端） ==========
# win10 安装 node：node-v20.19.1-x64.msi(https://nodejs.org/download/release/v20.19.1/node-v20.19.1-x64.msi)
# vscode 快速生成语法糖模板：element-plus-helper（vue 页面中输入 wit- 指令即可快速生成语法糖模板 / 输入 el- 快速生成代码）（必须安装）
# css 编译时格式校验：stylelint（必须安装）
# vue3 Ts 格式化：Vue - Official（必须安装）
# import 引入自动补全：Auto Import（必须安装）
# 自动补全 html 标签：Auto Close Tag（推荐安装）
# 自动重命名 html 标签：Auto Rename Tag（推荐安装）
# 查看你引入的依赖模块大小：Import Cost（可不安装）
# 查看查看 git 提交历史：Git History（可不安装）

# ========== 克隆项目 ==========
git clone https://github.com/wituijs/wit-fusion.git

# ========== 安装包管理器与镜像 ==========
npm install -g pnpm                                  # 安装 pnpm
npm install -g cnpm --registry=https://registry.npmmirror.com  # 安装淘宝镜像
npm install -g yarn                                  # 安装 yarn

npm config get registry                              # 查看当前 npm 源
npm set registry https://registry.npmmirror.com/     # 设置 npm 源
pnpm config get registry                             # 查看当前 pnpm 源
pnpm set config registry https://registry.npmmirror.com/  # 设置 pnpm 源
yarn config get registry                             # 查看当前 yarn 源
yarn config set registry https://registry.npmmirror.com/  # 设置 yarn 源

# ========== 安装依赖与运行 ==========
pnpm i                                               # 安装依赖（pnpm、yarn、cnpm、npm 均可，推荐用 pnpm 或 cnpm）
npm run dev                                          # 本地开发
npm run build                                        # 生产打包

# ========== 缓存管理 ==========
npm config get cache                                 # npm 查看缓存路径
npm cache clean --force                              # npm 删除缓存
pnpm store path                                      # pnpm 查看缓存路径
pnpm store prune                                     # pnpm 删除缓存
yarn cache dir                                       # yarn 查看缓存路径
yarn cache clean                                     # yarn 删除缓存
```

### 后端部署（Spring Cloud 微服务）

```bash
# ========== 环境准备（后端） ==========
# JDK 17+、Maven 3.8+、MySQL 8.0、Redis 6+、Nacos 2.x（注册中心与配置中心）

# ========== 拉取并初始化 ==========
git clone <后端仓库地址>                              # 拉取后端工程（Gradle 多模块）
# 在 MySQL 中执行 sql/ 目录下的初始化脚本
# 在 Nacos 控制台导入 config/ 目录下的配置文件

# ========== 本地开发 ==========
# 先启动基础服务：MySQL、Redis、Nacos
# 按 order：gateway -> auth -> system 等业务模块依次启动

# ========== 生产部署 ==========
mvn clean package -DskipTests                        # Maven 打包（或 gradle bootJar）
# 各微服务以 jar 包形式部署，网关统一对外暴露
# 推荐：Docker 镜像化 + Kubernetes 编排（含健康检查、弹性伸缩、滚动更新）
```

#### 标准微服务部署方案

后端基于若依 RuoYi-Cloud 标准微服务架构，完整部署文档参考官方手册：<https://doc.ruoyi.vip/ruoyi-cloud/>

标准部署步骤：

```bash
# 1. 启动基础服务（MySQL、Redis、Nacos）
#    可用上方 docker-compose.yml 一键拉起

# 2. 初始化数据库
#    执行 sql/ry-cloud/ry_config_*.sql（Nacos 配置库）
#    执行 sql/ry-cloud/ry_*.sql（业务库）

# 3. 导入 Nacos 配置
#    将 sql/ry-cloud/ry_config_*.sql 中的配置导入 Nacos 控制台
#    修改 application-dev.yml 中的 MySQL/Redis 连接信息

# 4. 打包
mvn clean package -DskipTests

# 5. 按顺序启动服务
#    Nacos -> 网关(gateway) -> 认证(auth) -> 系统(system) -> 其他业务模块
```

#### 基础组件版本推荐

| 组件 | 推荐版本 | 说明 |
| --- | --- | --- |
| JDK | 17 / 21（LTS） | Spring Cloud 2023.x 要求 JDK 17+ |
| Maven | 3.8+ | 或使用 Gradle 8.x 多模块构建 |
| MySQL | 8.0+ | 主从可选，按业务量决定 |
| Redis | 6.2+ / 7.x | 缓存、分布式锁、token 存储 |
| Nacos | 2.2+ | 注册中心 + 配置中心，建议集群部署 |
| Sentinel | 1.8+ | 流控降级（按需） |

#### Docker Compose 一键启动基础服务

```yaml
# docker-compose.yml —— 本地/测试环境快速拉起 MySQL + Redis + Nacos
version: "3.8"
services:
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: root123
    ports: ["3306:3306"]
    volumes:
      - ./sql:/docker-entrypoint-initdb.d   # 首次启动自动执行初始化脚本
  redis:
    image: redis:7
    ports: ["6379:6379"]
  nacos:
    image: nacos/nacos-server:v2.2.3
    environment:
      MODE: standalone
    ports: ["8848:8848", "9848:9848"]
```

```bash
docker compose up -d                                  # 一键启动基础服务
```

#### 前端产物托管（Nginx）

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;                       # 前端打包产物（npm run build 输出）
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;             # history 路由回退
    }

    location /api/ {
        proxy_pass http://gateway:8080/;              # 反向代理到 Spring Cloud 网关
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

## 🔊 启动流程

了解整个框架的工作流程，会对我们以后开发有很大的帮助，以下是框架访问一个网页的工作流程，逻辑代码 `src/wit/plugins/permissions.js`。

![路由守卫权限流程图](https://www.wit-ui.com/flowchart.svg)

- 网站启动后，会加载全局配置
- 用户访问一个页面（如：`/index`）后，会验证是否有 token，没有会跳转到 `/login` 页面
- 持有 token 后，会通过 `/userInfo` 接口获取用户信息（包含：用户名、头像、guard）
- 根据全局配置，选择前端导出路由或者后端导出路由，根据用户 roles 和 ability 过滤，放入 vue router
- 打开 `/index` 页面

## 🔊 项目开发必要接口

本项目需要三个必要的接口，联调前务必保证这登录接口、用户信息接口、退出接口无问题，请注意 `application/x-www-form-urlencoded;charset=UTF-8` 与 `application/json;charset=UTF-8` 请求的区别，具体可在 `src/config/setting.config.ts` 中配置。

> 注意：除登录接口外其他接口连接后端后携带 token，格式如下 `Authorization: Bearer admin-token-24ba1FFF-AcC8-f0AE-ECea-A1EE12d712Ae`（后端在登陆时返回给你的 token 字符串）。

### 登录接口 `/login`（post 请求）

application/json;charset=UTF-8 请求参数（默认格式）：

```json
{
  "username": "admin",
  "password": "123456"
}
```

返回格式（必须严格按照此格式，不能为空。这里返回的 token 会在今后所有的接口中自动通过 headers 的 Authorization 携带到后端，后端注意接收并处理跨域问题）：

```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "token": "admin-accessToken-xxxxxx"
  }
}
```

### 用户信息接口 `/userInfo`（get 请求）

此接口默认会通过 headers 将 Authorization（token）传递到后端，后端根据 headers 判断用户所包含的权限，并返回相应的数据即可。

返回格式（必须严格按照此格式，不能为空）。[rbac 文档](https://auth0.com/docs/manage-users/access-control/sample-use-cases-role-based-access-control)：

```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "username": "admin",
    "roles": ["Admin"],
    "permissions": ["read:system", "write:system", "delete:system"],
    "avatar": "https://i.gtimg.cn/club/item/face/img/2/16022_100.gif"
  }
}
```

### 退出接口 `/logout`（get 请求）

此接口默认会通过 headers 将 Authorization（token）传递到后端，后端根据 headers 判断用户所包含的权限，退出对应的账号即可。

返回格式：

```json
{
  "code": 200,
  "msg": "success"
}
```

- 其余可配置关闭的接口，如顶部的搜索、通知接口请自行查看 `mock/controller` 下的示例
- 接口风格将都是 restful 的规范

## 🔊 前端请求示例

> 强烈建议：所有请求放到 `src/api` 文件夹下。

post 请求示例：

```ts
import request from "@/utils/request";

export function getList(data) {
  return request({
    url: "/table/list",
    method: "post",
    data,
  });
}
```

get 请求示例：

```ts
import request from "@/utils/request";

export function getList(params) {
  return request({
    url: "/table/list",
    method: "get",
    params,
  });
}
```

## 🔊 前端请求约定

- 请求中会在 headers 中自动传入 token，格式如下 `Authorization: Bearer admin-token-24ba1FFF-AcC8-f0AE-ECea-A1EE12d712Ae`（后端在登陆时返回给你的 token 字符串）

表格中请求参数约定：

```json
{
  "pageNum": 1, // 页数
  "pageSize": 10 // 每页条数
}
```

restful 的规范，后端返回 JSON 数据的约定：

```json
{
  "code": 200, // 成功的状态码
  "msg": "success", // 提示信息
  "data": {
    "list": [{}, {}, {}], // 返回数组
    "total": 238 // 总条数（表格中用到，其它接口可以不返回）
  }
}
```

## 🔊 后端返回 code 的约定

常用的 code：**200-正常 500-错误提示用 401-回到登录页用 402-刷新 token 用**

```text
200: '服务器成功返回请求数据', // 常用
201: '新建或修改数据成功',
202: '一个请求已经进入后台排队(异步任务)',
204: '删除数据成功',
400: '发出信息有误',
401: '用户没有权限(令牌失效、用户名、密码错误、登录过期)', // 常用
402: '令牌过期', // 常用
403: '用户得到授权，但是访问是被禁止的',
404: '访问资源不存在',
406: '请求格式不可得',
410: '请求资源被永久删除，且不会被看到',
500: '服务器发生错误', // 常用
502: '网关错误',
503: '服务不可用，服务器暂时过载或维护',
504: '网关超时',
```

## 🔊 tsconfig.json 详解

```jsonc
"incremental": true,               // TS编译器在第一次编译之后会生成一个存储编译信息的文件，第二次编译会在第一次的基础上进行增量编译，可以提高编译的速度
"tsBuildInfoFile": "./buildFile",  // 增量编译文件的存储位置
"diagnostics": true,               // 打印诊断信息
"target": "ES5",                   // 目标语言的版本
"module": "CommonJS",              // 生成代码的模板标准
                                   // 默认值 target === "es3" or "es5" ? "commonjs" : "es6"
"outFile": "./app.js",             // 将多个相互依赖的文件生成一个文件，可以用在AMD模块中，
                                   // 即开启时应设置"module": "AMD",
                                   // target 为 es6 时: ["dom", "es6", "dom.iterable", "scripthost"]
"allowJS": true,                   // 允许编译器编译JS，JSX文件
"checkJs": true,                   // 允许在JS文件中报错，通常与allowJS一起使用
"outDir": "./dist",                // 指定输出目录
"rootDir": "./",                   // 指定输出文件目录(用于输出)，用于控制输出目录结构
"declaration": true,               // 生成声明文件，开启后会自动生成声明文件
"declarationDir": "./file",        // 指定生成声明文件存放目录
"emitDeclarationOnly": true,       // 只生成声明文件，而不会生成js文件
"sourceMap": true,                 // 生成目标文件的sourceMap文件
"inlineSourceMap": true,           // 生成目标文件的inline SourceMap，inline SourceMap会包含在生成的js文件中
"declarationMap": true,            // 为声明文件生成sourceMap
"typeRoots": [],                   // 声明文件目录，默认时node_modules/@types
"types": [],                       // 加载的声明文件包
                                   // 如果指定了某个值，她会在 typeRoots 下找这个包，找到了就只加载这个包
"removeComments": true,            // 删除注释
"noEmit": true,                    // 不输出文件,即编译后不会生成任何js文件
"noEmitOnError": true,             // 发送错误时不输出任何文件
"noEmitHelpers": true,             // 不生成helper函数，减小体积，需要额外安装，常配合importHelpers一起使用
"importHelpers": true,             // 通过tslib引入helper函数，文件必须是模块
"downlevelIteration": true,        // 降级遍历器实现，如果目标源是es3/5，那么遍历器会有降级的实现
"strict": true,                    // 开启所有严格的类型检查
"alwaysStrict": true,              // 在代码中注入'use strict'
"noImplicitAny": true,             // 不允许隐式的any类型
"strictNullChecks": true,          // 不允许把null、undefined赋值给其他类型的变量
"strictFunctionTypes": true,       // 不允许函数参数双向协变
"strictPropertyInitialization": true, // 类的实例属性必须初始化
"strictBindCallApply": true,       // 严格的bind/call/apply检查
"noImplicitThis": true,            // 不允许this有隐式的any类型
"noUnusedLocals": true,            // 检查只声明、未使用的局部变量(只提示不报错)
"noUnusedParameters": true,        // 检查未使用的函数参数(只提示不报错)
"noFallthroughCasesInSwitch": true, // 防止switch语句贯穿(即如果没有break语句后面不会执行)
"noImplicitReturns": true,         // 每个分支都会有返回值
"esModuleInterop": true,           // 允许export=导出，由import from 导入
"allowUmdGlobalAccess": true,      // 允许在模块中全局变量的方式访问umd模块
"moduleResolution": "node",        // 模块解析策略，ts默认用node的解析策略，即相对的方式导入
"baseUrl": "./",                   // 解析非相对模块的基地址，默认是当前目录
"paths": {                         // 路径映射，相对于baseUrl
  // 如使用jq时不想使用默认版本，而需要手动指定版本，可进行如下配置
  "jquery": ["node_modules/jquery/dist/jquery.min.js"]
},
"rootDirs": ["src", "out"],        // 将多个目录放在一个虚拟目录下，用于运行时，
                                   // 即编译后引入文件的位置可能发生变化，
                                   // 这也设置可以虚拟src和out在同一个目录下，不用再去改变路径也不会报错
"listEmittedFiles": true,          // 打印输出文件
"listFiles": true,                 // 打印编译的文件(包括引用的声明文件)
"jsx": "Preserve",                 // 在 .tsx 中支持 JSX ：React 或 Preserve
"jsxFactory": "",                  // 默认值 React.createElement。jsx 设置为 React 时使用的创建函数
"lib": [                           // 编译过程中需要引入的库文件的列表
  "es5",
  "es2015",
  "es2016",
  "es2017",
  "es2018",
  "dom"
]
// 指定一个匹配列表（属于自动指定该路径下的所有ts相关文件）
"include": ["src/**/*"],
// 指定一个排除列表（include的反向操作）
"exclude": ["demo.ts"],
// 指定哪些文件使用该配置（属于手动一个个指定文件）
"files": ["demo.ts"]
```

## 🔊 提高网站加载速度

nginx 配置：`vim /etc/nginx/nginx.conf`

```nginx
# 是否启动gzip压缩,on代表启动,off代表开启
gzip on;

# 需要压缩的常见静态资源
gzip_types text/plain application/javascript application/x-javascript text/css application/xml text/javascript application/x-httpd-php image/jpeg image/gif image/png;

# 由于nginx的压缩发生在浏览器端而微软的ie6很坑爹,会导致压缩后图片看不见所以该选项是禁止ie6发生压缩
gzip_disable "MSIE [1-6]\.";

# 如果文件大于1k就启动压缩
gzip_min_length 1k;

# 以16k为单位,按照原始数据的大小以4倍的方式申请内存空间,一般此项不要修改
gzip_buffers 4 16k;

# 压缩的等级,数字选择范围是1-9,数字越小压缩的速度越快,消耗cpu就越大
gzip_comp_level 2;

# 引导的在/etc/nginx/conf.d目录下所有后缀为.conf的子配置文件
include /etc/nginx/conf.d/*.conf;
```

修改完后重新校验并加载配置：

```bash
nginx -t
nginx -s reload
```
