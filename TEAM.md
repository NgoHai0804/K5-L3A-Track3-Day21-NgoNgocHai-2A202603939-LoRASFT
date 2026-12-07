# LAB 21 · Nhóm

Tên nhóm: bài cá nhân (nhóm 1 người) · Lớp: L3A · Repo: K5-L3A-Track3-Day21-NgoNgocHai-2A202603939-LoRASFT

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | Ngô Ngọc Hải (bài cá nhân) | 2A202603939 | làm toàn bộ CP1–CP4 | chưa |

# Cá nhân

Mỗi thành viên có một mục, đặt tên theo mẫu `## HoVaTen-MSSV` (không dấu).

## NgoNgocHai-2A202603939

- Checkpoint đã làm: CP1, CP2, CP3, CP4
- Đã làm gì: dựng và chạy đường tự do trên `examples/free/orders.jsonl` (tách train/dev theo group), audit mask trước khi train, train LoRA `free-lora` trên CPU (Windows), so sánh base (prompt few tốt nhất) với adapted trên cùng 30 dev item, và export GGUF (f16/Q8_0/Q4_K_M) bằng llama.cpp trong WSL rồi chạy lại dev slice để kiểm tra round-trip.
- Đóng góp: 100%
