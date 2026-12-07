<p align="center">
  <img alt="logo" src="https://www.wit-ui.com/logo.png" width="160">
</p>

<h1 align="center">Wit-ui</h1>

<p align="center">
  <strong>大型系统微前端架构 · 多端</strong><br>
  精准 Skill 控权 · AI 智能填码 · 截图即代码 · 让开发效率 ×8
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

> **10w 级企业内部系统前端架构**，几十个知名企业中后台实践，2026 年最新前端架构让开发效率提升 **8~10 倍**。
>
> 冰冻三尺，非一日之寒；积土成山，非斯须之作。十年磨剑终成锋，一朝破竹势如虹——纸上得来终觉浅，绝知此事要躬行。

> ⚠️ **声明**：本项目仅提供**架构思路参考与学习交流**，不提供任何源码分享、下载或商用授权，敬请谅解。

---

## 🔊 支持多端

| 端 | 技术栈 | 编辑器 |
| --- | --- | --- |
| **Web 前端** | Vue3 + Pinia + Vite + TS + Element Plus | VSCode |
| **移动端方案 1** | Uniapp + Vue3 + Pinia + Vite + TS | VSCode |
| **移动端方案 2** | Flutter + GetX | VSCode |
| **移动端方案 3** | ReactNative + Expo | VSCode |
| **桌面端** | Electron + Vue3 + Pinia + Vite + TS + Element Plus | VSCode |
| **桌面端（支持 XP）** | Nwjs + Vue2 + Vuex + Vite + JS + Element UI | VSCode |

> 全部方案均深度整合了 AI 编程助手 Skill 规范库。
>
> 📖 开发文档官方网址：<https://www.wit-ui.com>

## 🔊 安装说明

```bash
# ========== 环境准备 ==========
# win10 安装 node：node-v20.19.1-x64.msi(https://nodejs.org/download/release/v20.19.1/node-v20.19.1-x64.msi)
# vscode 中文版插件：Chinese (Simplified)（必须安装）
# vscode 快速生成语法糖模板：element-plus-helper（vue 页面中输入 wit- 指令即可快速生成语法糖模板 / 输入 el- 快速生成代码）（必须安装）
# vscode 代码校验：Eslint（必须安装）
# css 编译时格式校验：stylelint（必须安装）
# vue3 Ts 格式化：Vue - Official（必须安装）
# import 引入自动补全：Auto Import（必须安装）
# 自动补全 html 标签：Auto Close Tag（推荐安装）
# 自动重命名 html 标签：Auto Rename Tag（推荐安装）
# 查看你引入的依赖模块大小：Import Cost（可不安装）
# 查看查看 git 提交历史：Git History（可不安装）

# ========== 克隆项目 ==========
git clone https://github.com/wituijs/wit-admin.git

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
