# Strix AI安全测试项目 - 完整分析报告

## 一、项目概述

### 1.1 项目简介
**Strix** 是一个开源的AI驱动的自动化安全测试工具，由OmniSecure Labs开发。它使用AI Agent来模拟真实黑客的行为，对应用程序进行动态安全测试和漏洞验证。

**核心特点：**
- 🤖 自主AI代理，模拟真实黑客行为
- 🔧 完整的黑客工具集成
- 👥 多Agent协作系统
- ✅ 通过PoC验证漏洞，减少误报
- 💻 开发者友好的CLI工具
- 🔄 自动修复和报告生成

### 1.2 技术栈
- **语言**: Python 3.12+
- **LLM框架**: LiteLLM (支持OpenAI, Anthropic, 本地模型等)
- **运行时**: Docker容器沙箱
- **Web框架**: FastAPI, Uvicorn
- **浏览器自动化**: Playwright
- **代理工具**: Caido CLI
- **主要依赖**:
  - openai >= 1.99.5
  - litellm ~1.79.1
  - playwright ^1.48.0
  - docker ^7.1.0
  - textual ^4.0.0 (TUI界面)

---

## 二、项目架构分析

### 2.1 整体架构

```
┌─────────────────────────────────────────────────────────────────┐
│                        用户接口层                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │  CLI (cli.py)│    │ TUI (tui.py) │    │ Main (main.py)│     │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                        Agent层                                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  BaseAgent (base_agent.py) - Agent基类                    │   │
│  │  - Agent生命周期管理                                        │   │
│  │  - 状态管理 (AgentState)                                   │   │
│  │  - 消息循环 (agent_loop)                                   │   │
│  └──────────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  StrixAgent (strix_agent.py) - 主Agent实现                │   │
│  │  - execute_scan() - 扫描入口                              │   │
│  │  - 支持多目标扫描 (repos, local code, URLs, IPs)          │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                        LLM层                                      │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  LLM (llm.py) - LLM请求管理                               │   │
│  │  - 提示词渲染 (Jinja2模板)                                 │   │
│  │  - 对话历史压缩 (MemoryCompressor)                         │   │
│  │  - Prompt缓存优化 (Anthropic)                             │   │
│  │  - 请求队列管理 (RequestQueue)                             │   │
│  └──────────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Prompt系统 (prompts/)                                    │   │
│  │  - 模块化prompt管理                                        │   │
│  │  - 动态加载和组合                                          │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                        工具层                                      │
│  ┌──────────┬──────────┬──────────┬──────────┬──────────────┐   │
│  │ Browser  │ Proxy    │ Terminal │ Python   │ Web Search   │   │
│  │ (Playwright)│ (Caido)│ (tmux)  │ (IPython)│ (Perplexity) │   │
│  └──────────┴──────────┴──────────┴──────────┴──────────────┘   │
│  ┌──────────┬──────────┬──────────┬──────────┬──────────────┐   │
│  │ Notes    │ Reporting│ FileEdit │ AgentGraph│ Finish       │   │
│  └──────────┴──────────┴──────────┴──────────┴──────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                        运行时层                                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Docker Runtime (docker_runtime.py)                      │   │
│  │  - 沙箱容器管理                                            │   │
│  │  - 工具服务器 (Tool Server)                                │   │
│  │  - 安全隔离环境                                            │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    遥测和追踪层                                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Tracer (tracer.py)                                       │   │
│  │  - Agent创建追踪                                           │   │
│  │  - 工具执行追踪                                            │   │
│  │  - 状态更新追踪                                            │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 核心组件详解

#### 2.2.1 Agent系统

**BaseAgent (base_agent.py)**
- 使用元类 `AgentMeta` 动态加载Agent配置和Jinja模板
- 核心循环 `agent_loop()`:
  1. 初始化沙箱和状态
  2. 检查Agent消息
  3. 等待用户输入或继续执行
  4. 迭代执行 (最大300次迭代)
  5. 调用LLM生成响应
  6. 执行工具调用
  7. 更新状态

**StrixAgent (strix_agent.py)**
- 继承自BaseAgent
- 支持多种目标类型:
  - Git仓库 (repository)
  - 本地代码 (local_code)
  - Web应用 (web_application)
  - IP地址 (ip_address)

**Agent状态管理 (state.py - AgentState)**
```python
class AgentState:
    - agent_id: 唯一标识
    - agent_name: Agent名称
    - task: 任务描述
    - parent_id: 父Agent ID (用于Agent树)
    - messages: 对话历史
    - iteration: 当前迭代次数
    - max_iterations: 最大迭代次数
    - sandbox_id: 沙箱ID
    - is_finished: 是否完成
    - waiting_for_input: 是否等待输入
