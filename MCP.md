* MCP 與傳統 API 的差異

以下是適用於 Wiki 的 Markdown Table 語法，可直接複製：

| 比較項目 | 傳統 API | MCP |
| -------- | -------- | --- |
| 主要用途 | 系統間資料交換 | AI 與外部系統整合 |
| 介面 | 各系統自行定義 | 標準化協定 |
| 使用方式 | 程式直接呼叫 | AI 透過 MCP Client 呼叫 |
| 擴充性 | 需逐一整合 | 可重複使用 MCP Server |

**MCP 是 AI Agent 與外部世界之間的標準連接協定。它讓 AI 從單純的文字問答工具，進一步具備查詢資料、操作系統及執行企業流程的能力。**

***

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

| 應用領域 | 實際應用 |
| -------- | -------- |
| 企業管理 | 查詢 ERP、CRM 資料 |
| 資料分析 | AI 查詢 SQL、產生報表 |
| 客戶服務 | 查詢客戶訂單、處理客服 |
| 軟體開發 | 讀取程式碼、操作開發工具 |
| 文件管理 | 搜尋 PDF、Word、企業知識庫 |
| 自動化 | 串接 API，執行跨系統工作 |

* 三、MCP 的優點

**標準化：不同 AI 與系統可以使用共同協定。**

**容易整合：減少每個 AI 都要重新開發系統介面的成本。**

**可擴充：新增 MCP Server 即可增加 AI 能力。**

**提高自動化：讓 AI 不只是回答問題，也能執行任務。**
