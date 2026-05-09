# 🌟 伴学老师后台管理系统 (Teacher Admin Platform)

基于 **Vue 3** + **TypeScript** + **Element Plus** 打造的现代化、高颜值后台管理系统。本次针对整体 UI 界面、文字比例和各类组件尺寸进行了深度调优，确保符合现代企业级中后台产品的标准审美与交互体验。

## ✨ 核心亮点与特性

- 🎨 **现代化精美设计**: 深度定制 Element Plus 主题，精细调教全局字体比例（14px 基础字号），优化行高和组件间距，彻底告别文字比例失调与页面比例不协调问题。
- 📊 **可视化数据仪表盘**: 集成 ECharts 实现响应式数据图表展示（用户角色分布、月活跃用户、学生年级、课程统计等），业务数据一目了然。
- 📱 **极致响应式体验**: 完美兼容桌面端与移动端，具备动态抽屉侧边栏与移动端弹窗适配策略。
- ⚡ **疾速开发体验**: 采用 Vite 构建引擎，配合 Vue 3 Composition API 提供如丝般顺滑的开发反馈。
- 🛡️ **严格的工程化约束**: 原生 TypeScript 强类型支持，集成 ESLint + Prettier 自动化代码规范，保证团队代码风格一致。

## 🚀 快速开始

### 方式一：Docker 部署 (推荐)

项目内置了 Docker 配置，一键即可拉起环境：

```shell
docker compose up -d
```
> **访问地址**: http://localhost:8080 (Docker 代理映射端口)

### 方式二：本地开发环境

如果您需要进行二次修改或开发，请确保本地已配置 `Node.js` (推荐 v18+) 和 `pnpm` 依赖包管理器。

```shell
# 1. 安装相关项目依赖
pnpm install

# 2. 启动本地开发服务器
pnpm run dev
```
> **本地开发地址**: 通常为 http://localhost:5173

```shell
# 生产环境编译构建
pnpm run build
```

## 🛠️ 核心技术栈

- **架构/核心框架**: Vue 3.5+ (采用纯 Composition API 范式)
- **开发语言**: TypeScript 5+
- **前段构建工具**: Vite
- **UI 组件库/Design**: Element Plus
- **前端数据可视化**: ECharts (搭配 vue-echarts 使用)
- **前端状态管理**: Pinia
- **页面路由控制**: Vue Router 4
- **HTTP 网络请求**: Axios
- **单元测试框架**: Vitest
- **代码规范及格式化**: ESLint 9 + Prettier

## 📂 项目结构规范

```text
src/
├── api/           # 后端 API 请求服务封装
├── layouts/       # 核心布局容器 (响应式的 AdminLayout)
├── router/        # Vue Router 路由及白名单配置
├── stores/        # Pinia 状态仓库 (包含基于本地的数据模拟)
├── types/         # TypeScript 全局接口与类型声明 (User/Product等)
├── utils/         # 基础业务公共工具函数
├── views/         # 页面视图组件目录
│   ├── Dashboard.vue    # 丰富的数据概览控制台
│   ├── Teachers.vue     # 师资管理与配置中心
│   ├── Students.vue     # 学员信息与年级管理
│   ├── Courses.vue      # 排课与课程介绍维护
│   └── Login.vue        # 现代化美观的登录界面
├── App.vue        # Vue 顶级挂载根组件
└── main.ts        # 全局入口与生态插件(Element, ECharts)注册中心
```

## 🎯 系统业务功能清单

- [x] **登录安全系统**: 现代化登录拦截，安全进入后台管理界面
- [x] **数据全景看板**: 统计卡片、月活跃用户趋势线图、等多种可视化数据呈现
- [x] **老师信息管理**: 对老师账号进行增、删、改、查等日常维护，支持分页和快速文本检索
- [x] **学生档案管理**: 记录学生就读年级及联系邮箱等信息，支持动态编辑变更
- [x] **课程体系编排**: 结合老师名单绑定授课任务，维护课程详细说明及评价体系
- [x] **解耦式 Mock 工作流**: 依托强大的前端 Pinia Store 集成拦截，开箱即用，免去繁琐后端接口配置即可体验完整业务闭环
