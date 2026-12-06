# ToyAgent-Study

本项目为个人**古法编程**学习仓库，基于开源项目 [fuzhengwei/ToyAgent](https://github.com/fuzhengwei/ToyAgent) 进行逐模块手敲实践，旨在通过亲手编写核心代码深入理解 AI Agent 的底层原理与工程化演进。

## 技术栈

- Java 17（零第三方依赖）
- Maven

## 学习进度

- [x] `llm` 核心契约（`Message`、`ToolCall`、`ChatResponse`、`ChatModel`）
- [x] `Agent` 最小契约接口
- [x] Step01 · `ChatAgent` 对话智能体（最小 MVP）
- [ ] Step02 · `PromptAgent` 提示词工程
- [ ] Step03 · `ReActAgent` ReAct 循环
- [ ] Step04 · `ToolCallAgent` 工具调用
- [ ] Step05 ~ Step26 · 记忆、路由、RAG、MCP、技能、多智能体与工程化运行时

## 本地运行

```bash
# 编译
javac -encoding UTF-8 -d target/classes $(find src/main/java -name "*.java")

# 运行 Step01（未配置 config.properties 时默认使用内置 Mock 模型）
java -cp target/classes com.hhaizhr.ai.agent.step01.ChatAgent
```

如需接入真实大模型，可复制 `config.properties.example` 为 `config.properties` 并填入 OpenAI 兼容接口配置（`config.properties` 已加入 `.gitignore`，不会提交到仓库）。
