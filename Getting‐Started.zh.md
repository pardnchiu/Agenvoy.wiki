# 新手入門

> [English](Getting-Started)

## 前置需求

- Go 1.25.1 以上
- Linux（bubblewrap 完整沙箱）或 macOS（sandbox-exec）
- 至少一個 LLM provider 帳號：Copilot 訂閱、或 OpenAI／Claude／Gemini／Nvidia API key 任一
- 選用：`pdftotext`（poppler-utils）—— `read_file` 解析 PDF 需要
- 選用：`OPENAI_API_KEY` —— 啟用語意搜尋（`text-embedding-3-small`）

## 安裝

```bash
git clone https://github.com/pardnchiu/agenvoy.git
cd agenvoy
make build
```

`make build` 會編譯、把最新 git tag 嵌入為 `projectVersion`、安裝 binary 至 `/usr/local/bin/agen`。

## 設定至少一個 Provider

Agenvoy 需要至少一個 LLM provider 才能運作：

```bash
agen add
```

互動式 prompt 引導選 provider、選 model、儲存憑證。Token 寫入 OS keychain（macOS `security`、Linux `secret-tool`、檔案 fallback），service 名稱固定 `"agenvoy"`。

主設定檔位於 `~/.config/agenvoy/config.json`。

## 第一次執行

```bash
# 建立具名 cli- session 並切為主指標
agen new my-assistant

# 啟動完整堆疊
make app
```

TUI 啟動後在輸入欄輸入任務、按 **Enter** 執行。`Tab` 切換 Content / Logs 視圖。

單次 CLI 用法：

```bash
make cli "幫我看一下 main.go 的最新變動"
make run "用 playwright 打開 example.com 截圖"
```

`make cli` 對非 read-only tool 每次都會 confirm；`make run` 全部自動放行。

## 下一步

- [核心概念](Core-Concepts.zh) —— session、agent、iteration loop 如何串起來
- [Provider 設定](Providers.zh) —— 支援的 LLM 後端
- [MCP 整合](MCP-Integration.zh) —— 接入外部工具 server
- [命令列參考](CLI-Reference.zh) —— 完整指令清單
