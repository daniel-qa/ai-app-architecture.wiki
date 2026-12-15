* **MCP（Model Context Protocol）是什麼？**


MCP（模型上下文協定） 是一套標準化通訊協定，讓 AI 模型（例如 ChatGPT、Claude）能夠連接外部工具、資料庫及企業系統。

簡單來說：

MCP 就像 AI 世界的 USB-C，讓 AI 可以透過統一介面連接不同的系統與工具。

* 一、MCP 架構

Model Context Protocol (MCP) Overview | C3 AI Documentation
 
主要包含三個角色：

MCP Host：AI 應用程式，例如 ChatGPT、Claude。

MCP Client：負責與 MCP Server 建立連線及傳遞訊息。

MCP Server：提供外部系統的功能與資料，例如資料庫、API、檔案系統。

* 基本運作流程：


```
使用者
  ↓
AI Host
  ↓
MCP Client
  ↓
MCP Server
  ↓
外部系統
（資料庫、ERP、CRM、API）
  ↓
回傳資料給 AI
  ↓
AI 整理並回答
```
* MCP 常見提供三種能力：


Tools：執行操作，例如查詢資料、建立訂單。

Resources：提供資料，例如文件、資料庫內容。

Prompts：提供預先定義的提示詞與工作流程。


* 二、MCP 的應用


