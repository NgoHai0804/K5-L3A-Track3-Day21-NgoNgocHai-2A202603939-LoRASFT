# Mask audit · đường tự do · examples/free/orders.jsonl · row ord-0000

Người dùng: cho e đặt bốn cái giày chạy nha, địa chỉ Hải Phòng. giao thường là được

## Phần được tính loss (37 / 122 token)

```text
{"san_pham": "giày chạy", "so_luong": 4, "tinh": "Hải Phòng", "giao_nhanh": false}<|im_end|>
```

## Phần chỉ là context (trích)

```text
<|im_start|>system
Trích đơn hàng từ tin nhắn thành đúng một JSON: {"san_pham": str, "so_luong": int, "tinh": str, "giao_nhanh": bool}. Không giải thích.<|im_end|>
<|im_start|>user
cho e đặt bốn cái giày chạy nha, địa chỉ Hải Phòng. giao thường là được<|im_end|>
<|im_start|>assistant
<think>

</think>

```

| Kiểm tra | Kết quả |
|---|---|
| examples → rows | 210 → 210 (mask last) |
| tokens per row (p50 / p95 / max) | 121 / 127 / 130 |
| supervised share of all tokens | 30.8% |
| tool results supervised? | False |
| benchmark | 30 items · scorer json |
| overlap train ↔ bench (exact / near / same group) | 0 / 0 / 0 |

## Nhận xét của bạn

Loss chỉ rơi vào **câu trả lời cuối cùng** của model — đúng phần JSON đáp án cộng token kết thúc `<|im_end|>` (37/122 token ở dòng mẫu, ~30.8% tính trên toàn bộ token của cả tập). Toàn bộ system prompt (định nghĩa format) và tin nhắn người dùng chỉ là **context**: model đọc để hiểu đề nhưng không bị chấm, nên nó không thể "học thuộc đề" mà phải học cách tự sinh JSON. Vì dữ liệu đường tự do này không có lượt `tool`, không có observation nào mang loss; nguyên tắc vẫn giữ nguyên — chỉ chấm phần model phải viết, không chấm "lời của thế giới". Ở dòng này chỉ có một lượt assistant nên `mask=last` và `mask=all-assistant` cho kết quả giống nhau; chúng chỉ khác khi một ví dụ có nhiều lượt assistant (LogiX tool-call), lúc đó `last` chỉ chấm quyết định cuối. Benchmark được tách theo `group` (15% số nhóm) nên là held-out thật: overlap exact / near / same-group = 0 / 0 / 0, tức không item nào của dev trùng hoặc gần trùng dữ liệu train.
