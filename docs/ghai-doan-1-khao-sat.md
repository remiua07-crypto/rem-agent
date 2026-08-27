# Nghiên cứu Giai đoạn 1 — Khảo sát runtime, model, harness cho REM

> Ghi chép 27/08/2026. Nguồn: web research 2026 (llama.cpp, opencode.ai, pi.dev, Qwen,
> LocalLLaMA). Mục tiêu: chọn combo tốt nhất để chạy AI code agent OFFLINE trên CPU yếu.

## ⚠️ Kết luận hiện thực PHẢI NẮM TRƯỚC
Tất cả nguồn 2026 đều hội tụ: **4B params CHÍNH LÀ "SÀN" (floor) cho tool-calling đa
bước đáng tin cậy — sàn không phải đất vững**. Trên CPU yếu (i3-4005U 2C/4T, không GPU),
thêm tốc độ chậm (5–15 tok/s) + mọi agent xử lý "gửi toàn bộ context mỗi lượt".

→ **Kỳ vọng thực tế cho REM:** trợ lý sửa file đơn giản, task 1-2 bước, chạy hoàn toàn
offline. KHÔNG kỳ vọng "agent tự động hoàn hảo" như Claude Code (cần model ≥27B + GPU).

## 1. Runtime LLM chạy CPU
- **llama.cpp / llama-server** = lựa chọn hàng đầu cho CPU yếu: 1 binary C/C++, mmap model,
  không Python runtime, tốt nhất về tốc độ trên CPU có AVX2/FMA (máy này CÓ AVX2+FMA ✅).
- **Cờ bắt buộc cho agent/tool-calling: `--jinja`** (không có → tool-calling hỏng). Kiểm tra
  `/props` để xem `chat_template_caps`.
- **Context:** cần `--ctx-size ≥ 16384` (agent bị nghẽn nếu nhỏ). Qwen3-4B native 32k,
  lên 131k bằng YaRN. KV cache cho 4B @16k rất nhẹ (GQA 8 KV heads).
- Ollama cũng chạy CPU được (backend llama.cpp) nhưng ⚠️ auto-scale context theo VRAM →
  mặc định 4k tok (quá nhỏ cho agent) → phải set `num_ctx` ≥16-32k.
- Tối ưu CPU 4 luồng: `-t 4`, batch vừa phải, mmap > mlock (máy RAM hạn chế).

## 2. Model nguồn mở nhỏ (≤4B) cho code + tool-calling
- **Qwen3-4B-Instruct** — tool-calling rất tốt cho cỡ 4B, thinking/non-thinking, context 32k,
  ~2.5GB Q4_K_M. Được thiết kế agentic (Qwen-Agent + Hermes tool template). **Ứng viên chính.**
- **Qwen3-4B-toolcalling** (Manojb, LoRA 60k function-call trên Qwen3-4B) — chuyên tool-call,
  ~4GB, 94% function-call acc trên test — đáng thử nếu cần tool-call ổn định hơn.
- **Qwen2.5-Coder-3B** — best cho FIM/autocomplete, HumanEval tốt, NHƯNG tool-calling yếu hơn
  Qwen3 (không phải mô hình agentic). Dùng nếu ưu tiên hoàn thành code hơn là agent.
- **Qwen2.5-Coder-1.5B / DeepSeek-Coder-1.3B / TinyLlama / Llama-3.2-1B/3B** — NHỎ HƠN 4B
  → chỉ test flow, tool-calling KHÔNG đáng tin ở task thật.
- **Qwen3-Coder-480B-A35B** — mạnh nhất agentic nhưng 480B → cần GPU lớn. Không chạy được.

**Khuyến nghị model:** **Qwen3-4B-Instruct Q4_K_M (~2.5-3GB)** là lựa chọn thực dụng nhất.
Dưới 4B không đáng cho agent thật.

## 3. Agent harness (khung chạy agent) — chạy model local ≤4B
| Harness | Tool-calling | Nhẹ | Chạy llama-server | Đánh giá cho CPU yếu + 4B |
|---|---|---|---|---|
| **Pi (pi-coding-agent, pi.dev)** | 4 tool (read/write/edit/bash) | ✅ CLI Node | ✅ | **KHÓA CHÍNH** — hệ prompt NGẮN NHẤT, minimal đúng cho model nhỏ |
| **llama-agent** (gary149) | bash/read/write/edit/glob + plan | ✅ single binary, llama.cpp in-process | (in-process) | Nhẹ nhất tuyệt đối, ít tính năng |
| **Aider** | edit-format (không chạy lệnh) | ✅ hệ prompt ~1.4k tok | ✅ | Backup an toàn, nhưng không tự chạy lệnh; 4B cần edit-format whole |
| **OpenCode** | đầy đủ (15 tool) | ⚠️ prompt ~10k tok | ✅ (tự config) | NẶNG cho 4B + ⚠️ nghi gọi mạng đặt tên session = phá offline. KHÔNG khuyên |
| **llama.cpp GBNF grammar** | tự làm loop | ✅ nhẹ nhất | ✅ | Grammar-constrained decoding = ép model nhỏ sinh tool-call hợp lệ. Kỹ thuật mạnh |
| Claude Code/Codex local | — | overhead 60k tok | cần bridge | ❌ không chạy nổi ≤4B |
| Cline/Roo (VS Code) | có | electron nặng | ✅ | ❌ quá nặng RAM |
| Open WebUI | agentic | python+web nặng | ✅ | ❌ agentic cần model mạnh >30B |
| llama-swap | (router) | ✅ Go | — | phụ trợ: hot-swap model nếu cần |

## 4. Kết luận combo đề xuất (dự kiến)
```
llama-server (llama.cpp) --jinja --ctx-size 16384 -t 4  → engine (OpenAI-compatible /v1)
        │
        ├── Pi (pi-coding-agent)  ← KHÁO SÁT chính (harness minimal nhất)
        ├── llama-agent           ← nếu muốn 1 binary cực nhẹ
        └── Aider                 ← backup quen thuộc
Model: Qwen3-4B-Instruct Q4_K_M (hoặc Qwen3-4B-toolcalling nếu tool-call kém)
```
- Luôn bật `--jinja` + `--ctx-size ≥16k`.
- Bước "tinh chỉnh thành thương hiệu REM": finetune nhẹ Qwen3-4B trên dữ liệu hội thoại/fix-code
  (LoRA QLoRA) bằng GitHub Actions free tier → xuất GGUF → chạy.

## Nguồn
- llama.cpp agentic/tool-calling + `--jinja`: github.com/ggml-org/llama.cpp/discussions/14758
- OpenCode llama.cpp provider: opencode.ai/docs/providers
- Pi (prompt ngắn nhất): pi.dev · github.com/badlogic/pi-mono · lucumr.pocoo.org
- llama-agent: github.com/gary149/llama-agent
- Aider local: runlocalai.co/tools/aider · Aider-AI/aider#2209
- Qwen3-4B (tool-calling + size): huggingface.co/Qwen/Qwen3-4B · localmodel.run Qwen3-4B M1
- Qwen3-4B-toolcalling: huggingface.co/Manojb/Qwen3-4B-toolcalling-gguf-codex
- Qwen3-Coder agentic: qwenlm.github.io/blog/qwen3-coder
