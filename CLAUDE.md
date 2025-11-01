# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

AstroPager（星际寻呼机）是超脑 AI 线上黑客松 1.5 的智能硬件挑战项目，隶属于 **Alien Agent** 世界观生态。目标是打造一个与 Alien Agent 网页版联通的随身硬件设备，让地球联络员随时随地与噗噗星球的远征军（Pu、Paru、Peezy）保持星际通讯。

**项目周期**：2个月（8周）严格控制
**挑战等级**：铜牌（¥1,000）、银牌（¥3,000）、金牌（¥5,000）

## 技术栈

### 嵌入式硬件（硬件组）
- **平台**：ESP32-S3 微控制器
- **推荐开发板**：Waveshare ESP32-S3-Touch-LCD-3.5（用于原型开发和测试验证）
- **框架**：ESP-IDF (Espressif IoT Development Framework)
- **语言**：C/C++
- **核心组件**：
  - 显示：3.5" IPS 触摸屏（320×480）
  - 音频：ES8311 音频编解码芯片
  - 传感器：QMI8658 IMU + PCF85063 RTC
  - 扩展：物理按键、WS2812B LED、震动马达（外接）
  - 可选：摄像头（OV5640/OV2640，用于金牌挑战）
- **职责**：硬件电路设计、嵌入式固件开发、设备端用户交互

### 后端服务（软件组）
软件组可根据团队技能自主选择技术栈：

**选项 1: Python 后端**
- **语言**：Python 3.13.5
- **框架**：FastAPI 或 Flask
- **包管理**：uv（虚拟环境 + 依赖编译）
- **代码风格**：ruff + black，类型检查 mypy --strict
- **Admin Portal**：Flask-Admin 或 FastAPI-Admin

**选项 2: Next.js 全栈**
- **框架**：Next.js 15
- **语言**：TypeScript（严格模式）
- **API**：Next.js API Routes（后端接口）
- **UI**：React + Tailwind CSS（Admin Portal）
- **包管理**：npm/pnpm（遵从 package.json 的 packageManager 字段）
- **模块系统**：仅 ESM，禁止 CommonJS

**通用配置**
- **数据库**：PostgreSQL 或 SQLite
- **通信协议**：HTTP/HTTPS RESTful API，WebSocket 实时推送
- **数据格式**：JSON
- **认证**：简化的 Token 认证（避免与 Alien Agent 高耦合）

### 系统架构说明
- **用户交互**：仅通过硬件设备（屏幕、按键、语音）
- **后端服务**：简易后端服务，提供 API、存储用户信息、推送消息
- **无用户前端**：项目不包含用户使用的 Web/移动端界面
- **Admin Portal**：仅用于后台管理和测试，非用户界面

## 项目结构

```
AstroPager/
├── hardware/                 # 硬件组工作目录
│   ├── hardware_planning.md # 8周硬件开发计划和BOM清单
│   ├── README.md            # 硬件技术文档
│   ├── firmware/            # ESP32 嵌入式固件代码（待开发）
│   │   ├── main/           # 主程序
│   │   ├── components/     # 组件库
│   │   └── drivers/        # 硬件驱动
│   └── circuit/             # 电路设计文件（待开发）
├── software/                 # 软件组工作目录
│   ├── software_planning.md # 软件组路线图
│   └── [技术栈待定]         # 后端服务 + Admin Portal（待开发）
│       # 若选 Python:
│       #   backend/        # FastAPI/Flask 后端
│       #   admin/          # Flask-Admin/FastAPI-Admin
│       # 若选 Next.js:
│       #   app/            # Next.js App Router
│       #   api/            # API Routes
│       #   components/     # React 组件（Admin Portal）
├── id_design/               # 外观设计组工作目录
│   └── models/              # 3D 模型和外观设计文件
├── personal_workspace/      # 个人工作空间
└── reference/               # 参考文档
```

**当前状态**：项目处于规划阶段（第2周），尚无实际代码实现。软件组需在第 2 周末前确定技术栈。

**职责划分**：
- **硬件组**：ESP32 固件开发 + 电路设计，负责 `hardware/` 目录
- **软件组**：后端服务 + Admin Portal，负责 `software/` 目录（技术栈自主选择）
- **外观设计组**：3D 建模 + 外壳设计，负责 `id_design/` 目录

## 开发环境设置

### ESP32 嵌入式开发

#### 使用 Waveshare ESP32-S3-Touch-LCD-3.5 开发板

**官方资源**：
- Wiki 文档：https://www.waveshare.net/wiki/ESP32-S3-Touch-LCD-3.5
- 示例代码：https://github.com/waveshareteam/ESP32-S3-Touch-LCD-3.5
- 开发支持：Arduino IDE 或 ESP-IDF

**开发步骤**：
```bash
# 1. 初始化 ESP-IDF 环境（遵循全局配置要求）
get_idf

# 2. 克隆官方示例代码（可选，用于快速验证）
git clone https://github.com/waveshareteam/ESP32-S3-Touch-LCD-3.5.git

# 3. 设置目标芯片
idf.py set-target esp32s3

# 4. 配置开发板参数
idf.py menuconfig
# 配置项：
# - 分区表：选择 16MB Flash 分区
# - PSRAM：启用 Octal PSRAM (8MB)
# - USB：启用 USB CDC（用于调试和烧录）

# 5. 编译项目
idf.py build

# 6. 烧录固件（通过 USB）
idf.py -p /dev/ttyACM0 flash  # macOS 通常是 /dev/cu.usbmodem*

# 7. 监控串口输出
idf.py -p /dev/ttyACM0 monitor
```

