# 语音转文字 Vue 应用

一个基于 Vue 3 和硅基流动 API 的音频转录应用，支持将音频文件转换为文字内容。

## ✨ 功能特性

- 🎙️ 支持多种音频格式（MP3、WAV、M4A 等）
- 🚀 基于硅基流动 SenseVoiceSmall 模型的高精度语音识别
- 📊 实时上传进度显示
- 📋 一键复制转录结果
- 🎨 现代化 iOS 风格 UI 界面
- 📱 完全响应式设计，支持移动设备
- ✨ 自动过滤表情符号

## 🛠 技术栈

- **Vue 3** - 渐进式 JavaScript 框架
- **Vite** - 快速构建工具
- **Axios** - HTTP 请求库
- **硅基流动 API** - 语音转文字服务

## 📋 前置要求

- Node.js >= 20.19.0 或 >= 22.12.0
- pnpm 包管理器
- 硅基流动 API Key

## 🚀 快速开始

### 1. 克隆项目

```bash
git clone https://github.com/q3224536684/vue-audio-transcription
cd vue-audio-transcription
```

### 2. 安装依赖

```bash
pnpm install
```

### 3. 启动开发服务器

```bash
pnpm dev
```

### 4. 获取 API Key

1. 访问 [硅基流动官网](https://siliconflow.cn)
2. 注册账号并获取 API Key
3. 在应用中输入您的 API Key

## 📁 项目结构

```
vue-audio-transcription/
├── public/
│   └── favicon.ico
├── src/
│   ├── App.vue          # 主应用组件
│   └── main.js          # 应用入口文件
├── index.html           # HTML 模板
├── package.json         # 项目配置
├── pnpm-lock.yaml       # 依赖锁定文件
├── vite.config.js       # Vite 配置
└── README.md           # 项目说明
```

## 🎯 使用方法

1. **输入 API Key**：在页面顶部输入您的硅基流动 API Key
2. **选择音频文件**：点击上传区域选择音频文件
3. **开始转录**：点击"开始转录"按钮
4. **查看结果**：转录完成后，结果将显示在下方区域
5. **复制文本**：点击"复制"按钮将结果复制到剪贴板

## 🔧 可用脚本

- `pnpm dev` - 启动开发服务器
- `pnpm build` - 构建生产版本
- `pnpm preview` - 预览生产构建
- `pnpm lint` - 运行 ESLint 代码检查
- `pnpm format` - 格式化代码

## 🌟 核心功能

### 音频文件支持

- 自动检测音频文件类型
- 支持常见音频格式
- 显示文件大小信息

### 上传进度

- 实时显示上传进度条
- 动态状态指示器
- 错误处理和提示

### 转录结果

- 自动过滤表情符号
- 支持一键复制功能
- 可滚动的结果显示区域

## 🎨 界面设计

采用现代化的 iOS 风格设计：

- 圆角卡片布局
- 柔和的阴影效果
- 蓝色主题色彩
- 响应式网格系统
- 流畅的动画过渡

## 🔑 API 配置

应用使用硅基流动的语音转文字 API：

- **端点**: `https://api.siliconflow.cn/v1/audio/transcriptions`
- **模型**: `FunAudioLLM/SenseVoiceSmall`
- **认证**: Bearer Token

## 📱 响应式支持

- 桌面端优化体验
- 平板设备适配
- 移动端友好界面
- 触摸交互优化

## ⚠️ 注意事项

- 请确保拥有有效的硅基流动 API Key
- 音频文件大小可能受到 API 限制
- 网络连接质量会影响转录速度

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request 来改进这个项目。

## 📄 许可证

本项目采用 MIT 许可证。
