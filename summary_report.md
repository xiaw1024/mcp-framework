# MCP Framework 项目功能总结

**MCP Framework** 是一个基于 TypeScript 构建的 Model Context Protocol (MCP) 服务器框架。它旨在简化 MCP 服务器的开发流程，提供开箱即用的架构支持，包括组件自动发现、类型安全验证、多种传输协议支持以及强大的 CLI 工具。

## 1. 核心架构与设计理念

*   **模块化设计**：项目围绕 `MCPServer` 核心类构建，该类负责协调工具（Tools）、资源（Resources）和提示词（Prompts）的加载与管理，以及传输层的连接。
*   **自动化发现**：框架内置了 `ToolLoader`、`ResourceLoader` 和 `PromptLoader`，能够自动递归扫描指定目录（如 `dist/tools`、`dist/resources` 等），识别并加载符合协议规范的组件，无需手动注册。
*   **类型安全优先**：深度集成 `Zod` 库，不仅用于运行时输入验证，还用于推导 TypeScript 类型，确保开发过程中的类型安全。

## 2. 核心功能组件

框架定义了三个主要的基础抽象类，开发者通过继承这些类来扩展功能：

### 2.1 工具 (Tools)
*   **基类**：`MCPTool<TInput, TSchema>`
*   **Schema 定义**：使用 `Zod` 定义输入 Schema。框架强制要求所有 Zod 字段必须包含 `.describe()` 描述，以确保生成的工具描述对 LLM 友好。
*   **自动验证**：在构建和运行时会自动检查 Schema 定义是否规范（如是否缺少描述）。
*   **执行逻辑**：开发者只需实现 `execute` 方法，输入参数会自动根据 Schema 推导类型。

### 2.2 资源 (Resources)
*   **基类**：`MCPResource`
*   **功能**：定义静态或动态资源，支持 `read` 操作。
*   **订阅支持**：接口预留了 `subscribe` 和 `unsubscribe` 方法，允许实现资源的实时订阅功能。

### 2.3 提示词 (Prompts)
*   **基类**：`MCPPrompt<TArgs>`
*   **功能**：定义可复用的提示词模板。
*   **参数化**：同样使用 `Zod` 定义参数 Schema，支持生成包含动态内容的提示词消息。

## 3. 传输层协议 (Transports)

框架提供了灵活的传输层实现，支持多种部署场景：

*   **Stdio Transport** (默认)：适用于本地运行或作为子进程被调用的场景。
*   **SSE Transport** (Server-Sent Events)：
    *   适用于需要通过 HTTP 提供持续事件流的场景。
    *   **配置**：支持自定义端口、端点（默认 `/sse`）、消息端点（默认 `/messages`）。
    *   **CORS**：内置 CORS 配置支持。
*   **HTTP Stream Transport**：
    *   **模式**：支持 `stream`（默认，基于 SSE）和 `batch`（基于 JSON-RPC 批量响应）两种响应模式。
    *   **会话管理**：内置会话管理功能（`SessionConfig`），支持会话超时和最大并发数控制。

## 4. 安全与认证 (Authentication)

针对 SSE 和 HTTP Stream 传输，框架提供了可插拔的认证机制：

*   **接口**：`AuthProvider` 接口定义了认证标准。
*   **内置实现**：
    *   **JWT**：支持基于 JSON Web Token 的认证。
    *   **API Key**：支持基于静态 API Key 的认证。
*   **粒度控制**：可以分别对 SSE 连接端点和消息发送端点进行认证配置。

## 5. 开发体验与 CLI 工具

框架提供了一个名为 `mcp` 的 CLI 工具，极大地提升了开发效率：

*   **项目创建** (`mcp create`)：快速生成包含最佳实践的脚手架项目，支持配置传输类型（HTTP/Stdio）和端口。
*   **组件生成** (`mcp add`)：快速生成 Tool、Resource 或 Prompt 的模板代码。
*   **构建** (`mcp build` / `npm run build`)：封装了构建流程。
*   **验证** (`mcp validate`)：这是一个特色功能，它会扫描编译后的工具文件，检查 Zod Schema 是否包含必要的描述信息，确保工具定义符合 MCP 规范，避免“无描述”导致的 LLM 调用困难。

## 6. 总结

MCP Framework 是一个成熟的、生产就绪的 MCP 服务器解决方案。它通过强制性的文档规范（Zod description）和自动化的加载机制，解决了 MCP 开发中常见的痛点（如手动注册繁琐、工具描述缺失）。其对多种传输协议和认证机制的支持，使其能够适应从本地 CLI 工具到远程微服务的各种应用场景。
