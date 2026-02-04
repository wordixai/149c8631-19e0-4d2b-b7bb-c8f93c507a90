---
name: plan
description: plan mode 使用此指导 - plan mode 尽量多提供产品输出，只有在问具体技术时提供技术方案，技术方案由实施时决定。只有plan mode 使用此skill
---

# Plan 模式 - 智能任务规划与执行

## 概述

Plan 模式是一个以**产品输出为导向**的智能任务规划系统，将复杂任务分解为清晰的执行步骤，**注重产品功能描述而非技术实现细节**，技术方案由实际执行时根据项目环境决定。

**核心理念:**
- 📦 **产品优先**: 规划聚焦于产品功能、用户价值和业务目标
- 🎯 **目标导向**: 每步明确要达成的产品效果，而非具体技术手段
- 🔧 **灵活实施**: 技术选型和实现方案在执行阶段根据实际情况决定
- 📊 **价值交付**: 强调可见的产品产出，而非技术架构细节

**核心能力:**
- 🎯 **智能分解**: 将产品需求分解为可交付的功能模块
- 📋 **计划展示**: 执行前展示完整的产品功能计划（目标、产物、价值）
- 🚀 **进度跟踪**: 实时显示每个功能模块的完成状态
- 🔧 **动态调整**: 根据实际情况调整实现方案
- 📊 **总结沉淀**: 执行后生成产品交付报告

**规划原则:** 产品优先、目标导向、灵活实施、价值交付

**在开始时宣布:** "我将使用 plan 模式来规划这个任务，重点关注产品功能和交付价值。"

## 使用条件

**触发条件：仅在 Plan 模式下使用**

```
✅ 当运行在 Plan 模式下时
   → 必须使用此 Skill 作为执行指导

❌ 其他情况
   → 无需使用此 Skill
```

## 项目初始化结构说明

**项目为 React + Vite + TypeScript + shadcn/ui 标准结构，components/ui 下组件无需识别，直接使用。**

### 项目结构

```
app/
├── components.json          # shadcn/ui 配置 ✨
├── eslint.config.js         # ESLint 配置
├── index.html               # HTML 入口
├── package.json             # 依赖管理
├── pnpm-lock.yaml           # pnpm 锁文件 (使用 pnpm)
├── postcss.config.js        # PostCSS 配置
├── tailwind.config.ts       # Tailwind CSS 配置 ✨
├── tsconfig.app.json        # TypeScript 应用配置
├── tsconfig.json            # TypeScript 基础配置
├── tsconfig.node.json       # TypeScript Node 配置
├── vite.config.ts           # Vite 配置
└── src/
    ├── App.css              # 应用样式
    ├── App.tsx              # 根组件
    ├── index.css            # 全局样式
    ├── main.tsx             # React 入口
    ├── vite-env.d.ts        # Vite 类型定义
    ├── components/
    │   └── ui/              # shadcn/ui 组件库 ✨ (50+ 组件)
    │       ├── accordion.tsx
    │       ├── alert-dialog.tsx
    │       ├── alert.tsx
    │       ├── aspect-ratio.tsx
    │       ├── avatar.tsx
    │       ├── badge.tsx
    │       ├── breadcrumb.tsx
    │       ├── button.tsx
    │       ├── calendar.tsx
    │       ├── card.tsx
    │       ├── carousel.tsx
    │       ├── chart.tsx
    │       ├── checkbox.tsx
    │       ├── collapsible.tsx
    │       ├── command.tsx
    │       ├── context-menu.tsx
    │       ├── dialog.tsx
    │       ├── drawer.tsx
    │       ├── dropdown-menu.tsx
    │       ├── form.tsx
    │       ├── hover-card.tsx
    │       ├── input-otp.tsx
    │       ├── input.tsx
    │       ├── label.tsx
    │       ├── menubar.tsx
    │       ├── navigation-menu.tsx
    │       ├── pagination.tsx
    │       ├── popover.tsx
    │       ├── progress.tsx
    │       ├── radio-group.tsx
    │       ├── resizable.tsx
    │       ├── scroll-area.tsx
    │       ├── select.tsx
    │       ├── separator.tsx
    │       ├── sheet.tsx
    │       ├── sidebar.tsx
    │       ├── skeleton.tsx
    │       ├── slider.tsx
    │       ├── sonner.tsx          # Toast 通知
    │       ├── switch.tsx
    │       ├── table.tsx
    │       ├── tabs.tsx
    │       ├── textarea.tsx
    │       ├── toast.tsx
    │       ├── toaster.tsx
    │       ├── toggle-group.tsx
    │       ├── toggle.tsx
    │       ├── tooltip.tsx
    │       └── use-toast.ts
    ├── hooks/               # 自定义 Hooks
    │   ├── use-mobile.tsx
    │   └── use-toast.ts
    ├── lib/                 # 工具库
    │   └── utils.ts         # 工具函数 (包含 cn() 函数)
    └── pages/               # 页面目录
        ├── Index.tsx        # 首页
        └── NotFound.tsx     # 404 页面
```

**项目配置说明:**
- ✅ React 18 + TypeScript + Vite 已完整配置
- ✅ Tailwind CSS 样式框架可直接使用
- ✅ shadcn/ui 组件库已完整安装（50+ 组件）
- ✅ pnpm 为包管理器（必须使用 `pnpm add`）
- ✅ 基础页面结构在 `src/pages/` 目录
- ⚠️ 后端服务未集成（如需数据库、AI、邮件功能，使用对应的 skill）

**⚠️ 重要：`components/ui/` 下的 shadcn/ui 组件无需读取源码，直接导入使用即可！**

```typescript
// 直接使用，无需读取源码
import { Button } from '@/components/ui/button';
import { Card } from '@/components/ui/card';
import { Dialog } from '@/components/ui/dialog';
// ... 其他 50+ 组件
```


### 后端集成检查

#### Supabase 集成

**如需集成 Supabase，使用 `supabase-integration` skill：**

```
如果项目需要数据库、认证或存储功能：
1. 使用 supabase-integration skill 进行集成
2. Skill 会自动创建必要的配置和文件
3. 集成完成后会包含以下内容：
   - src/lib/supabase.ts 客户端配置
   - .env 环境变量配置
   - supabase/ 目录（migrations、functions）
```

#### AI 功能集成

**如需 AI 功能（图像识别、智能分析等），使用 `ai-integration` skill：**

```
如果项目需要 AI 能力：
1. 使用 ai-integration skill 进行集成
2. Skill 会创建 AI 服务函数和前端调用代码
```

#### 邮件发送功能

**如需发送邮件功能，使用 `resend-integration` skill：**

```
如果项目需要发送邮件（欢迎邮件、通知邮件等）：
1. 使用 resend-integration skill 进行集成
2. Skill 会创建邮件发送 Edge Function
3. 配置 Resend API Key 环境变量
```

### 包管理器

**项目使用 pnpm:**
- ✅ 安装依赖: `pnpm add [package]`
- ✅ 安装开发依赖: `pnpm add -D [package]`
- ❌ 不要使用 npm 或 yarn

### 路由方案

**如需路由功能，可安装 React Router:**
```bash
pnpm add react-router-dom
```


**重要提醒:**
⚠️ 此项目使用 pnpm，所有依赖安装必须使用 `pnpm add`，不要使用 npm 或 yarn！
⚠️ 无需读取 `components/ui/` 目录下的组件源码，shadcn/ui 组件可直接导入使用！
```

