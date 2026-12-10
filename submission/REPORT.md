# LAB 21 · Báo cáo (1 trang)

Nhóm: Ngô Ngọc Hải · Máy: CPU (Windows + WSL Ubuntu cho llama.cpp) · Adapter: live do tôi train (`adapters/free-lora`)
Đường: tự do — dữ liệu của tôi (`examples/free/orders.jsonl` → `data/custom/`) · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-NgoNgocHai-2A202603939-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: không host — file nằm trong working tree (`adapters/free-lora`, `out/custom-{f16,Q8_0,Q4_K_M}.gguf`), `.gitignore` loại vì nặng · Công cụ AI đã dùng: Claude (Kilo)

## 1 · Mask audit
Loss chỉ rơi vào **câu trả lời cuối cùng** của model: đúng phần JSON đáp án + token kết thúc `<|im_end|>` (37/122 token ở dòng mẫu; ~30.8% trên toàn tập). System prompt và tin nhắn người dùng chỉ là context, model đọc nhưng không bị chấm. Dữ liệu đường tự do không có lượt tool nên không observation nào mang loss; benchmark held-out thật (overlap exact/near/group = 0/0/0).

## 2 · Train
Config: r=16, α=32, target all-linear, lr 2e-4, 1 epoch · rows: 210 · thời gian: ~27 phút (CPU, batch 1).
Loss tụt rất nhanh (về ~0.0001) vì tập nhỏ và dễ, nhưng **loss thấp không nói model làm đúng task** — nó chỉ nói model khớp đúng câu trả lời trong train. Phải sang bước 3 đo pass^k trên dev mới biết.

## 3 · Base vs adapted trên cùng dev benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.90 | 427 |
| adapted | zero | 0.93 | 129 |
| regression: contract còn lại (LogiX SQL) | base → adapted | 0.17 → 0.00 | |

Kết luận: LoRA thắng prompt few-shot mạnh nhất của base (0.93 vs 0.90) và tiết kiệm token rõ rệt (129 vs 427 token / item giải được, vì không cần nhét 4 ví dụ vào prompt). Đổi lại, contract **không được train** (SQL) tụt từ 0.17 xuống 0.00 — adapter ghi đè hành vi cũ, đúng như kỳ vọng khi chỉ train một contract.

## 4 · Export
Đã export và **chạy lại thật**: merge → `convert_hf_to_gguf.py` (f16) → `llama-quantize` (Q8_0, Q4_K_M) → `llama-server --jinja` → chạy lại 30 dev item (đúng cùng `task_ids` với bước 3).

| file | MB | pass^1 | pass^k |
|---|---|---|---|
| trước export (HF) | — | 0.93 | 0.93 |
| custom-f16.gguf | 1198.2 | 0.94 | 0.93 |
| custom-Q8_0.gguf | 639.4 | 0.94 | 0.93 |
| custom-Q4_K_M.gguf | 396.7 | 0.94 | 0.93 |

Quantize (Q8_0, Q4_K_M) **không làm mất điểm**: pass^k giữ nguyên 0.93 trên cùng dev slice (`same_task_ids = true`). Chat template nằm trong GGUF (`template_in_gguf = true`) nên `llama-server --jinja` áp đúng template khi chạy lại.
Ghi chú kỹ thuật: llama.cpp bị Windows Application Control policy chặn chạy trực tiếp, nên phần quantize + serve chạy trong **WSL (Ubuntu)**; driver eval vẫn chạy trên Python của repo.

## 5 · Điều chúng tôi chưa chắc
Dataset tự sinh nhỏ và rất "sạch" (240 ví dụ, dev chỉ 30 item), nên 0.93 so với 0.90 là khoảng cách nhỏ trên một mẫu nhỏ — chưa chắc giữ nguyên nếu mở rộng dữ liệu. Chỉ chạy k=3, một seed, một lần train; chưa quét rank/learning rate. Scorer `json` có điểm mù (số vs chuỗi, cho phép key thừa) như đã ghi ở `DATA_CARD.md`. Adapter/GGUF để trong working tree (không commit vì nặng), không host link.
