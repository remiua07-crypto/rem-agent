# REM — AI code agent nhẹ & mạnh

**REM** là một AI code agent (đại lý lập trình tự động) được xây dựng theo
phương pháp **tổng hợp mã nguồn mở**: khảo sát + chọn lọc model/runtime/harness
mã nguồn mở tốt nhất, gộp lại và tinh chỉnh thành một sản phẩm có **thương hiệu
riêng: REM**.

## Mục tiêu
- **Nhẹ & mạnh**: chạy được trên máy cấu hình thấp (CPU i3-4005U, RAM 7.7GB,
  không GPU rời) — nghĩa là chạy **hoàn toàn bằng CPU**.
- **Code agent**: AI tự đọc/sửa lỗi/viết code trong repo, có thể chạy lệnh.
- **Chạy offline**: không phụ thuộc mạng/API trả phí khi chạy trên máy.

## Ràng buộc phần cứng (máy chạy)
| Thành phần | Giá trị | Ảnh hưởng |
|---|---|---|
| CPU | Intel i3-4005U (2C/4T, 1.7GHz, AVX2/FMA) | LLM chạy CPU, tốc độ thấp (~5-15 tok/s) |
| RAM | 7.7GB (giành riêng ~3-4GB khi chạy) | Giới hạn model ≤~4B params (Q4_K_M) |
| GPU | Intel HD 4400 (tích hợp) | Không dùng được cho LLM |
| Disk | trống ~400GB | Thoải mái lưu model |

## Cách làm việc
- **Không build/train trên máy local** (máy quá yếu, từng treo). Mọi việc nặng:
  build, huấn luyện, benchmark → chạy trên **GitHub Actions cloud**.
- Chi tiết tiến trình: xem [`NOTES.md`](NOTES.md).

## Cấu trúc dự án (dự kiến)
```
rem-agent/
├── NOTES.md          # Nhật ký tiến trình, quyết định, kết quả nghiên cứu
├── docs/             # Tài liệu nghiên cứu khảo sát
├── rem/              # Script chạy agent REM trên máy
├── model/            # Cấu hình/chuẩn bị model đế + dữ liệu finetune
└── .github/workflows # Build/train/benchmark tự động trên cloud
```
