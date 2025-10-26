# AstroPager 软件设计

## 概述

AstroPager 软件模块负责实现星际寻呼机的核心软件功能，包括与 Alien Agent 网页版的通信、用户界面、数据处理、语音识别等关键功能。

## 技术栈

### 嵌入式开发
- **框架**: ESP-IDF (Espressif IoT Development Framework)
- **语言**: C/C++
- **平台**: ESP32-S3 微控制器

### 后端服务
- **语言**: Python 3.13
- **框架**: FastAPI / Flask
- **数据库**: PostgreSQL / SQLite
- **包管理**: uv

### 前端界面
- **框架**: Next.js (最新稳定版)
- **语言**: TypeScript
- **样式**: Tailwind CSS

### 通信协议
- **HTTP/HTTPS**: RESTful API
- **WebSocket**: 实时通信
- **JSON**: 数据交换格式

## 系统架构

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   AstroPager    │    │   Backend API   │    │  Alien Agent    │
│   Hardware      │◄──►│   Service       │◄──►│   Web Platform  │
│   (ESP32-S3)    │    │   (Python)      │    │   (Next.js)     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
    ┌────▼────┐              ┌───▼───┐               ┌────▼────┐
    │ 本地存储 │              │ 数据库 │               │ 用户界面 │
    │ (Flash) │              │(PostgreSQL)│           │ (Web UI) │
    └─────────┘              └────────┘               └─────────┘
```

## 核心功能模块

### 1. 通信模块 (Communication)
- **功能**: 与 Alien Agent 平台的数据同步
- **协议**: HTTP/HTTPS, WebSocket
- **特性**: 
  - 账号认证和同步
  - 消息推送接收
  - 离线数据缓存
  - 断线重连机制

### 2. 用户界面模块 (UI)
- **功能**: 硬件设备的人机交互界面
- **组件**:
  - 主屏幕显示
  - 菜单导航
  - 消息列表
  - 设置界面
- **特性**:
  - 响应式设计
  - 动画效果
  - 多语言支持

### 3. 语音处理模块 (Voice)
- **功能**: 语音输入和音频输出
- **组件**:
  - 语音识别 (ASR)
  - 语音合成 (TTS)
  - 音频编解码
- **特性**:
  - 实时语音处理
  - 噪声抑制
  - 多语言支持

### 4. 通知系统模块 (Notification)
- **功能**: 多种方式的消息通知
- **方式**:
  - 屏幕显示
  - 声音提醒
  - LED 指示灯
  - 震动反馈
- **特性**:
  - 优先级管理
  - 自定义提醒
  - 勿扰模式

### 5. 学习系统模块 (Learning)
- **功能**: 紧急问题解答和学习任务
- **组件**:
  - 问题接收
  - 答案验证
  - 进度同步
  - 成就系统
- **特性**:
  - 离线缓存
  - 智能推荐
  - 个性化学习

## 开发环境

### 嵌入式开发环境
```bash
# 安装 ESP-IDF
get_idf

# 配置开发环境
idf.py set-target esp32s3

# 安装依赖
pip install -r requirements.txt
```

### 后端开发环境
```bash
# 创建虚拟环境
uv venv

# 激活虚拟环境
source .venv/bin/activate

# 安装依赖
uv pip install -r requirements.in
uv pip compile requirements.in
uv pip sync requirements.txt
```

### 前端开发环境
```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

## 项目结构

```
software/
├── README.md              # 本文档
├── embedded/              # 嵌入式代码
│   ├── src/              # ESP32 源代码
│   ├── components/       # 组件库
│   ├── drivers/          # 硬件驱动
│   └── CMakeLists.txt    # 构建配置
├── backend/              # 后端服务
│   ├── app/              # 应用代码
│   ├── models/           # 数据模型
│   ├── api/              # API 接口
│   ├── services/         # 业务逻辑
│   └── requirements.in   # 依赖管理
├── frontend/             # 前端界面
│   ├── src/              # 源代码
│   ├── components/       # React 组件
│   ├── pages/            # 页面
│   └── styles/           # 样式文件
├── shared/               # 共享代码
│   ├── protocols/        # 通信协议
│   ├── types/            # 类型定义
│   └── utils/            # 工具函数
└── docs/                 # 技术文档
    ├── api/              # API 文档
    ├── architecture/     # 架构设计
    └── deployment/       # 部署指南
```

## API 设计

### 硬件设备 API
```http
# 设备注册
POST /api/devices/register
{
  "device_id": "string",
  "user_token": "string",
  "device_info": {...}
}

# 消息同步
GET /api/messages/sync?device_id={id}&last_sync={timestamp}

# 发送回复
POST /api/messages/reply
{
  "device_id": "string",
  "message_id": "string",
  "content": "string",
  "type": "text|voice"
}
```

### WebSocket 连接
```javascript
// 实时消息推送
ws://api.astropager.com/ws/device/{device_id}
{
  "type": "message",
  "data": {
    "id": "string",
    "sender": "Pu|Paru|Peezy",
    "content": "string",
    "timestamp": "ISO8601"
  }
}
```

## 数据流设计

### 消息处理流程
```
1. Alien Agent 发送消息
   ↓
2. Backend 接收并存储
   ↓
3. WebSocket 推送到设备
   ↓
4. 设备显示通知
   ↓
5. 用户查看并回复
   ↓
6. 设备发送回复到 Backend
   ↓
7. Backend 同步到 Alien Agent
```

## 测试策略

### 单元测试
- 各模块功能测试
- API 接口测试
- 数据处理测试

### 集成测试
- 端到端通信测试
- 多设备并发测试
- 异常情况处理测试

### 性能测试
- 响应时间测试
- 内存使用测试
- 电池续航测试

## 部署方案

### 开发环境
- 本地开发服务器
- 模拟硬件设备
- 测试数据库

### 生产环境
- 云服务器部署
- 负载均衡
- 数据库集群
- CDN 加速

## 挑战目标

### 铜牌目标
- 基础通信功能
- 简单用户界面
- 消息推送接收
- 基础回复功能

### 银牌目标
- 完整语音功能
- 流畅用户交互
- 数据同步稳定
- 多种通知方式

### 金牌目标
- 创新交互设计
- 智能学习系统
- 高性能表现
- 商业化就绪

## 贡献指南

1. 遵循代码规范
2. 编写完整测试
3. 更新相关文档
4. 代码审查通过

## 联系方式

- 软件负责人：[张绍卿，邓子翔]
- 技术支持：[郝德宏](personal_workspace/dehonghao/dehonghao.md)
