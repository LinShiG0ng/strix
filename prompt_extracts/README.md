# Strix项目 - 所有Prompt提取

本目录包含Strix项目中所有的Prompt模板文件（Jinja格式）。

## 文件清单

### 核心系统Prompt
- **system_prompt.jinja** (403行) - StrixAgent的主系统prompt，定义Agent的核心行为、规则和能力

### 协调Prompt (1个)
- **root_agent.jinja** - 根Agent的协调角色定义，负责创建和管理子Agent

### 漏洞类型Prompt (14个)
1. **sql_injection.jinja** - SQL注入检测和利用
2. **xss.jinja** - 跨站脚本攻击 (Reflected, Stored, DOM)
3. **idor.jinja** - 不安全的直接对象引用
4. **ssrf.jinja** - 服务端请求伪造
5. **csrf.jinja** - 跨站请求伪造
6. **xxe.jinja** - XML外部实体注入
7. **rce.jinja** - 远程代码执行
8. **authentication_jwt.jinja** - JWT认证漏洞
9. **business_logic.jinja** - 业务逻辑漏洞
10. **race_conditions.jinja** - 竞态条件
11. **path_traversal_lfi_rfi.jinja** - 路径遍历和文件包含
12. **mass_assignment.jinja** - 批量赋值漏洞
13. **insecure_file_uploads.jinja** - 不安全的文件上传
14. **broken_function_level_authorization.jinja** - 功能级别授权失效

### 框架Prompt (2个)
1. **fastapi.jinja** - FastAPI框架特定的安全测试
2. **nextjs.jinja** - Next.js框架特定的安全测试

### 协议Prompt (1个)
1. **graphql.jinja** - GraphQL API安全测试

### 技术栈Prompt (2个)
1. **supabase.jinja** - Supabase安全测试
2. **firebase_firestore.jinja** - Firebase Firestore安全测试

## Prompt架构

所有prompt使用Jinja2模板引擎，支持:
- 变量插值: `{{ variable }}`
- 条件判断: `{% if condition %}`
- 循环: `{% for item in list %}`
- 模板继承和包含

## 使用方式

在Agent创建时，通过`prompt_modules`参数指定要加载的模块:

```python
config = {
    "llm_config": LLMConfig(
        prompt_modules=["sql_injection", "xss", "idor"]
    )
}
```

加载的模块内容会通过`get_module(name)`函数注入到主系统prompt中。

## Prompt结构

大多数漏洞prompt遵循以下结构:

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
<false_positives>误报情况</false_positives>
<impact>影响评估</impact>
<pro_tips>专业提示</pro_tips>
<remember>核心要点</remember>
</vulnerability_guide>
```

## 注意事项

1. **专业化原则**: 每个Agent应加载1-5个相关模块，避免过于宽泛
2. **最大限制**: 最多加载5个prompt模块
3. **相关性**: 选择与Agent任务相关的模块
4. **组合**: 可以组合相关的漏洞类型（如SSRF+XXE+RCE）

## 示例

### 好的组合
```python
# SQL注入专家Agent
prompt_modules=["sql_injection"]

# XSS测试Agent
prompt_modules=["xss"]

# 认证和业务逻辑Agent
prompt_modules=["authentication_jwt", "business_logic"]

# SSRF和相关攻击Agent
prompt_modules=["ssrf", "xxe", "rce"]
```

### 不好的组合
```python
# 太宽泛的通用Agent
prompt_modules=["sql_injection", "xss", "csrf", "ssrf", "authentication_jwt"]

# 超过限制
prompt_modules=[...所有可用模块...]
```

## 扩展

可以通过在相应目录下添加新的.jinja文件来扩展prompt库:
- `strix/prompts/vulnerabilities/` - 新的漏洞类型
- `strix/prompts/frameworks/` - 新的框架
- `strix/prompts/technologies/` - 新的技术栈
- `strix/prompts/protocols/` - 新的协议

参考现有prompt的结构和格式进行编写。
