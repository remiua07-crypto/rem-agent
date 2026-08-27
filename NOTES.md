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

### TODO tiếp theo
- [ ] Giai đoạn 1 — Nghiên cứu khảo sát (chỉ đọc, không tốn quota):
  - Model nguồn mở nhỏ cho code: Qwen2.5-Coder (1.5/3/7B), Llama, DeepSeek-Coder, TinyLlama...
  - Runtime chạy CPU: llama.cpp / llama-server (bản CPU AVX2).
  - Agent harness mở chạy được với model local nhỏ: Aider, OpenCode, llama.cpp agent, llama-swap...
  - Xác định combo tối ưu nhất (model + runtime + harness) đúng giới hạn máy.
- [ ] Giai đoạn 2 — Chọn đế + tinh chỉnh thành REM trên GitHub Actions.
- [ ] Giai đoạn 3 — Script `rem` chạy agent trên máy.
