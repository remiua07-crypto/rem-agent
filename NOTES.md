# REM — Nhật ký tiến trình

> Ghi chú lâu dài cho dự án **REM** — AI code agent nhẹ & mạnh cho máy cấu hình thấp.
> Nguyên tắc: **không build/train local** (máy yếu) → dùng GitHub Actions cloud.
> Dự án nghiên cứu lâu dài (nhiều tuần - nhiều tháng), mỗi phiên làm việc thêm vào đây.

## Phiên 0 — Khởi động dự án (27/08/2026)

### Quyết định từ người dùng
- Hướng xây **REM**: **tổng hợp mã nguồn mở** (khảo sát model/codebase mở, chọn đế,
  gộp + tinh chỉnh thành thương hiệu REM). Không train từ zero (tốn, không khả thi quota free).
- Loại AI: **AI code agent**.
- Ngân sách: **chỉ dùng miễn phí** (GitHub Actions quota + model/inference free).
- Máy: dành riêng tài nguyên khi chạy (đóng app khác, lúc máy rảnh).
- Repo: `remiua07-crypto/rem-agent` (public, main) — **đã tạo**.

### Ràng buộc phần cứng (đã đo thực tế)
- CPU: Intel i3-4005U (2 nhân/4 luồng, 1.7GHz), có **AVX2 + FMA** → chạy được llama.cpp bản CPU.
- RAM: 7.7GB (đang bận ~4.3GB; khi chạy REM giành riêng ~3-4GB) + swap 11GB.
- GPU: Intel HD 4400 tích hợp — KHÔNG dùng được cho LLM.
- Disk: trống ~400GB.
- Kết luận: model tối đa thực tế ~ **4B params, lượng tử Q4_K_M** (~3GB), tốc độ ~5-15 tok/s.
- Các agent mạnh hiện nay (Qwen 3.6-27B/35B-A3B) cần GPU 16-24GB → **không chạy được** trên máy này.

### Công cụ môi trường
- Proxy VPN: HTTP 127.0.0.1:1090 / SOCKS5 127.0.0.1:1091 (xray failover).
- Token GitHub: dùng qua proxy. Repo remote sẽ dùng URL có token.

## Phiên 1 — XONG GIAI ĐOẠN 1 (nghiên cứu khảo sát) (27/08/2026)
Chi tiết đầy đủ: `docs/ghai-doan-1-khao-sat.md`. Tóm tắt:

### Hiện thực phải nắm
- **4B = "sàn" của tool-calling đa bước đáng tin, sàn không phải đất vững.**
  Trên CPU i3-4005U yếu, REM = trợ lý sửa file/task 1-2 bước, offline. KHÔNG phải
  agent tự động hoàn hảo (Claude Code kiểu cần GPU 24GB).

### Combo đề xuất (kết luận nghiên cứu)
- **Runtime**: llama.cpp / **llama-server** (`--jinja` BẮT BUỘC cho tool-calling,
  `--ctx-size ≥16384`, `-t 4`). Nhẹ nhất, tốt nhất CPU.
- **Model**: **Qwen3-4B-Instruct Q4_K_M (~2.5-3GB)** — tool-calling tốt nhất cỡ 4B.
  (Test thêm `Qwen3-4B-toolcalling` nếu tool-call kém.) Dưới 4B không đáng cho agent thật.
- **Harness (khung agent)**: **Pi (pi-coding-agent)** — hệ prompt NGẮN NHẤT + 4 tool,
  phù hợp nhất model nhỏ. Backup: **llama-agent** (single binary cực nhẹ), **Aider**.
  TRÁNH: OpenCode (prompt 10k tok + nghi gọi mạng đặt tên session = phá offline), Cline/Roo,
  Open WebUI, Claude Code/Codex local.

### TODO tiếp theo
- [ ] Giai đoạn 2 — Chọn đế Qwen3-4B + finetune (LoRA/QLoRA) thành REM trên GitHub Actions
      (quota free). Nghiên cứu phương pháp finetune nhẹ + dataset hội thoại/fix-code.
- [ ] Giai đoạn 3 — Script `rem` (bootstrap llama-server + Pi/llama-agent) chạy trên máy.
- [ ] (Sau) Test benchmark thật trên máy: tốc độ tok/s, HumanEval nhỏ.
