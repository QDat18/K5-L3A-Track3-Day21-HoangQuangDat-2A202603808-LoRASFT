# LAB 21 · Báo cáo (1 trang)

Nhóm: Hoàng Quang Đạt (cá nhân) · Máy: RTX 4050 Laptop GPU (6 GB VRAM, CUDA, bf16) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-HoangQuangDat-2A202603808-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1TyQnx6lwOYML-Ek9qYBiR6QkL9FualON?usp=drive_link · Công cụ AI đã dùng: Antigravity (hỗ trợ debug môi trường Windows/CUDA/kernels, chạy script và tổng hợp báo cáo theo số liệu từ `results/`)

## 1 · Mask audit
Ở mẫu `A-0002` (decision 3/4), chỉ có **37 / 1194 token (3.1%)** thuộc quyết định cuối `<tool_call>…</tool_call><|im_end|>` được tính loss; toàn bộ system prompt, câu hỏi user, các lượt tool trước, kết quả `<tool_response>` và phần `<think>` đều bị mask (`-100`). Kết quả từ tool (`tool result`) không bao giờ được tính loss vì đó là phản hồi từ môi trường/SQLite bên ngoài chứ không phải lời của model — train lên nó sẽ dạy model tự bịa observation. Việc tách mỗi quyết định thành một dòng đảm bảo prompt lúc inference luôn là prefix của text lúc train (`True`, thay vì `1/4` nếu render cả trajectory).

## 2 · Train
Config: `r=16`, `α=32`, `target_modules=all-linear`, `dropout=0.05`, `lr=2e-4`, `1 epoch`, `effective_batch=8`, `bf16` · rows: 1040 (từ 1058 đọc vào → 782 sau lọc verdict → 727 trajectory sau khử trùng; `34,400 / 1,118,648` supervised tokens = 3.08%) · thời gian: 17.7 phút (`1064.4s`, 130 steps, 10,092,544 / 606,142,464 trainable params = 1.67%).
Train loss giảm đều từ `0.6804` (step 5) xuống `0.0057` (step 130), cho thấy model khớp tốt phân phối quyết định trên tập train, nhưng loss giảm không đảm bảo model gọi đúng tool trong môi trường thực tế đa lượt nên chỉ dùng kết quả eval trên dev ở bước 3 để kết luận.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 (0.2667) | 13172 |
| adapted | zero | 0.97 (0.9667) | 3426 |
| regression: contract còn lại (SQL) | base → adapted (few) | 0.1667 → 0.3500 (+0.1833) | 1746 → 1239 |

Kết luận: LoRA SFT trên `Qwen3-0.6B` **thắng áp đảo** prompt tốt nhất của base (`few-shot`) trên Contract A (`tool`): `pass^3` tăng từ **0.27 → 0.97** (`pass^1`: `0.30 → 0.99`), đồng thời giảm lượng token tiêu thụ cho mỗi task giải được gần **3.8×** (`13,172 → 3,426` tokens/solved) do không còn cần 4 ví dụ few-shot dài trong prompt (`1,919 → 1,055` prompt tok/call). Trên Contract B (`sql`, không được train), adapter không những không gây regression mà còn cải thiện từ `0.1667 → 0.3500` (tỉ lệ đúng format SQL tăng từ `0.69 → 0.99`).

## 4 · Export
Đánh giá trên dev slice `--limit 30` (`k=3`):

| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 30 task) | — | 1.00 |
| `n21-f16.gguf` | 1198.2 | 1.00 |
| `n21-Q8_0.gguf` | 639.4 | 1.00 |
| `n21-Q4_K_M.gguf` | 396.7 | 0.80 (`pass^1`: 0.8667) |

Export sang `f16` và quantize `Q8_0` giữ nguyên hoàn toàn chất lượng (`pass^3 = 1.00`, format `1.00`) và giảm được kích thước gần một nửa (`639.4 MB`); khi nén mạnh hơn xuống `Q4_K_M` (`396.7 MB`), `pass^3` giảm từ `1.00 → 0.80` do nhiễu lượng tử hoá 4-bit trên model cỡ nhỏ 0.6B. Chat template đã được lưu đúng bên trong file GGUF (`template_in_gguf: true`, 4168 ký tự).

## 5 · Điều chúng tôi chưa chắc
- Đánh giá bước 4 chỉ chạy trên 30 dev tasks đầu tiên (`--limit 30`) với `llama-server` trên CPU (`gpu_layers=0`), còn bước 3 chạy trên toàn bộ 60 dev tasks/contract với `k=3` và một seed duy nhất (`seed=21` lúc train).
- Dữ liệu LogiX-VN là synthetic với tập 6 tool cố định; kết quả có thể khác nếu chuyển sang schema mở hoặc tập dữ liệu thật ngoài phân phối.
- Để chạy được trên Windows với driver NVIDIA `537.70` (CUDA 12.2) và `transformers==5.26.0`, đã truyền `use_kernels=False` để tránh nạp `liger-kernels` (yêu cầu `triton` trên Linux) và bổ sung hỗ trợ tải binary `llama.cpp b12977` cho Windows trong `labkit/export.py`.