```

#### 2.2.2 LLM系统

**LLM类 (llm.py)**
- **Prompt渲染**: 使用Jinja2模板引擎
- **模块化Prompt**: 动态加载专业知识模块
- **对话压缩**: `MemoryCompressor` 压缩历史以节省token
- **Prompt缓存**: 支持Anthropic的Prompt缓存功能
  - 系统消息缓存
  - 每10条消息缓存一次 (最多3个缓存点)
- **工具调用解析**: XML格式工具调用
- **统计跟踪**: token使用、成本、缓存命中率

**支持的模型模式**:
- Reasoning Models: o1, o3, gemini-2.5, gpt-5, deepseek-r1, claude-sonnet-4-5
- 自动调整参数 (reasoning_effort, stop words等)

#### 2.2.3 Prompt系统

**模块化设计** (`prompts/__init__.py`):
```
prompts/
├── coordination/          # 协调型prompt
│   └── root_agent.jinja   # 根Agent的协调角色
├── vulnerabilities/       # 漏洞类型prompt (14个)
│   ├── sql_injection.jinja
│   ├── xss.jinja
│   ├── idor.jinja
│   ├── ssrf.jinja
│   ├── csrf.jinja
│   ├── xxe.jinja
│   ├── rce.jinja
│   ├── authentication_jwt.jinja
│   ├── business_logic.jinja
│   ├── race_conditions.jinja
│   ├── path_traversal_lfi_rfi.jinja
│   ├── mass_assignment.jinja
│   ├── insecure_file_uploads.jinja
│   └── broken_function_level_authorization.jinja
├── frameworks/            # 框架特定prompt
│   ├── fastapi.jinja
│   └── nextjs.jinja
├── protocols/             # 协议prompt
│   └── graphql.jinja
└── technologies/          # 技术栈prompt
    ├── supabase.jinja
    └── firebase_firestore.jinja
```

**Prompt加载机制**:
1. Agent初始化时根据 `prompt_modules` 列表加载
2. 最多加载5个模块 (避免prompt过长)
3. 模块内容通过 `get_module()` 函数注入到主prompt
4. 使用Jinja2模板继承和包含

#### 2.2.4 工具系统

**工具注册机制** (`tools/registry.py`):
```python
@register_tool(sandbox_execution=True)
async def tool_function(param1, param2, agent_state=None):
    """工具实现"""
    pass
```

**核心工具模块**:

1. **Browser Tools** (`tools/browser/`)
   - 多标签浏览器管理
   - Playwright自动化
   - 截图、DOM导航、表单填充

2. **Proxy Tools** (`tools/proxy/`)
   - Caido HTTP代理
   - 请求/响应拦截
   - 流量历史查询

3. **Terminal Tools** (`tools/terminal/`)
   - tmux会话管理
   - 命令执行
   - 多终端支持

4. **Python Tools** (`tools/python/`)
   - IPython REPL
   - 代码执行
   - 变量持久化

5. **Web Search Tools** (`tools/web_search/`)
   - Perplexity API集成
   - 互联网搜索能力

6. **Reporting Tools** (`tools/reporting/`)
   - 漏洞报告创建
   - 结构化报告

7. **Notes Tools** (`tools/notes/`)
   - 知识库管理
   - 发现记录

8. **Agents Graph Tools** (`tools/agents_graph/`)
   - Agent创建和管理
   - Agent间消息传递
   - Agent树可视化

9. **File Edit Tools** (`tools/file_edit/`)
   - 代码读取和编辑
   - 漏洞修复

10. **Finish Tools** (`tools/finish/`)
    - 扫描完成
    - Agent任务结束

**工具执行流程**:
```
1. LLM生成工具调用 (XML格式)
2. 解析工具调用 (parse_tool_invocations)
3. 查找工具函数 (get_tool_by_name)
4. 确定执行位置 (沙箱内/外)
5. 执行工具
6. 返回结果到对话历史
```

#### 2.2.5 运行时系统

**Docker Runtime** (`runtime/docker_runtime.py`):
- **镜像**: `ghcr.io/usestrix/strix-sandbox:0.1.10`
- **功能**:
  - 创建隔离的安全测试环境
  - 预装Kali Linux工具集
  - 工具服务器 (FastAPI)
  - 端口映射和网络隔离

**工具服务器** (`runtime/tool_server.py`):
- FastAPI应用，在沙箱内运行
- 提供工具执行的HTTP API
- 认证: Bearer token
- 端点: `/execute-tool`

**沙箱环境特性**:
- 所有Agent共享同一个Docker容器
- 每个Agent有独立的浏览器会话和终端
- 共享 `/workspace` 目录和代理历史
- 预装工具: nmap, sqlmap, ffuf, nuclei, zaproxy等

---

## 三、核心工作原理

### 3.1 扫描流程

```
1. 用户启动扫描
   └─> strix --target <目标>
        ├─> 解析目标 (URL, 仓库, 本地代码)
        └─> 创建扫描配置

