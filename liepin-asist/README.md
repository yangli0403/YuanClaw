# liepin-asist — 猎聘招聘助手 Agent

基于 OpenClaw 平台的猎聘自动招聘助手，通过飞书接收招聘需求，在猎聘企业版上自动完成人才搜索、筛选和沟通操作。

## 功能特性

- **飞书指令驱动**：通过飞书发送自然语言或结构化招聘需求即可触发
- **职位名称校验**：自动校验用户指定的职位是否在当前账号中已发布
- **智能搜索筛选**：自动填写搜索关键词、设置地区/年限/学历等筛选条件
- **目标公司优先**：支持指定目标公司列表（如理想汽车、小米科技等），优先沟通匹配候选人
- **自动沟通**：自动执行"立即沟通→继续沟通→索要简历"的完整沟通流程
- **安全防护**：内置随机延迟、频率限制、验证码告警、工作时间限制等安全机制
- **结果汇报**：操作完成后通过飞书发送详细的执行摘要

## 文件结构

```
liepin-asist/
├── AGENTS.md                          # Agent 全局配置（Standing Orders 安全规则）
├── README.md                          # 本文件
└── skills/
    └── liepin-recruiter/
        └── SKILL.md                   # 猎聘自动寻访技能（核心业务逻辑）
```

## 安装部署

### 前置条件

1. OpenClaw v2026.3.13+ 已安装在无影云电脑上
2. Chrome 浏览器已安装且为当前稳定版
3. 飞书消息通道已打通

### 安装步骤

```bash
# 1. 复制 Agent 全局配置到 OpenClaw workspace
cp AGENTS.md ~/.openclaw/workspace/AGENTS.md

# 2. 创建 Skill 目录并复制技能文件
mkdir -p ~/.openclaw/workspace/skills/liepin-recruiter
cp skills/liepin-recruiter/SKILL.md ~/.openclaw/workspace/skills/liepin-recruiter/

# 3. 配置浏览器接管模式
openclaw config
# 选择 Tools -> Browser -> Driver -> existing-session

# 4. 验证浏览器连接
openclaw browser --browser-profile user status
```

### 使用前准备

1. 在 Chrome 中登录猎聘企业版（lpt.liepin.com）
2. 打开"搜索人才"页面
3. 确认 Chrome 远程调试已开启（chrome://inspect/#devices）

## 使用示例

在飞书中向招聘助手发送消息：

**结构化格式**：
```
职位：LLM算法工程师(RAG方向)
工作年限：5年以上
地点：上海
关键词：RAG, 向量数据库, LangChain
目标公司：理想汽车, 小米科技, 蔚来汽车
沟通数量：10人
```

**自然语言格式**：
```
帮我找5个上海的LLM算法工程师(RAG方向)，5年以上经验，熟悉RAG和向量数据库，优先来自理想汽车或小米科技的候选人。
```

## 当前账号已发布职位

| 职位名称 | 地点 | 经验要求 | 学历要求 |
|---------|------|---------|---------|
| 高级NLU算法工程师 | 上海-浦东新区 | 3年以上 | 硕士及以上 |
| LLM算法工程师(模型部署/推理优化) | 上海-浦东新区 | 3年以上 | 本科及以上 |
| LLM算法工程师(RAG方向) | 上海-浦东新区 | 5年以上 | 硕士及以上 |
| LLM算法工程师 | 上海-浦东新区 | 5年以上 | 硕士及以上 |

## 安全规则

详见 [AGENTS.md](./AGENTS.md) 中的 Standing Orders，主要包括：

- 操作间随机延迟（2-5秒）
- 沟通间随机延迟（3-8秒）
- 单小时沟通上限 30 人
- 仅在工作日 9:00-18:00 执行
- 验证码自动告警并暂停
- 禁止修改账号设置和付费操作

## 版本历史

| 版本 | 日期 | 变更说明 |
|------|------|---------|
| v1.0 | 2026-04-07 | 初始版本，包含完整的搜索、筛选、沟通和汇报功能 |
