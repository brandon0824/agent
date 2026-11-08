# Java 工程师专属：2~3 天 Python Agent 核心特性突击实战指南

> 本指南专为具备 **2 年 Java (Spring Boot)** 经验的后端工程师量身定制。跳过 `if/else`、基础循环与面向对象基础，直击 Agent 框架开发（如《Hello-Agents》）中最核心、与 Java 机制差异最大的 **5 大 Python 核心特性**。
>
> 每天分为 **“Java 概念对照”**、**“核心代码实战”** 与 **“动手验证作业”**，帮助你在 2~3 天内建立起对现代 Python Agent 编程的肌肉记忆。

---

## 目录
- [环境准备：极速现代工具链（告别虚拟环境混乱）](#环境准备极速现代工具链告别虚拟环境混乱)
- [Day 1 上午：类型系统与 Pydantic（从 DTO 到 Function Calling Schema）](#day-1-上午类型系统与-pydantic从-dto-到-function-calling-schema)
- [Day 1 下午：装饰器与高阶函数（从 Spring AOP 到手写 `@tool`）](#day-1-下午装饰器与高阶函数从-spring-aop-到手写-tool)
- [Day 2 全天：`asyncio` 异步与流式推流（从 Tomcat 线程池到 SSE 流式通道）](#day-2-全天asyncio-异步与流式推流从-tomcat-线程池到-sse-流式通道)
- [Day 3：Pythonic 状态机与魔术方法（`__call__` 与 `match-case` 驱动 Agent Loop）](#day-3pythonic-状态机与魔术方法call-与-match-case-驱动-agent-loop)
- [综合毕业挑战：串联 5 大特性手写微型 Agent 执行器](#综合毕业挑战串联-5-大特性手写微型-agent-执行器)

---

## 环境准备：极速现代工具链（告别虚拟环境混乱）

在 Java 中你习惯用 Maven/Gradle（`pom.xml`），而 Python 开发者过去常被 `pip` 和虚拟环境路径折磨。推荐使用现代极速包管理工具 **`uv`**（Rust 编写，类似 Java 界的轻量快速工具）：

```bash
# 1. 终端执行（macOS / Linux）
curl -LsSf https://astral.sh/uv/install.sh | sh

# 2. 在项目根目录创建并激活虚拟环境
uv venv .venv
source .venv/bin/activate

# 3. 安装本实战所需的核心依赖
uv pip install pydantic fastapi uvicorn sse-starlette httpx
```

---

## Day 1 上午：类型系统与 Pydantic（从 DTO 到 Function Calling Schema）

### 1. Java 视角对比
* **Java**：静态强类型。定义入参 DTO 依赖 Lombok（`@Data`）、参数校验依赖 Hibernate Validator（`@NotNull`、`@Size`），序列化依赖 Jackson。
* **Python**：原生是动态弱类型。但现代 Agent 框架中，**`Pydantic (BaseModel)` 垄断了整个生态**。大模型的 **Function Calling（工具参数声明）** 和 **Structured Output（强制 JSON 结构化输出）**，底层全是基于 Pydantic 生成的 JSON Schema！

### 2. 核心代码实战：定义一个标准的 Agent 工具参数 Schema

新建测试脚本 `day1_pydantic.py` 并运行：

```python
from typing import List, Optional
from pydantic import BaseModel, Field


# 相当于 Java 中的:
# @Data
# public class WeatherQueryDTO {
#     @NotNull
#     private String location;
#     private Integer days = 1;
#     private List<String> metrics;
# }
class WeatherQuerySchema(BaseModel):
    # Field 中的 description 会直接被大模型读取，作为该字段的语义理解依据！
    location: str = Field(..., description="城市或地区名称，例如 '上海', '北京'")
    days: int = Field(default=1, ge=1, le=7, description="预测天数，必须在 1 到 7 之间")
    metrics: Optional[List[str]] = Field(
        default=["temperature"], description="关心的天气指标，例如 ['temperature', 'humidity', 'wind']"
    )


# 1. 自动生成给大模型的 Function Calling JSON Schema
print("=== 导出的 JSON Schema（直接发给大模型）===")
import json
print(json.dumps(WeatherQuerySchema.model_json_schema(), indent=2, ensure_ascii=False))

# 2. 模拟大模型返回 JSON 字符串，反序列化并自动校验
mock_llm_output = '{"location": "上海", "days": 3, "metrics": ["temperature", "humidity"]}'
query_obj = WeatherQuerySchema.model_validate_json(mock_llm_output)
print(f"\n反序列化成功: {query_obj.location}，预测 {query_obj.days} 天")

# 3. 校验失败测试（例如 days 传 10，超出范围）
try:
    WeatherQuerySchema.model_validate_json('{"location": "上海", "days": 10}')
except Exception as e:
    print(f"\n捕获到参数校验异常（自动拦截大模型幻觉入参）:\n{e}")
```

### 3. 上午动手验证作业
* **目标**：编写一个 `DatabaseSearchSchema`，要求包含：
  * `query_sql`（字符串，必填，必须带有语义描述：“待执行的只读 SQL 查询语句”）；
  * `timeout`（整数，默认 30 秒，不能小于 5 秒，不能大于 60 秒）；
  * `dry_run`（布尔值，默认 True）；
* **验证点**：打印该 Schema 的 JSON 输出，确认 `description` 和默认值正确呈现。

---

## Day 1 下午：装饰器与高阶函数（从 Spring AOP 到手写 `@tool`）

### 1. Java 视角对比
* **Java**：习惯使用自定义注解（`@MyAnnotation`）+ 反射 / Spring AOP 切面实现无侵入增强。
* **Python**：函数是**头等公民（First-class citizen）**，可以像变量一样传递。装饰器 `@decorator` 是直接包装目标函数并返回一个增强函数。在 Agent 框架中，所有工具注册都是靠装饰器完成的。

### 2. 核心代码实战：手写一个 Agent `@tool` 注册中心

新建 `day1_decorator.py`：

```python
import inspect
from functools import wraps
from typing import Callable, Dict, Any

# 全局工具注册中心（类似 Spring IoC 容器中保存的特定 Bean 映射）
TOOL_REGISTRY: Dict[str, Dict[str, Any]] = {}

def tool(name: str = None, description: str = None):
    """
    自定义工具注册装饰器
    自动提取函数名称、docstring 以及参数签名，注册到全局 TOOL_REGISTRY 中
    """
    def decorator(func: Callable):
        tool_name = name or func.__name__
        tool_desc = description or (func.__doc__ or "").strip()
        sig = inspect.signature(func)

        # 提取参数名和类型
        parameters = {
            param_name: param.annotation.__name__ if param.annotation != inspect._empty else "Any"
            for param_name, param in sig.parameters.items()
        }

        # 包装原函数（使用 @wraps 保留原函数的元数据）
        @wraps(func)
        def wrapper(*args, **kwargs):
            print(f"[AOP 拦截] 正在调用工具 [{tool_name}]，入参: args={args}, kwargs={kwargs}")
            try:
                result = func(*args, **kwargs)
                print(f"[AOP 拦截] 工具 [{tool_name}] 执行成功，返回结果")
                return result
            except Exception as e:
                print(f"[AOP 拦截] 工具 [{tool_name}] 执行出错: {e}")
                raise e

        # 将工具元信息和包装后的函数存入全局字典
        TOOL_REGISTRY[tool_name] = {
            "name": tool_name,
            "description": tool_desc,
            "parameters": parameters,
            "func": wrapper,
        }
        return wrapper
    return decorator


# ===== 使用我们手写的装饰器注册工具 =====

@tool(name="search_database", description="根据 SQL 语句查询内部业务数据库")
def search_db(sql: str, limit: int = 10) -> str:
    """这是一个查询数据库的函数"""
    return f"成功执行 [{sql}], 限制返回 {limit} 条记录"


# ===== 测试注册效果与调度 =====
print("=== 注册中心已收集的工具列表 ===")
for t_name, t_meta in TOOL_REGISTRY.items():
    print(f"工具: {t_name}")
    print(f"  描述: {t_meta['description']}")
    print(f"  参数: {t_meta['parameters']}")

print("\n=== 模拟 Agent 框架通过名字动态反射调用工具 ===")
tool_meta = TOOL_REGISTRY["search_database"]
# 动态解包字典参数 (**kwargs)
result = tool_meta["func"](sql="SELECT * FROM users", limit=5)
print(f"最终输出: {result}")
```

### 3. 下午动手验证作业
* **目标**：在 `@tool` 的 `wrapper` 中加上 **耗时统计** 功能（类似 Spring 切面记录方法执行时间），并在函数抛出异常时自动重试 1 次。
* **验证点**：写一个概率性抛异常的除法工具函数测试，确认控制台能打印耗时日志与重试过程。

---

## Day 2 全天：`asyncio` 异步与流式推流（从 Tomcat 线程池到 SSE 流式通道）

### 1. Java 视角对比
* **Java**：传统 Spring MVC 基于 Tomcat 线程池，遇到高耗时请求（如等待外部接口 3 秒），会占用 1 个物理线程阻塞。
* **Python**：使用单线程 **`asyncio` 事件循环**。遇到 `await` 时自动让出 CPU 去执行其他协程。在 Agent 架构中，所有模型流式输出、工具并发调用必须用 `async/await`。

### 2. 核心代码实战：FastAPI + SSE 实现 Agent 异步思考事件流

新建 `day2_sse_server.py`：

```python
import asyncio
import json
from fastapi import FastAPI
from sse_starlette.sse import EventSourceResponse

app = FastAPI(title="Agent 异步执行与流式事件服务")

async def mock_agent_execution_stream(task_prompt: str, last_cursor_id: int = 0):
    """
    模拟 Agent 的长耗时思考与执行步骤
    使用异步生成器 (async def + yield) 产生事件流
    """
    events = [
        {"cursor": 1, "type": "thought", "data": f"收到任务: '{task_prompt}'，开始分解目标..."},
        {"cursor": 2, "type": "plan", "data": "生成规划: 1. 检索资料 -> 2. 总结提炼 -> 3. 编写回答"},
        {"cursor": 3, "type": "tool_call", "data": "调用搜索引擎: query='2026 AI Agent 发展'"},
        {"cursor": 4, "type": "tool_result", "data": "搜索完成，获取到 3 条核心结果"},
        {"cursor": 5, "type": "final_answer", "data": "最终总结: Agent 已经全面走向工业化落地。"},
    ]

    for item in events:
        # 如果客户端携带了 cursor（断线重连），跳过已发过的旧事件
        if item["cursor"] <= last_cursor_id:
            continue

        # 模拟每步思考需要 1 秒网络/计算 I/O（异步挂起，不阻塞主线程）
        await asyncio.sleep(1.0)

        # 按照 SSE 规范格式推流: 包含 event、id (cursor) 和 data
        yield {
            "event": item["type"],
            "id": str(item["cursor"]),
            "data": json.dumps(item, ensure_ascii=False)
        }


@app.get("/api/agent/chat-stream")
async def chat_stream(prompt: str, last_cursor: int = 0):
    """
    SSE 推流端点
    支持通过 ?last_cursor=N 参数实现简单的断线增量续传
    """
    return EventSourceResponse(mock_agent_execution_stream(prompt, last_cursor))


if __name__ == "__main__":
    import uvicorn
    print("服务启动在 http://127.0.0.1:8000")
    print("测试命令：curl -N 'http://127.0.0.1:8000/api/agent/chat-stream?prompt=学习Agent'")
    uvicorn.run(app, host="127.0.0.1", port=8000)
```

### 3. 运行并验证推流与断线恢复
1. 启动服务：`python day2_sse_server.py`
2. 打开新终端测试普通推流：
   ```bash
   curl -N 'http://127.0.0.1:8000/api/agent/chat-stream?prompt=写一篇报告'
   ```
   *观察：每隔 1 秒终端逐行收到一条事件，体验流式打字机效果。*
3. 测试断线重连（跳过前 2 条）：
   ```bash
   curl -N 'http://127.0.0.1:8000/api/agent/chat-stream?prompt=写一篇报告&last_cursor=2'
   ```
   *观察：前 2 条被跳过，直接从 cursor=3 开始推流，这就是 B 站岗位要求“基于游标重连”的核心原型！*

---

## Day 3：Pythonic 状态机与魔术方法（`__call__` 与 `match-case` 驱动 Agent Loop）

### 1. Java 视角对比
* **Java**：
  * 类若想表现得像函数，需要实现接口 `implements Callable<T>`，然后调用 `.call()`；
  * 状态分支使用 `switch-case` 或状态模式（State Pattern）。
* **Python**：
  * 重写 `__call__` 后，类的实例对象可以直接当作函数调用：`my_agent("问题")`；
  * Python 3.10 引入了极其强大的 **模式匹配（`match-case`）**，能直接对字典、对象进行模式解构，是编写 Agent 状态流转机（State Machine）的最佳利器。

### 2. 核心代码实战：面向对象 + 模式匹配的 ReAct 状态调度机

新建 `day3_agent_loop.py`：

```python
from dataclasses import dataclass
from typing import Optional, Dict, Any

@dataclass
class AgentState:
    step: int = 0
    phase: str = "THINK"  # THINK -> ACTION -> OBSERVE -> FINISHED
    thought: Optional[str] = None
    action: Optional[str] = None
    action_input: Optional[Dict[str, Any]] = None
    observation: Optional[str] = None
    final_result: Optional[str] = None


class SimpleReActAgent:
    def __init__(self, name: str):
        self.name = name

    # 1. 魔法方法 __call__：让对象可以直接像函数一样执行
    def __call__(self, user_query: str) -> str:
        print(f"\n🚀 [{self.name}] 接收到任务: {user_query}")
        state = AgentState()

        # 核心 Agent Loop（单步状态推进循环）
        while state.phase != "FINISHED" and state.step < 10:
            state.step += 1
            print(f"\n--- 第 {state.step} 轮循环 (当前状态: {state.phase}) ---")
            self._transition(state, user_query)

        return state.final_result or "未能完成任务"

    # 2. 使用 Python 3.10+ match-case 优雅驱动状态转移
    def _transition(self, state: AgentState, query: str):
        match state.phase:
            case "THINK":
                state.thought = f"需要查找关于 '{query}' 的资料并计算结论"
                print(f"🤔 [思考中]: {state.thought}")
                # 状态转移：决定调用工具
                state.phase = "ACTION"
                state.action = "calculator"
                state.action_input = {"expr": "2026 - 2024"}

            case "ACTION":
                print(f"🛠️ [行动]: 正在调用工具 '{state.action}', 参数: {state.action_input}")
                # 模拟工具执行返回
                state.observation = "计算结果: 2"
                state.phase = "OBSERVE"

            case "OBSERVE":
                print(f"👀 [观察结果]: {state.observation}")
                # 思考是否满足退出条件
                print("💡 [反思]: 已经获取足够信息，可以输出最终答案。")
                state.final_result = f"结论：距今已过去 {state.observation} 年。"
                state.phase = "FINISHED"

            case _:
                raise ValueError(f"未知状态: {state.phase}")


# ===== 测试运行 =====
if __name__ == "__main__":
    agent = SimpleReActAgent(name="MathResearcher")
    # 直接调用实例对象（触发 __call__）
    result = agent("计算距 2024 年过去了几年")
    print(f"\n🏁 任务结束，最终输出: {result}")
```

---

## 综合毕业挑战：串联 5 大特性手写微型 Agent 执行器

学完这 3 天的内容后，请尝试自己动手将这 5 个特性整合在一起，完成以下“微型 Agent 框架”挑战（这正好是《Hello-Agents》第 7 章的核心骨架）：

### 挑战任务要求：
1. **工具层**：用 `@tool` 装饰器注册一个 `get_stock_price(ticker: str)` 工具，用 Pydantic 校验入参；
2. **调度层**：编写一个 `AgentRunner` 类，实现 `__call__`，内部维护 `AgentState`；
3. **状态机**：利用 `match-case` 模拟：`THINK` $\to$ 动态解析调用 `get_stock_price` 工具 $\to$ 获取 `OBSERVE` 结果 $\to$ 组装最终答案；
4. **服务层**：封装进 FastAPI，提供一个异步接口，返回 SSE 实时事件流。

> **达成效果**：当你能独立完成这个小练习时，你不仅完全扫清了 Python 语言特性的障碍，更是已经亲手实现了一个生产级 Agent 运行时的迷你原型！此时再进入《Hello-Agents》和微软课程的学习，你将所向披靡。
