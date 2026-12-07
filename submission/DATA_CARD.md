# Data card · đường tự do

## Dữ liệu train
- Nguồn: tự sinh bằng `examples/free/make_orders.py` (mọi tin nhắn sinh từ template; không có khách/shop/địa chỉ thật), seed 21.
- License, quyền dùng: dữ liệu synthetic do repo lab cung cấp sẵn (`examples/free/`), dùng tự do trong phạm vi lab.
- Số example → số row: 240 → 210 · token p50 / p95: 121 / 127 · share được tính loss: 30.8%
- Đã làm sạch gì, bỏ gì, vì sao: tách theo `group` (= template × sản phẩm) để paraphrase của cùng một mẫu không vắt qua train/dev; giữ 15% số nhóm làm dev. 240 ví dụ → 210 row train (mỗi ví dụ một lượt assistant); 0 dòng bị bỏ vì không dòng nào vượt `--max-length`.

## Benchmark
- Đo cái gì, vì sao quan trọng: trích đơn hàng từ tin nhắn tiếng Việt thành đúng **một JSON** `{"san_pham", "so_luong", "tinh", "giao_nhanh"}`. Đây là dạng "structured extraction" điển hình của trợ lý vận hành và là thứ dễ chấm tự động, khách quan.
- Nguồn và số item: 30 item (`data/custom/dev.jsonl`) · scorer: `json` · ngưỡng PASS: 1.0 (mọi key của reference phải khớp).
- Vì sao benchmark là held-out: các item được tách theo `group` **trước khi train**, nên paraphrase của cùng template nằm một phía; overlap exact / near / group = 0 / 0 / 0.
- Scorer có thể sai ở đâu (đúng mà bị chấm sai, sai mà vẫn qua): scorer `json` so từng key của reference (cho phép key thừa), chuẩn hoá hoa/thường và khoảng trắng. Nó có thể **cho qua** một đáp án thừa key hoặc đúng nội dung nhưng định dạng số/chuỗi khác; và có thể **chấm sai** nếu model trả số dạng chuỗi `"4"` thay vì `4` (coi là không khớp dù về nghĩa đúng). Đây là điểm mù cần lưu ý khi đọc kết quả.

## Regression
- Đo thứ gì không được train: contract **text-to-SQL của LogiX** (adapter free chỉ train trên dữ liệu orders, không hề thấy schema/SQL LogiX). Kết quả: base 0.13 → adapted 0.00.
