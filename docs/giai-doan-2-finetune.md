# Nghiên cứu Giai đoạn 2 — Phương pháp finetune Qwen3-4B thành REM

> Ghi chép 27/08/2026. Mục tiêu: biến model đế (Qwen3-4B) thành REM — code agent
> nhẹ, có tool-calling, chạy trên máy. Chi phí: MIỄN PHÍ.

## ⚠️ Ràng buộc tài nguyên quyết định (đọc trước)
- **GitHub Actions free runner (ubuntu-latest) KHÔNG có GPU** → KHÔNG finetune QLoRA được
  trực tiếp (Qwen3-4B QLoRA cần ~6-8GB VRAM / GPU T4).
- **Nơi MIỄN PHÍ có GPU để finetune:**
  - **Google Colab free (T4 16GB)** — finetune QLoRA Qwen3-4B khả thi (~10-15 phút, nhiều
    repo Unsloth xác nhận).
  - **Kaggle (free T4/P100 16GB, ~30h GPU/tuần)** — tương tự Colab.
- **GitHub Actions free DÙNG ĐƯỢC cho:** chuẩn bị dataset, chạy smoke-test, **build GGUF**
  từ model merged, **benchmark**, lưu artifact (qua tập tin release).
- → Kiến trúc: finetune ở Colab/Kaggle (free), đưa GGUF về GitHub Actions để build/verify
  và release asset, máy tải về chạy.

## Phương pháp finetune đã chọn: QLoRA + Unsloth
- **QLoRA**: giữ model 4-bit (NF4), chỉ train adapter LoRA (r=16-32, ~1-2% tham số) →
  giảm VRAM ~70%, Qwen3-4B fit T4.
- **Unsloth**: nhanh hơn 2-5x + ít RAM hơn PEFT thường; hỗ trợ Qwen. Tải về là
  `unsloth/Qwen3-4B-bnb-4bit` (hoặc `unsloth/Qwen3-4B-unsloth-bnb-4bit`).
- Các repo đã validate Qwen3-4B QLoRA trên T4 / 8GB VRAM:
  - `techwithsergiu/qwen-qlora-train` (Qwen3/Qwen3.5, tool-aware, CPU merge → GGUF).
  - `cw1997/fine-tuning-playground` (transformers+peft+trl, ChatML/Alpaca, thinking mode).
  - `dupuis1212/finetune-prod-labs` (toàn pipeline: data→SFT→LoRA/QLoRA→DPO→merge→GGUF→Hub,
    Apache-2.0, chạy free Colab/Kaggle T4). — **KHỐI THAM KHẢO tốt.**
  - `Rohityalavarthy/qwen3-finetune` (Unsloth QLoRA Qwen3-4B, r=32, target 7 modules,
    ~3.55GB footprint).

## Siêu tham số khởi điểm (Qwen3-4B QLoRA, T4)
- `max_seq_length`: 5120 (đủ cho agent/tool schema; có tham số `--truncation` bảo vệ system+tool)
- `load_in_4bit: true`, dtype bfloat16/auto
- `r: 16` (có thể 32 nếu muốn), `lora_alpha: 32`, `dropout: 0`
- `target_modules`: q_proj,k_proj,v_proj,o_proj,gate_proj,up_proj,down_proj (7 modules)
- `per_device_batch_size: 1`, `grad_accum: 8`, `lr: 2e-4`, epochs ~1-3 (dataset nhỏ)
- Optimizer `adamw_8bit`, gradient checkpointing unsloth

## Dataset cho REM (SFT — kiểu agent/tool-call + sửa code)
Nguồn miễn phí phù hợp:
- **Tool-call / agentic**: các dataset hàm-calling (gô 60K Qwen3 tool-call) để dạy đúng chat
  template + tool cú pháp Hermes/Qwen. Giữ system prompt + tool schemas được bảo vệ bởi truncation.
- **Sửa code / SFT**: dataset instruct nhỏ về task code (tương tự Alpaca/OpenMath/FineTome style).
- **Dữ liệu riêng REM (tuỳ chọn)**: hội thoại "REM-style": trả lời ngắn gọn, đúng trọng tâm,
  an toàn, tiếng Việt + code — để tạo cá tính thương hiệu riêng.
- Format: dùng đúng `apply_chat_template` của Qwen3 (ChatML) — không tự bịa khung.

## Pipeline cuối REM (thiết kế đề xuất)
```
[Colab/Kaggle free T4]              [GitHub Actions free]               [Máy user]
 data + Qwen3-4B bnb-4bit     →  GGUF build/verify benchmark      →  llama-server + Pi
   → QLoRA finetune                → release asset (recovery.img      → script rem
   → merge fp16 → GGUF               kiểu oppo-a5s)                        chạy agent
```
- GGUF build (llama.cpp) có thể chạy ngay trong Colab sau merge, hoặc ở GitHub Actions (CPU OK).
- Release asset GGUF trên GitHub → máy tải qua `ghdl`.

## TODO tiếp theo
- [ ] Chuẩn bị dataset (đóng gói tool-call + instruct + dữ liệu "REM" tiếng Việt) trong repo.
- [ ] Viết notebook/workflow finetune (Unsloth QLoRA Qwen3-4B) cho Colab/Kaggle free.
- [ ] Viết workflow GitHub Actions: smoke-test dataset, bước build GGUF + release asset.
- [ ] Chạy finetune thật → xuất GGUF → release.
- [ ] Script `rem` (llama-server + Pi/llama-agent) trên máy + benchmark HumanEval nhỏ.

## Nguồn
- Unsloth: unsloth.ai · github.com/unslothai/unsloth · docs.unsloth.ai
- Axolotl: github.com/SlimeQ/axolotl
- fine-tuning-playground (QLoRA Qwen3/3.5): github.com/cw1997/fine-tuning-playground
- qwen-qlora-train (Qwen3 QLoRA tool-aware): github.com/techwithsergiu/qwen-qlora-train
- finetune-prod-labs (pipeline đầy đủ, Apache-2.0, free T4): github.com/dupuis1212/finetune-prod-labs
- So sánh Unsloth/Axolotl/torchtune 2026: contracollective.com/blog/...
