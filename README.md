# OpenCV Viewer AI-Agent Project

本專案利用 **OpenCode v1.1.53** 搭配 **Ollama (Qwen3-Agent)** 實現自動化開發。Agent 具備讀寫檔案與執行終端指令的權限，可自主完成 OpenCV 專案的搭建、程式碼編寫及運行驗證。

# ------------------------------------
# Use
# ------------------------------------
# 確保 Ollama 服務正在跑 (啟動)
sudo systemctl start ollama

# 建立基礎文件 (供 OpenCode 參考)
touch README.md requirements.json

# 啟動opencode
opencode

# ------------------------------------
# Install
# ------------------------------------
# 下載ollama (請至官網或使用快捷腳本)

# 下載opencode
curl -fsSL https://opencode.ai/install | bash

# Ollama 模型準備
# 下載 Qwen2.5 穩定版 (32B)
ollama pull qwen2.5-coder:32b
# 下載 Qwen3 最新版 (80B MoE / 3B 激活)
ollama pull qwen3-coder-next
ollama pull qwen3-coder:30b

# 設置窗口(設置一次)/建立一個包含大上下文的 Modelfile
# 使用 printf (最建議的方式，具備更好的跨平台穩定性)
printf "FROM qwen3-coder:30b\nPARAMETER num_ctx 65536" > Qwen3-Agent.modelfile
printf "FROM qwen3-coder-next:latest\nPARAMETER num_ctx 131072\nPARAMETER num_gpu 99\nPARAMETER temperature 0.2" > Qwen3-coder-next-Agent.modelfile
# 或者使用 echo -e
echo -e "FROM qwen3-coder:30b\nPARAMETER num_ctx 65536" > Qwen3-Agent.modelfile

# 根據.modelfile建立模型
ollama create Qwen3-Agent -f Qwen3-Agent.modelfile
ollama create Qwen3-128k -f Qwen3-coder-next-Agent.modelfile

# 建立config (注意：tools 權限必須為 true/false 布林值)
# 建議路徑: ~/.config/opencode/opencode.json
sudo gedit ~/.config/opencode/opencode.json

{
  "$schema": "https://opencode.ai/config.json",
  "model": "ollama/qwen3-agent",
  "instructions": [
    "/media/es912/新增磁碟區/M11313027/AI-Agent/Project/GLOBAL_EVOLUTION_PROTOCOL.md",
    "/media/es912/新增磁碟區/M11313027/AI-Agent/Project/UNIVERSAL_ERROR_HANDLING.md",
    "./AGENTS.md",
    "./ERROR_LOG.md"
  ],
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama",
      "options": {
        "baseURL": "http://localhost:11434/v1"
      },
      "models": {
        "qwen3-agent": {
          "name": "Qwen3-Agent:latest"
        }
      }
    }
  },
  "agent": {
    "build": {
      "mode": "primary",
      "tools": {
        "write": true,
        "edit": true,
        "bash": true,
        "webfetch": true
      },
      "system_prompt_prefix": "You are a self-evolving multi-system architect. Adhere to Global Protocols first, then apply local Project Architecture constraints.\n\nCRITICAL EVOLUTION RULE: After every successful bash command that resolves a previous failure, you MUST use the 'write' tool to update 'ERROR_LOG.md' with the specific root cause and fix. DO NOT ASK for permission to log errors."
    }
  },
  "default_agent": "build"
}


# ------------------------------------
# 輸入要求 (Prompts 範例)
# ------------------------------------
# 1. 初始環境檢查：
# 「請檢查系統是否安裝 OpenCV 庫 (C++/Python)，若未安裝請給出安裝指令。」

# 2. 自動化建立專案：
# 「請建立一個名為 opencv_viewer.py 的檔案，功能為開啟網路攝影機並顯示畫面，按下 'q' 鍵退出。」

# 3. 驗證與修復：
# 「請執行 opencv_viewer.py，若發生錯誤（如 Missing library），請自動修復代碼或安裝對應依賴。」

# ------------------------------------
# Test
# ------------------------------------
# 手動測試模型連通性
ollama run qwen3-coder-next 
ollama run qwen2.5-coder:32b
ollama run Qwen3-Agent

# 檢查上下文窗口設置是否成功
ollama show Qwen3-Agent --modelfile