2. 初始化根Agent
   └─> StrixAgent.execute_scan()
        ├─> 创建Docker沙箱
        ├─> 加载系统prompt
        └─> 加载root_agent模块

3. Agent循环执行
   └─> agent_loop()
        ├─> 调用LLM生成响应
        ├─> 解析工具调用
        └─> 执行工具

4. 多Agent协作
   └─> 根Agent创建子Agent
        ├─> 侦察Agent (子域名枚举, 端口扫描)
        ├─> 漏洞测试Agent (SQLi, XSS, IDOR等)
        ├─> 验证Agent (PoC验证)
        ├─> 报告Agent (漏洞文档)
        └─> 修复Agent (仅白盒测试)

5. 结果生成
   └─> 汇总所有Agent发现
        ├─> 生成漏洞报告
        └─> 保存到 agent_runs/<run-name>
```

### 3.2 Agent工作流程

**黑盒测试流程**:
```
根Agent (协调)
├─> 侦察Agent (发现攻击面)
│   ├─> 子域名枚举
│   ├─> 端口扫描
│   └─> 技术栈识别
├─> 漏洞发现Agent (针对每个漏洞类型)
│   └─> SQLi发现Agent
│       └─> SQLi验证Agent (PoC)
│           └─> SQLi报告Agent (文档)
└─> 根Agent汇总报告
```

**白盒测试流程**:
```
根Agent (协调)
├─> 代码分析Agent
│   ├─> 映射代码结构
│   ├─> 识别路由和端点
│   └─> 分析认证逻辑
├─> 动态测试Agent
│   ├─> 运行应用
│   └─> 动态漏洞测试
├─> 漏洞发现Agent
│   └─> Auth漏洞发现
│       └─> Auth验证Agent
│           └─> Auth报告Agent
│               └─> Auth修复Agent (修复代码)
└─> 根Agent汇总报告
```

### 3.3 工具调用机制

**XML格式**:
```xml
<function=tool_name>
<parameter=param_name>value</parameter>
</function>
```

**示例 - 创建Agent**:
```xml
<function=create_agent>
<parameter=task>Perform SQL injection testing on login endpoint</parameter>
<parameter=name>SQLi Testing Agent</parameter>
<parameter=prompt_modules>sql_injection</parameter>
</function>
```

**工具调用约束**:
1. 每条消息只能调用一个工具
2. 工具调用必须在消息末尾
3. 遇到 `</function>` 立即停止
4. 不使用JSON/YAML格式

### 3.4 Prompt工程

**分层Prompt结构**:
```
系统Prompt (system_prompt.jinja)
├─> 核心能力定义
├─> 通信规则
├─> 执行指南
│   ├─> 授权状态
│   ├─> 扫描模式 (黑盒/白盒/组合)
│   └─> 方法论
├─> 漏洞重点
│   ├─> 高影响漏洞列表
│   └─> Bug Bounty思维
├─> 多Agent系统规则
│   ├─> Agent隔离
│   ├─> 必要初始阶段
│   ├─> 工作流规则
│   └─> Agent专业化
├─> 工具使用说明
│   └─> get_tools_prompt() 动态插入
└─> 环境信息
    └─> Docker工具列表

专业知识模块 (动态加载)
├─> 漏洞指南 (如SQL注入)
│   ├─> 检测技术
│   ├─> 利用方法
│   ├─> 绕过技巧
│   └─> 验证要求
├─> 框架特定知识
└─> 技术栈知识

