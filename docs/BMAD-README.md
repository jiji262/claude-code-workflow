# BMAD-workflow 使用指南

> 从产品理念到代码实现的完整AI驱动敏捷开发工作流

## 🎯 什么是BMAD方法论？

BMAD (Business, Market, Architecture, Development) 是一个AI驱动的敏捷开发方法论，通过专业化代理团队实现从商业需求到技术实现的完整工作流程。

### 核心理念
- **智能体规划**: 专门代理协作创建详细、一致的PRD和架构文档
- **上下文工程开发**: 将详细计划转换为超详细的开发故事
- **角色专业化**: 每个代理专注特定领域，避免角色切换导致的质量下降

## 🏗️ BMAD代理体系

### 代理角色说明
- **PO (Product Owner)** - 产品负责人Sarah：需求分析、用户故事、验收标准
- **Analyst** - 业务分析师Mary：市场研究、竞争分析、商业案例
- **Architect** - 系统架构师Winston：技术架构、系统设计、技术选择
- **SM (Scrum Master)** - 敏捷教练：任务分解、冲刺规划、流程协调
- **Dev (Developer)** - 开发工程师：代码实现、技术文档
- **QA (Quality Assurance)** - 质量保证：测试策略、质量验证
- **UX Expert** - 用户体验专家：交互设计、可用性测试

## 🚀 快速开始

### 基本使用方法

#### 1. 完整BMAD工作流
```bash
# 一键执行完整开发流程
/bmad-workflow "实现企业级用户管理系统，支持RBAC权限控制和LDAP集成"

# 执行流程：PO → Architect → SM → Dev → QA
```

#### 2. 常用选项
```bash
# 跳过测试（PO → Architect → SM → Dev）
/bmad-workflow  "实现支付网关API" --skip-tests

# 直接从架构进入开发（跳过 SM 规划）
/bmad-workflow  "设计微服务电商平台" --direct-dev

# 跳过仓库扫描（不推荐）
/bmad-workflow  "用户界面优化" --skip-scan
```

#### 3. 直接开发与部分流程
```bash
# 技术焦点（架构后直接进入开发与测试）
/bmad-workflow  "API网关实现" --direct-dev

# 完整设计流程（需求→架构→规划→开发→测试）
/bmad-workflow  "系统重构规划"

# 仅业务相关分析 → 请使用下方“独立代理使用”中的 /bmad-po 与 /bmad-analyst
```

#### 4. 独立代理使用
```bash
# 产品需求分析
/bmad-po "企业CRM系统功能需求定义"

# 市场调研分析
/bmad-analyst "SaaS市场竞争格局和机会分析"

# 系统架构设计
/bmad-architect "高并发分布式系统架构设计"

# 主协调器（可转换为任意代理）
/bmad-orchestrator "协调多代理完成复杂项目"
```

## 📋 详细命令说明

### `/bmad-workflow ` - 完整工作流执行
**用法**: `/bmad-workflow  <项目描述> [选项]`

**选项**:
- `--skip-tests`: 跳过 QA 阶段
- `--direct-dev`: 跳过 SM 冲刺计划，架构后直接进入开发
- `--skip-scan`: 跳过初始仓库扫描（不推荐）

**示例**:
```bash
/bmad-workflow  "构建在线教育平台，支持直播、录播、作业系统"
/bmad-workflow  "API网关设计" --direct-dev
/bmad-workflow  "支付模块" --skip-tests
```

### `/bmad-po` - 产品负责人
**角色**: Sarah - 技术产品负责人 & 流程管家
**专长**: 需求分析、用户故事、验收标准、冲刺规划

**用法**: `/bmad-po <需求描述>`

**工作流程**:
1. 需求分解和功能点识别
2. 用户故事创建（As a... I want... So that...）
3. 验收标准定义和优先级排序
4. 利益相关者验证和签署

**示例**:
```bash
/bmad-po "设计企业级权限管理系统，支持多租户和细粒度权限控制"
/bmad-po "移动端电商APP功能需求分析"
```

### `/bmad-analyst` - 业务分析师
**角色**: Mary - 洞察分析师 & 战略合作伙伴
**专长**: 市场研究、竞争分析、商业案例开发、利益相关者分析

**用法**: `/bmad-analyst <分析主题>`

**工作流程**:
1. 市场格局和竞争对手分析
2. 商业案例开发和ROI分析
3. 利益相关者分析和需求收集
4. 项目简报和战略建议

**示例**:
```bash
/bmad-analyst "企业级认证市场分析，JWT vs OAuth2.0 vs SAML"
/bmad-analyst "云原生架构迁移的商业价值和风险评估"
```

### `/bmad-architect` - 系统架构师
**角色**: Winston - 全栈系统架构师 & 技术领导者
**专长**: 系统设计、技术选择、API设计、基础架构规划

**用法**: `/bmad-architect <系统设计需求>`

**工作流程**:
1. 系统需求和约束分析
2. 技术栈和架构模式选择
3. 组件设计和系统架构图
4. 实施策略和开发指导

**示例**:
```bash
/bmad-architect "微服务架构设计，支持事件驱动和最终一致性"
/bmad-architect "高可用API网关架构，支持限流、熔断、监控"
```

### `/bmad-orchestrator` - 主协调器
**角色**: BMAD主协调器
**专长**: 工作流协调、代理转换、多代理任务管理

**用法**: `/bmad-orchestrator [命令] [参数]`

**功能**:
- 动态转换为任意专门代理
- 协调复杂多代理工作流
- 管理代理间的上下文传递
- 提供工作流指导和建议


## 🎯 典型工作流示例

### 示例1: 企业级认证系统
```bash
# 完整BMAD流程
/bmad-workflow  "企业级JWT认证系统，支持RBAC权限控制、LDAP集成、审计日志、高可用部署"

# 预期输出：
# 1. PO: 详细用户故事和验收标准
# 2. Architect: 完整系统架构和技术选择
# 3. SM: 开发任务分解和冲刺计划
# 4. Dev: 生产就绪代码实现
# 5. QA: 测试策略与用例并执行（可选）
```

### 示例2: API网关开发
```bash
# 技术焦点流程（跳过SM，架构后直接进入开发）
/bmad-workflow  "高性能API网关，支持限流、熔断、监控、服务发现" --direct-dev

# 执行流程：
# 1. Architect: 系统架构设计
# 2. Dev: 代码实现
# 3. QA: 性能测试和质量验证
```

### 示例3: 产品市场分析
```bash
# 业务分析流程（使用独立代理）
/bmad-po "云原生数据库市场机会分析的产品需求假设与范围界定"
/bmad-analyst "云原生数据库市场机会分析"

# 执行流程：
# 1. PO: 产品需求定义
# 2. Analyst: 市场研究和竞争分析
```

## 📊 质量保证体系

### BMAD质量标准
- **需求完整性**: 90+ 分需求清晰度评分
- **商业对齐**: 明确的价值主张和市场定位
- **架构完善**: 全面的系统设计和技术选择
- **实现就绪**: 可执行的开发规格和质量标准

### 集成现有质量门控
- 保持90%技术质量阈值
- 增加商业价值验证维度
- 多代理交叉验证机制
- 自动化质量反馈循环


## 📚 进阶学习资源

- [BMAD-METHOD原理](https://github.com/bmadcode/BMAD-METHOD)
- [Claude Code文档](https://docs.anthropic.com/en/docs/claude-code)
- [敏捷开发最佳实践](https://agilemanifesto.org/)
