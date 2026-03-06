# 快速入门指南更新

## 项目简介

Hi-Claw 是一个强大的 AI Agent 管理系统，可以帮助你：
- 协调和管理多个 Worker 智能体
- 分配和跟踪任务进度
- 运行多智能体协作项目
- 管理 Worker 的生命周期和技能配置

## 快速开始

### 1. 安装 HiClaw

```bash
# 克隆仓库
git clone https://github.com/Indulge-l/hi-claw.git

# 进入目录
cd hi-claw

# 运行安装脚本
./install.sh
```

### 2. 配置

编辑配置文件，设置你的 API 密钥和偏好选项。

### 3. 创建第一个 Worker

```bash
openclaw worker create --name my-worker --role coding
```

### 4. 分配任务

在 Matrix 房间中 @mention 你的 Worker 并分配任务。

## 更多资源

- 文档：https://docs.openclaw.ai
- 社区：https://discord.com/invite/clawd

## 常见问题

### Q: 如何配置 Worker 的技能？
A: 使用 `openclaw worker skills add` 命令添加技能。

### Q: 如何查看任务进度？
A: 在 Matrix 房间中询问 Manager 或查看任务目录的 `meta.json` 文件。

## 贡献指南

欢迎提交 Issue 和 Pull Request！