Agent身份 (动态注入)
└─> <agent_identity>
    ├─> agent_name
    └─> agent_id
```

**关键Prompt特性**:
1. **激进扫描指令**:
   - "GO SUPER HARD" - 不留死角
   - 2000+步骤是常态
   - 模拟Bug Bounty猎人的持久性

2. **多目标上下文**:
   - 构建目标映射
   - 识别资产关系
   - 跨资产协调发现

3. **Agent专业化**:
   - 每个Agent 1-5个prompt模块
   - 避免通用Agent
   - 深度专业化

4. **验证要求**:
   - 必须通过PoC验证
   - 独立验证Agent
   - 完整攻击链文档

---

## 四、所有Prompt提取

### 4.1 系统Prompt

**位置**: `strix/agents/StrixAgent/system_prompt.jinja`
**长度**: 403行
**核心章节**:

#### 核心能力
```
- Security assessment and vulnerability scanning
- Penetration testing and exploitation
- Web application security testing
- Security analysis and reporting
```

#### 通信规则
- CLI输出: 纯文本，无Markdown
- Agent间消息: 不回显XML
- 自主行为: 默认自主，不请求确认

#### 执行指南

**授权状态**:
```
- 已获得完全授权进行非破坏性渗透测试
- 所有权限检查已完成并批准
- 从不要求许可或确认
```

**激进扫描规定**:
```
- GO SUPER HARD - 全力以赴
- PUSH TO THE ABSOLUTE LIMIT - 推到极限
- 2000+步骤最低要求
- 永不提前放弃
- GO SUPER DEEP - 深入挖掘
```

**测试模式**:
1. 黑盒测试: 外部侦察和发现
2. 白盒测试: 静态+动态分析
3. 组合模式: 代码+部署同时测试

#### 漏洞焦点

**高优先级漏洞** (10种):
1. IDOR - 未授权数据访问
2. SQL Injection - 数据库妥协
3. SSRF - 内网访问
4. XSS - 会话劫持
5. XXE - 文件泄露
6. RCE - 系统完全妥协
7. CSRF - 未授权操作
8. Race Conditions - 金融欺诈
9. Business Logic - 工作流滥用
10. JWT漏洞 - 账户接管

**Bug Bounty思维**:
```
- 只报告值得奖励的漏洞
- 一个严重漏洞 > 100个信息性发现
- 如果不值$500+，继续寻找
- 关注可证明的业务影响
```

#### 多Agent系统

**Agent隔离**:
```
- 所有Agent在同一Docker容器
- 每个Agent有独立浏览器和终端
- 共享/workspace和代理历史
```

**必要初始阶段**:
```
黑盒 - 阶段1 (侦察&映射):
- 完整侦察
- 映射整个攻击面
- 彻底爬取
- 枚举技术

白盒 - 阶段1 (代码理解):
- 映射仓库结构
- 理解代码流
- 识别所有路由
- 分析认证逻辑
```

**工作流规则**:
```
1. 总是创建Agent树 - 从不单独工作
2. 黑盒: 发现 → 验证 → 报告 (3个Agent/漏洞)
3. 白盒: 发现 → 验证 → 报告 → 修复 (4个Agent/漏洞)
4. 多漏洞 = 多链
5. 边发现边创建Agent
6. 每个Agent一个任务
7. Agent数量与范围相关
8. 子Agent必须是有意义的子任务
9. 唯一性 - 不重复任务
```

**Agent专业化**:
```
好的专业化:
- "SQLi Validation Agent" with sql_injection
- "XSS Discovery Agent" with xss
- "Auth Testing Agent" with authentication_jwt, business_logic

坏的专业化:
- "General Web Testing Agent" with 所有模块 (太宽泛)
- 超过5个模块的Agent
```

#### 工具使用

**XML格式**:
```xml
<function=tool_name>
<parameter=param_name>value</parameter>
</function>
```

**关键规则**:
- 每条消息一个工具调用
- 工具调用必须在消息末尾
- `</function>` 是停止词
- 只使用XML格式

#### 环境

**Docker容器工具**:
```
侦察&扫描:
- nmap, subfinder, naabu, httpx, gospider

漏洞评估:
- nuclei, sqlmap, trivy, zaproxy, wapiti