**硬件连接**：
- **USB 连接**：使用 Type-C 线连接到电脑，用于烧录和调试
- **外接组件**（根据需要）：
  - 物理按键：连接到 GPIO（参考 Waveshare 引脚定义）
  - WS2812B LED：连接到可用 GPIO（需要 PWM 支持）
  - 震动马达：连接到 GPIO + 三极管驱动电路
  - 扬声器/麦克风：通过 ES8311 音频芯片连接

**开发建议**：
1. 先跑通官方示例代码，验证屏幕、触控、WiFi、音频功能
2. 基于示例代码修改，实现项目需求（消息显示、按键交互、语音输入）
3. 使用 LVGL 图形库优化 UI 界面（官方示例已集成）

### Python 后端开发（选项 1）
```bash
# 创建虚拟环境（遵循全局配置：Python 3.13.5 + uv）
uv venv

# 激活虚拟环境
source .venv/bin/activate

# 编译依赖（从 requirements.in）
uv pip compile -o requirements.txt requirements.in

# 同步安装
uv sync

# 运行后端服务（开发模式）
uvicorn app.main:app --reload

# 运行测试
pytest
```

### Next.js 全栈开发（选项 2）
```bash
# 安装依赖（包管理器遵从 package.json 的 packageManager 字段）
npm install  # 或 pnpm install

# 启动开发服务器（同时运行后端 API 和 Admin Portal）
npm run dev

# 构建生产版本
npm run build

# 启动生产服务器
npm start

# 运行测试
npm test
```

## 核心功能模块

### 1. 账号联通
- 与 Alien Agent 网页版 OAuth 2.0 认证
- 同步用户联络员身份和进度数据
- 跨平台学习记录和成就系统

### 2. 回信通知系统
- WebSocket 实时接收消息推送
- 多种通知方式：OLED 显示 + 蜂鸣器 + WS2812B LED（区分 Pu/Paru/Peezy 角色颜色） + 震动马达（银牌以上）

### 3. 紧急问题解决
- 接收紧急问题（英语知识、科普、文化）
- 支持语音输入（INMP441 + 离线语音识别如 PocketSphinx）和物理按键选择题
- 答案验证并同步到网页端

### 4. 离线学习包
- 本地 Flash 缓存 10-20 个高频问题
- 断网时仍可答题，恢复后增量同步

## 关键约束与设计原则

### 功耗目标
- **铜牌**：≥24小时（待机 + 轻度使用）
- **银/金牌**：≥72小时待机 + 8小时活跃使用
- **实现策略**：深度睡眠模式（<5mA），WiFi 轮询间隔 30 分钟，屏幕/语音按需启用

### 世界观沉浸感
- 所有功能需服务于 Alien Agent 叙事（例：低电量显示"噗噗星球能量告急！"）
- UI 设计风格：像素风星际终端 + 科幻音效
- LED 颜色映射：Pu=蓝、Paru=黄、Peezy=绿

### MVP 优先策略
- 第 4 周末必须完成硬件原型（WiFi + 屏幕 + 按键 + 基础通知）
- 先确保铜牌功能（账号联通 + 通知 + 基础答题），再扩展创新点
- 预留 2 周缓冲应对供应链延迟

### 数据同步机制
- 增量同步策略：仅传输变化数据（新消息 ID、答题结果）
- 错误处理：网络中断时本地存储，恢复后自动重传
- TLS 加密通信

## 代码风格与测试

### 通用约定
- 文件超过 500 行需先提出重构方案
- 命名语义化，避免魔法常量
- 提交信息遵循 Conventional Commits，关联 Linear Issue ID（格式：`feat(scope): description [HDH-123]`）

### 测试门槛
- **单元测试**：核心模块覆盖 ≥60%
- **集成测试**：端到端通信测试（获取消息 → 展示 → 状态回传）
- **性能测试**：通知延迟 <10 秒，高延迟网络（2000ms）数据一致性验证

## API 设计参考

### 硬件设备 API（规划中）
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

## 里程碑检查点

### 第 1-2 周：规划与底座
- 明确 MVP 范围与 PRD 草案
- 初始化工程脚手架与基础 CI（lint/test/build）
- 定义接口契约（OpenAPI/Protobuf）与数据模型

### 第 3-4 周：核心闭环
- 后端：完成核心 API（账号联通、消息列表、通知状态上报）
- 前端：完成核心页面（登录/设备绑定/消息展示）
- 硬件：可工作原型（WiFi + 屏幕 + 通知）

### 第 5-6 周：完善与优化
- 覆盖剩余 MVP 用例与边界条件
- 基础性能优化与关键路径压测

### 第 7-8 周：稳定与发布
- 完成 E2E 冒烟与回归测试，修复阻断问题
- 准备演示材料（1 分钟演示视频 + 技术文档 + 路演 PPT）

## 参考文档

- 挑战声明详情：[TASK.md](TASK.md)
- 硬件 8 周开发计划：[hardware/hardware_planning.md](hardware/hardware_planning.md)
- 软件组路线图：[software/software_planning.md](software/software_planning.md)
- 超脑黑客松设计文档：[reference/superbrain-1.5-design.md](reference/superbrain-1.5-design.md)
