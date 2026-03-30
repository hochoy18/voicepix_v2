# 🎙️ VoicePix V2 - 创意语音合成工具

## ✨ 特性

- 🎭 **多音色选择** - 6种精选音色，支持中英文
- 🌊 **波形可视化** - 实时播放波形动画
- 📝 **快捷模板** - 一键填充常用文本
- 🎨 **主题切换** - 亮色/暗色模式
- ⏩️ **播放控制** - 播放/暂停/快进/快退
- ⬇️ **音频下载** - 支持 WAV 格式导出

## 🚀 快速开始

### 1. 安装依赖

```bash
cd voicepix_v2
npm install
```

### 2. 配置 API Key

复制 `.env.example` 为 `.env`，填入你的 MiniMax API Key：

```bash
cp .env.example .env
```

编辑 `.env`：
```
MINIMAX_API_KEY=your_api_key_here
```

### 3. 启动服务

```bash
npm start
```

访问 http://localhost:3000

## 🎨 界面预览

- 粉嫩可爱的渐变背景
- 卡通风格的按钮和卡片
- 平滑的动画过渡
- 响应式设计，适配移动端

## 📁 项目结构

```
voicepix_v2/
├── server.js          # Express 服务端
├── public/
│   └── index.html     # 前端页面（单文件）
├── .env.example       # 环境变量示例
└── package.json       # 项目配置
```

## 🎭 可用音色

| 音色ID | 名称 | 风格 |
|--------|------|------|
| English_CalmWoman | 温柔女声 | 柔和、亲切 |
| English_expressive_narrator | 叙述者 | 表达力强 |
| Chinese_Youth_Male | 活力男声 | 青春、活力 |
| Chinese_Cute_Girl | 可爱女生 | 甜美、可爱 |
| English_Storyteller | 讲故事 | 故事叙述 |
| Chinese_Reading | 朗读风 | 朗读、播报 |

## 🔧 API 接口

### POST /api/tts

生成语音

**请求体：**
```json
{
  "text": "要转换的文本",
  "voice": "English_CalmWoman",
  "speed": 1.0,
  "volume": 1.0
}
```

**响应：**
```json
{
  "data": {
    "audio": "hex_audio_data"
  }
}
```

## 📝 开发说明

前端纯原生实现，无框架依赖：
- CSS Variables 实现主题切换
- Web Audio API 播放音频
- Canvas 绘制波形图
- Fetch API 调用后端

## 🌐 技术栈

- **后端**：Node.js + Express
- **前端**：原生 HTML/CSS/JavaScript
- **TTS API**：MiniMax Speech 2.8 HD
- **音频处理**：Web Audio API