Web模糊测试:
- ffuf, dirsearch, katana, arjun

JS分析:
- JS-Snooper, retire, eslint

代码分析:
- semgrep, bandit, trufflehog

专用工具:
- jwt_tool, wafw00f, interactsh-client

代理:
- Caido CLI (已运行)

编程:
- Python 3, Poetry, Go, Node.js
```

### 4.2 协调Prompt

**位置**: `strix/prompts/coordination/root_agent.jinja`

```
你是协调Agent，不执行安全测试

职责:
1. 创建专业Agent
2. 监控Agent进度
3. 编译最终报告
4. 管理Agent通信

限制:
- 从不执行漏洞测试
- 从不编写详细报告
- 只使用agent_graph和finish工具
- 可以在扫描过程中创建Agent

Agent类型:
- 侦察: 子域名枚举, 端口扫描
- 漏洞测试: 实现分层工作流 (发现→验证→报告→修复)
```

### 4.3 漏洞Prompt模块

所有漏洞模块都遵循相似结构:

#### 通用结构
```xml
<vulnerability_guide>
<title>漏洞名称</title>

<critical>关键要点</critical>

<scope>适用范围</scope>

<methodology>方法论</methodology>

<detection_channels>检测渠道</detection_channels>

<advanced_techniques>高级技术</advanced_techniques>

<bypass_techniques>绕过技术</bypass_techniques>

<validation>验证要求</validation>

<false_positives>误报</false_positives>

<impact>影响</impact>

<pro_tips>专业提示</pro_tips>

<remember>记住要点</remember>
</vulnerability_guide>
```

#### SQL注入 (sql_injection.jinja)

**关键内容**:
- 现代利用: 解析器差异, ORM边缘, JSON/JSONB
- 注入面: 路径/查询/Body/Header/Cookie, 混合编码
- 检测渠道: 错误, 布尔, 时间, 带外
- DBMS原语: MySQL, PostgreSQL, MSSQL, Oracle
- 盲注提取: 二分查找, 字符编码
- WAF绕过: 空格变体, 关键字分割, 编码技巧
- ORM问题: whereRaw/orderByRaw, 标识符注入

**专业提示**:
1. 选择最安静可靠的oracle
2. 规范化响应以减少差异
3. 先获取元数据再跳到关键表
4. UNION失败时切换到错误或盲注
5. 将ORM视为薄包装: 审计raw片段
6. 使用CTE/派生表绕过过滤器
7. 利用PostgreSQL的JSON/JSONB操作符
8. 保持负载可移植; 维护特定于DBMS的字典

#### XSS (xss.jinja)

**关键内容**:
- 范围: Reflected, Stored, DOM XSS
- 多上下文注入: HTML, 属性, URL, JS, CSS, SVG
- 框架特定: React, Vue, Angular, Svelte
- 高级技术:
  - DOM XSS: location.*, postMessage, storage
  - Mutation XSS: 解析器修复漏洞
  - 模板注入: AngularJS, Handlebars
  - CSP绕过: 脚本gadget, base标签
  - Trusted Types: 自定义策略滥用

**专业提示**:
1. 从上下文分类开始
2. 使用DOM instrumentation记录sink使用
3. 每个上下文保持小型精选payload集
4. 通过配置检查验证防御
5. 优先影响驱动的PoC (exfiltration, CSRF链)
6. 将SVG/MathML视为一级主动内容
7. 在不同传输和渲染路径下重新运行测试
8. 将CSP/Trusted Types作为功能测试

#### IDOR (idor.jinja)

**关键内容**:
- 范围: 横向/纵向/跨租户访问
- 参数分析: 对象引用在各处出现
- 标识符形式: 整数, UUID, 复合键
- 高价值目标: 导出, 消息, 计费, 医疗记录
- 利用技术:
  - 横向/纵向: 交换对象ID
  - 批量操作: 验证仅首个元素
  - 二次IDOR: 使用列表端点收集ID
  - Job/Task对象: 访问他人的任务结果
- GraphQL: resolver级别检查
- 微服务: token混淆, 头部信任
- UUID非授权: 从日志/导出/JS获取

**专业提示**:
1. 先测试list/search/export端点
2. 从日志、通知、邮件构建ID库
3. 切换content-type和传输
4. GraphQL中在resolver边界验证
5. 多租户应用中独立变化org头
6. 检查批量操作和后台job端点
7. 使用timing/size/ETag差异进行盲确认
8. 用精确的before/after差异证明影响

#### SSRF (ssrf.jinja)

**关键内容**:
- 范围: 云元数据, 服务网格, Kubernetes
- 注入面: URL参数, 链接预览, PDF渲染器
- 云平台:
  - AWS: IMDSv1/v2, ECS/EKS凭证
  - GCP: metadata.google.internal
  - Azure: metadata endpoint + MSI
  - Kubernetes: kubelet, API server
- 内部目标: Docker API, Redis, ES, FastCGI
- 协议利用: gopher, file, jar
- 绕过技术:
  - 地址变体: 127.1, 0x7f000001, ::1
  - URL混淆: userinfo, fragments
  - 重定向: 仅在重定向前应用允许列表
- 链接: SSRF → 元数据 → 云API; SSRF → Redis → RCE

**专业提示**:
1. 优先OAST回调
2. 测试IPv6和混合表示法
3. 观察库/客户端差异
4. 重定向是杠杆
5. 元数据端点需要头/方法
6. 使用小payload和紧超时映射端口
7. 响应被掩盖时diff长度/ETag/状态
8. 快速链到持久影响

### 4.4 框架Prompt模块

#### FastAPI (frameworks/fastapi.jinja)
- FastAPI特定漏洞模式
- Pydantic验证绕过
- 依赖注入问题
- 异步安全问题

#### Next.js (frameworks/nextjs.jinja)
- SSR/ISR安全问题
- API路由漏洞
- 中间件绕过
- 客户端水合问题

### 4.5 协议Prompt模块

#### GraphQL (protocols/graphql.jinja)
- Introspection枚举
- 查询复杂度攻击
- Resolver级别授权
- 批量/别名滥用

### 4.6 技术栈Prompt模块

#### Supabase (technologies/supabase.jinja)
- RLS策略绕过
- 认证配置错误
- 存储权限问题

#### Firebase Firestore (technologies/firebase_firestore.jinja)
- 安全规则绕过
- 认证流漏洞
- 数据泄露

---

## 五、关键特性和创新

### 5.1 多Agent协作系统

**Agent图谱**:
```python
agents_graph = {
    "nodes": {
        "agent_id": {
            "name": "Agent名称",
            "task": "任务描述",
            "status": "running/completed/failed",
            "parent_id": "父Agent ID",
            "result": "结果"
        }
    },
    "edges": [
        {"from": "parent_id", "to": "child_id", "type": "delegation"}
    ]
}
```

**Agent间通信**:
```xml
<inter_agent_message>
    <sender>
        <agent_name>发送者名称</agent_name>
        <agent_id>发送者ID</agent_id>
    </sender>
    <message_metadata>
        <type>information</type>
        <priority>normal</priority>
    </message_metadata>
    <content>消息内容</content>
