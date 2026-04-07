# YuanClaw

基于 [OpenClaw](https://github.com/openclaw/openclaw) 平台的 Agent 集合仓库。

本仓库用于存放各种自定义的 OpenClaw Agent 配置、Skill 技能文件和相关资源，实现不同场景下的 AI 自动化能力。

## 仓库结构

```
YuanClaw/
├── README.md                          # 本文件
├── liepin-asist/                      # 猎聘招聘助手 Agent
│   ├── AGENTS.md                      # Agent 全局配置（Standing Orders）
│   ├── README.md                      # Agent 说明文档
│   └── skills/
│       └── liepin-recruiter/          # 猎聘自动寻访技能
│           └── SKILL.md               # 技能指令文件
└── ...                                # 未来更多 Agent
```

## 已有 Agent

| Agent 名称 | 说明 | 状态 |
|-----------|------|------|
| [liepin-asist](./liepin-asist/) | 猎聘招聘助手，自动搜索人才、筛选候选人、发送沟通请求 | v1.0 |

## 使用方式

1. 将对应 Agent 目录下的文件复制到 OpenClaw workspace 中：
   ```bash
   # 复制 Agent 全局配置
   cp liepin-asist/AGENTS.md ~/.openclaw/workspace/AGENTS.md
   
   # 复制 Skill 文件
   cp -r liepin-asist/skills/liepin-recruiter ~/.openclaw/workspace/skills/
   ```

2. 确保 OpenClaw 环境已正确配置（浏览器接管、飞书通道等）

3. 通过飞书向 Agent 发送任务指令即可触发

## 环境要求

- OpenClaw v2026.3.13 或更新版本
- Chrome 浏览器（当前稳定版）
- 飞书消息通道已打通
- 阿里无影云电脑（Linux）或其他 Linux 环境

## 许可证

MIT License
