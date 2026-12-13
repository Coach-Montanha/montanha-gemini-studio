# Graphify Knowledge Graph Report

## 📌 Project Architecture Overview
- **Root Directory:** `C:\Users\Administrator\Documents\Projetos\Montanha Gemini Studio`
- **Total Indexable Files:** 16
- **Total Relationships:** 22

## 🏛️ Key Modules ("God Nodes")
- **`server.py`** (118.2 KB) — Exporta: `extract_text_from_pdf_stream, get_chats_index, save_chats_index, get_chat_messages, save_chat_messages`
- **`api/index.py`** (104.8 KB) — Exporta: `get_global_vault_memory, build_continuity_instruction, build_gemini_contents, build_system_prompt, fetch_duckduckgo_results`
- **`public/index.html`** (245.5 KB)
- **`public/manifest.json`** (0.7 KB)
- **`public/sw.js`** (1.4 KB)
- **`README.md`** (0.7 KB)
- **`storage/chats/test_memory.json`** (1.2 KB)
- **`storage/chats_3f954063-c246-4989-8f48-dc84a12f5be3.json`** (14.2 KB)
- **`storage/chats_index.json`** (0.0 KB)
- **`storage/chats_test_user.json`** (0.1 KB)

## 🔗 Dependency Map
### `api/index.py`
  Imports: `os`, `json`, `base64`, `time`, `re`, `hashlib`, `urllib.request`, `urllib.parse`, `http.server`, `pathlib`

### `server.py`
  Imports: `os`, `sys`, `json`, `uuid`, `time`, `re`, `hashlib`, `urllib.request`, `urllib.parse`, `threading`, `http.server`, `pathlib`

## ⚡ Zero-Token Context Usage
Utilize este relatório como referência primária de arquitetura para evitar chamadas de leitura desnecessárias.