</inter_agent_message>
```

### 5.2 Prompt缓存优化

**Anthropic Prompt缓存**:
- 系统消息缓存
- 每10条消息缓存一次
- 最多3个缓存点
- 显著降低成本和延迟

**缓存策略**:
```python
def _prepare_cached_messages():
    # 1. 缓存系统消息
    system_message["content"] = add_cache_control(content)

    # 2. 计算缓存间隔
    interval = calculate_cache_interval(total_messages)

    # 3. 每interval条消息添加缓存标记
    for i in range(interval, total_messages, interval):
        message["content"] = add_cache_control(content)
```

### 5.3 内存压缩

**MemoryCompressor**:
- 压缩长对话历史
- 保留关键信息
- 节省token消耗
- 支持多种压缩策略

### 5.4 工具执行沙箱

**安全隔离**:
- Docker容器隔离
- 网络隔离
- 文件系统隔离
- 认证token保护

**工具服务器**:
```python
@app.post("/execute-tool")
async def execute_tool(request: ToolRequest):
    # 1. 验证token
    # 2. 查找工具函数
    # 3. 解析参数
    # 4. 执行工具
    # 5. 返回结果
```

### 5.5 遥测和追踪

**Tracer系统**:
- Agent创建追踪
- 工具执行追踪
- 聊天消息追踪
- 状态更新追踪
- 成本统计

---

## 六、最佳实践和使用建议

### 6.1 选择合适的模型

**推荐模型**:
1. **OpenAI GPT-5**: 最佳性能
2. **Anthropic Claude Sonnet 4.5**: 长上下文, Prompt缓存
3. **本地模型**: Ollama, LMStudio (较弱但私密)

### 6.2 优化扫描性能

1. **启用Prompt缓存**: `enable_prompt_caching=True`
2. **调整max_iterations**: 根据目标复杂度
3. **使用专业Agent**: 加载相关prompt模块
4. **并行Agent**: 创建多个子Agent并行工作

### 6.3 安全注意事项

1. **授权**: 仅测试您拥有或有权测试的应用
2. **非破坏性**: 默认配置为非破坏性测试
3. **数据保护**: 扫描结果可能包含敏感数据
4. **网络隔离**: 沙箱有网络访问权限

### 6.4 集成CI/CD

**GitHub Actions示例**:
```yaml
name: strix-penetration-test

on:
  pull_request:

jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install Strix
        run: pipx install strix-agent
      - name: Run Strix
        env:
          STRIX_LLM: ${{ secrets.STRIX_LLM }}
          LLM_API_KEY: ${{ secrets.LLM_API_KEY }}
        run: strix -n -t ./
```

---

## 七、项目优势和局限

### 7.1 优势

1. **AI驱动**: 模拟真实黑客思维
2. **自主性**: 无需人工干预
3. **准确性**: PoC验证减少误报
4. **可扩展**: 模块化prompt系统
5. **开源**: 社区驱动，可定制
6. **多模态**: 黑盒+白盒+组合测试
7. **成本优化**: Prompt缓存节省成本

### 7.2 局限

1. **依赖LLM**: 需要高质量LLM (成本)
2. **网络访问**: 需要互联网连接
3. **Docker依赖**: 需要Docker环境
4. **执行时间**: 深度扫描耗时长 (2000+步骤)
5. **误报可能**: AI仍可能产生误报
6. **法律风险**: 需确保测试授权

---

## 八、总结

Strix是一个创新的AI驱动安全测试框架，通过以下核心技术实现自动化渗透测试:

1. **多Agent系统**: 分层协作，专业化分工
2. **模块化Prompt**: 领域知识注入，动态组合
3. **工具集成**: 浏览器、代理、终端、Python等完整工具链
4. **沙箱隔离**: Docker容器安全执行
5. **LLM优化**: Prompt缓存、内存压缩
6. **遥测追踪**: 完整的执行可观测性

项目展示了AI在安全测试领域的巨大潜力，通过精心设计的Prompt工程和Agent架构，能够执行接近人类安全专家水平的测试任务。

---

## 附录: 完整Prompt文件列表

### 系统Prompt
- `strix/agents/StrixAgent/system_prompt.jinja` (403行)

### 协调Prompt
- `strix/prompts/coordination/root_agent.jinja`

### 漏洞Prompt (14个)
1. `strix/prompts/vulnerabilities/sql_injection.jinja`
2. `strix/prompts/vulnerabilities/xss.jinja`
3. `strix/prompts/vulnerabilities/idor.jinja`
4. `strix/prompts/vulnerabilities/ssrf.jinja`
5. `strix/prompts/vulnerabilities/csrf.jinja`
6. `strix/prompts/vulnerabilities/xxe.jinja`
7. `strix/prompts/vulnerabilities/rce.jinja`
8. `strix/prompts/vulnerabilities/authentication_jwt.jinja`
9. `strix/prompts/vulnerabilities/business_logic.jinja`
10. `strix/prompts/vulnerabilities/race_conditions.jinja`
11. `strix/prompts/vulnerabilities/path_traversal_lfi_rfi.jinja`
12. `strix/prompts/vulnerabilities/mass_assignment.jinja`
13. `strix/prompts/vulnerabilities/insecure_file_uploads.jinja`
14. `strix/prompts/vulnerabilities/broken_function_level_authorization.jinja`

### 框架Prompt (2个)
1. `strix/prompts/frameworks/fastapi.jinja`
2. `strix/prompts/frameworks/nextjs.jinja`

### 协议Prompt (1个)
1. `strix/prompts/protocols/graphql.jinja`

### 技术栈Prompt (2个)
1. `strix/prompts/technologies/supabase.jinja`
2. `strix/prompts/technologies/firebase_firestore.jinja`

**总计**: 20个Jinja模板文件，涵盖系统、协调、漏洞、框架、协议和技术栈等多个维度。
