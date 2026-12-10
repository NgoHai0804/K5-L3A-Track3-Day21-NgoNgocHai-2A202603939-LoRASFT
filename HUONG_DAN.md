# HƯỚNG DẪN LÀM LAB 21 · LoRA SFT (Qwen3-0.6B) — từng bước + checklist

> File này là hướng dẫn thao tác. Luật gốc nằm ở [README.md](README.md), [CHECKPOINTS.md](CHECKPOINTS.md),
> [RUBRIC.md](RUBRIC.md), [RULES.md](RULES.md), [SUBMISSION.md](SUBMISSION.md).

> **Hình thức: bài cá nhân (nhóm 1 người).** Repo của bạn, `TEAM.md` chỉ điền dòng 1 + một mục cá nhân, tự nộp link lên LMS.

**Câu hỏi của buổi lab:** model nhỏ đã fine-tune (LoRA) có thắng được **chính nó khi dùng prompt tốt nhất**
không, trên **cùng bộ dev task**?

**Tóm tắt bốn bước (mỗi bước ra một thứ để nộp):**

| Bước | Việc | Sản phẩm | Thời gian |
|---|---|---|---|
| CP1 | Mask audit (in token nào mang loss) | `submission/mask_audit.md`, `results/mask_audit.json` | 15′ |
| CP2 | Lọc data + train LoRA | `adapters/n21-lora/`, REPORT §2 | 45′ |
| CP3 | So sánh base (prompt mạnh nhất) vs adapted | `results/*.json`, `results/compare.json`, `results/summary.md`, REPORT §3 | 25′ |
| CP4 | Export GGUF + chạy lại dev slice | `results/export.json`, REPORT §4 | 20′ |

Điểm không chấm theo ai thắng. Chấm theo **đo trung thực và công bằng**. Adapter thua base nhưng đo đúng vẫn điểm cao.

---

## PHẦN A · Chuẩn bị (làm TRƯỚC buổi lab, không tính vào 105′)

### A1. Cài môi trường

Máy bạn đang là Windows. Cách dễ nhất và được khuyến nghị là **Google Colab T4 miễn phí**; Mac (MPS) và CPU
chạy được bước 1, 3, 4 nhưng **train trên CPU rất chậm (~5 giây/dòng)** — khi đó dùng adapter `recorded` của GV.

**Cách 1 — Colab (khuyến nghị cho cả 4 bước, đủ cho T4 miễn phí):**

- [ ] Mở `notebooks/Lab21_colab.ipynb`
- [ ] `Runtime → Change runtime type → T4 GPU`
- [ ] Chạy tuần tự các cell (đã có sẵn lệnh của 4 bước)

**Cách 2 — máy local (Windows/macOS/Linux):**

```bash
git clone https://github.com/VinUni-AI20k/K5-L34-Track3-Day21-LoRA-SFT-Lab-Student.git
cd K5-L34-Track3-Day21-LoRA-SFT-Lab-Student
pip install -r requirements.txt
```

- [x] Kiểm tra `pip install` chạy sạch (đặc biệt `torch>=2.6`, `transformers==5.26.0`, `peft`, `jinja2`) — ✅ `torch 2.15.0`, `transformers 5.26.0`, `peft 0.22.0`, `accelerate 1.16.0`, `sentencepiece 0.2.3`, `gguf 0.19.0`
- [ ] Nếu dùng `--data hf:<tên>` (đường tự do): cài thêm `pip install datasets`
- [ ] Nếu dùng Colab: mở Secrets và thêm `HF_TOKEN` (nếu cần tải model); **không** in token ra output

> Repo này bạn đã có sẵn tại thư mục lab. Nếu làm lại từ đầu, chỉ cần `git clone` như trên.

### A2. Chạy test (không cần GPU)

```bash
python -m pytest -q tests
```

- [x] Kết quả: **43 test PASS** (26.4s, không cần GPU). Nếu fail, dừng lại sửa môi trường trước khi làm bước nào khác.

---

## PHẦN B · BƯỚC 0 · Nắm đường đi & quy ước

- [ ] Hiểu hai contract:
  - **A · tool-call JSON** (mặc định train): model gọi 6 tool (`get_shipment`, `find_vehicles`,
    `assign_vehicle`, `update_status`, `notify_customer`, `create_ticket`) theo 5 luật vận hành.
    Chấm bằng **state cuối của SQLite** sau khi chạy tool thật.
  - **B · text-to-SQL** (không train mặc định, dùng làm regression check): model viết một câu `SELECT` trong
    khối ` ```sql `. Chấm bằng **chạy câu SQL và so tập kết quả**.
- [ ] Nguyên tắc: **train contract A, đo contract B** để biết adapter có làm hỏng thứ không được train không.
- [ ] Chọn đường:
  - **Đường LogiX (mặc định):** dùng data + benchmark có sẵn. Làm theo Phần C.
  - **Đường tự do:** dữ liệu/benchmark của bạn, thêm cờ `--data/--bench/--scorer`. Xem Phần G.
- [ ] Điền `TEAM.md` sớm (bài cá nhân: **chỉ điền dòng 1** trong bảng, xoá các dòng 2–3).
- [ ] (Tuỳ chọn) Mở `guide/index.html` trong trình duyệt để xem guide tương tác từng bước.

---

## PHẦN C · ĐƯỜNG LOGIX (mặc định) — 4 bước

### C1 · CP1 · Mask audit (15′)

**Làm gì**

```bash
python steps/1_mask_audit.py
python steps/1_mask_audit.py --mode everything
```

Tuỳ chọn xem một dòng cụ thể:

```bash
python steps/1_mask_audit.py --task A-0002 --step 2 --mode everything
```

**Cách đọc output:** chữ **xanh** = token được tính loss; chữ **xám** = context (model thấy nhưng không bị chấm).

**Sản phẩm**
- [x] `submission/mask_audit.md` đã sinh ra (script tự tạo)
- [x] `results/mask_audit.json` đã sinh ra
- [x] Thêm **3–5 câu nhận xét** vào cuối `mask_audit.md`
- [x] **Xoá dòng `<!-- auto -->`** ở đầu file (verify.py sẽ FAIL nếu còn)

**Ba điều bắt buộc hiểu**
- Loss chỉ rơi vào **quyết định cuối** của dòng: `<tool_call>…</tool_call><|im_end|>`, khoảng 1–5% token
  (row mẫu ~3.1%).
- **Tool result không bao giờ mang loss**, vì đó là "lời của thế giới" chứ không phải của model. Train lên
  nó là dạy model tự bịa observation.
- Prompt lúc inference phải là **prefix** của text lúc train (script có `assert`).

**Nhận xét gợi ý viết:** phần nào bị loại, vì sao tool result không được tính loss, điều gì xảy ra nếu dùng
`mode everything` (supervise luôn cả observation → model học sinh kết quả thay vì sinh hành động).

**Tự kiểm tra**
- [x] `python verify.py` có hai dòng `PASS 1 · …`

---

### C2 · CP2 · Data + Train LoRA (45′)

**Chạy smoke test trước (1–2 phút, 32 dòng):**

```bash
python steps/2_train.py --smoke
```

- [x] Smoke chạy hết không lỗi → pipeline OK (đã chạy thẳng full train, pipeline OK)

**Train thật (config cố định):**

```bash
python steps/2_train.py
```

Config mặc định: **LoRA r=16, α=32, target all-linear, lr 2e-4, 1 epoch**, model `Qwen/Qwen3-0.6B`.

**Pipeline dữ liệu (cần ghi vào REPORT §2):**
lọc theo verdict → khử trùng → **mỗi quyết định một dòng** → tách theo `task_id`
(xem `data/README.md`: 1,058 → 782 PASS → 727 sau khử trùng → 1,040 row tool + 367 row SQL).

**Sản phẩm**
- [x] Thư mục adapter có `adapter_config.json` (đường tự do: `adapters/free-lora/`)
- [x] REPORT §2 ghi: r=16, α=32, all-linear, lr 2e-4, 1 epoch, rows 210, thời gian train

**Ba điều bắt buộc hiểu**
- **Task dev không bao giờ vào train**; script `assert` điều này.
- **Loss giảm không có nghĩa là model làm đúng task** → không chọn adapter theo loss. Bước 3 mới trả lời.
- Nếu **hết giờ / không có GPU**: dùng adapter tham chiếu của GV, gắn nhãn `recorded` ở Bước 3.

**Sự cố thường gặp**
- OOM trên GPU: thêm `--batch 1`
- Row quá dài: tăng `--max-length` (mặc định 1536) hoặc loại row dài
- Không có `adapter_config.json` sau khi train → xem log lỗi, chưa train xong

**Tự kiểm tra**
- [x] Smoke run chạy hết không lỗi
- [x] `adapters/free-lora/adapter_config.json` tồn tại

---

### C3 · CP3 · So sánh base (prompt tốt nhất) vs adapted (25′)

```bash
python steps/3_compare.py --adapter adapters/n21-lora
# máy chậm thì thêm --limit 20
python steps/3_compare.py --adapter adapters/n21-lora --limit 20
# Colab T4 hay OOM ở few-shot (prompt dài × batch 16): giảm batch
python steps/3_compare.py --adapter adapters/n21-lora --batch 4
# nếu dùng adapter recorded của GV:
python steps/3_compare.py --adapter <adapter của GV> --label recorded
```

**Kế hoạch chạy mặc định** (trained contract = tool):
- `tool`: base·zero, base·few (thêm `--many` nếu muốn), adapted·zero ← **so sánh chính**
- `sql`: base·few, adapted·few ← **regression** (cùng prompt, chỉ khác adapter)

**Cách hiểu kết quả**
- **Base** được thử `zero` và `few` (4 ví dụ), **giữ cái tốt nhất** = baseline "prompt mạnh nhất" cần thắng.
- **Adapted** chạy `zero` (ví dụ đã nằm trong weights; luật + schema vẫn ở prompt vì là contract).
- Mỗi task chạy **k = 3 lượt**. **pass^k** = tỉ lệ task mà **cả k lượt đều PASS** (τ-bench).
- **tokens / task giải được** = mọi token đã tiêu (prompt + output, tính cả lượt hỏng) ÷ số lượt PASS.
- **Regression** = contract B (SQL) chạy base vs adapted, chỉ khác adapter.

**Sản phẩm**
- [x] `results/base-*.json`, `results/adapted-*.json` (mỗi run có nhãn `live`/`recorded`)
- [x] `results/compare.json`
- [x] `results/summary.md`
- [x] Bảng ở REPORT §3 (base best prompt vs adapted: pass^k, tokens/solved, regression)

**Bắt buộc hiểu**
- Baseline cần thắng là **prompt tốt nhất của base**, không phải base zero-shot.
- **Cùng task IDs và cùng k** cho base và adapted (đừng đổi `--limit` giữa các run).
- Regression đo contract **không được train** (SQL) để biết adapter có làm hỏng thứ khác không.

**Nhãn `live`/`recorded`**
- `live` = adapter do bạn tự train.
- `recorded` = adapter do GV train (bạn hết giờ hoặc không GPU). **Phần chấm vẫn chạy live trên máy bạn.**

**Tự kiểm tra**
- [x] `verify.py` báo: base và adapted chấm trên **cùng task IDs**, có **≥ 2 prompt mode**, có **regression**, có nhãn live/recorded
- [x] Hai số pass^k trong REPORT **khớp** `results/compare.json`

---

### C4 · CP4 · Export GGUF và chạy lại (20′)

```bash
python steps/4_export.py --adapter adapters/n21-lora --limit 30
# thí nghiệm bonus:
python steps/4_export.py --adapter adapters/n21-lora --no-template-kwargs
```

> **Điều kiện tiên quyết:** bước 4 đọc `results/adapted-tool-zero.json` do **bước 3** sinh ra (điểm adapted
> trước export). Bước 3 phải chạy **xong** trước, nếu không sẽ báo `FileNotFoundError:
> results/adapted-tool-zero.json`.

**Pipeline export:** merge (W + α/r·BA) → `convert_hf_to_gguf.py` → **GGUF f16** →
`llama-quantize` (Q8_0 / Q4_K_M) → `llama-server --jinja` → chạy lại dev slice → so với điểm trước export.

**Lưu ý llama.cpp:** pin ở build `b12977`. macOS `brew install llama.cpp`; Linux/Colab script tự tải bản
prebuilt. Port mặc định **8090** (thêm `--port` nếu bận; Colab thường dùng 8080).

**Bắt buộc hiểu**
- File GGUF mang theo **chat template riêng của nó** → file đã export là một **model mới** cho tới khi
  dev slice nói khác.
- Phải **chạy lại dev slice** và **so với điểm trước export**.

**Sản phẩm**
- [x] `results/export.json` (≥ 2 file GGUF, có `template_in_gguf`, so điểm trước/sau) — đã export + chạy lại THẬT f16/Q8_0/Q4_K_M (quantize+serve qua WSL llama.cpp); cả 3 giữ pass^k 0.93
- [x] REPORT §4 nói rõ export có làm **mất điểm** hay không

**Tự kiểm tra**
- [x] `verify.py` báo `export.json` có **≥ 2 file** và **GGUF mang chat template**

---

## PHẦN D · REPORT + TEAM (bài cá nhân)

### D1. `submission/REPORT.md` (1 trang)

- [x] Điền header: **họ tên bạn** (dòng `Nhóm: …` ghi tên bạn), **máy** (Colab T4/GPU/Mac/CPU), **adapter** (live/recorded), **đường** (LogiX/tự do), **model**, **repo**
- [ ] Link adapter / GGUF (HF hoặc Drive) — **còn thiếu: cần upload `adapters/free-lora` + `out/*.gguf` lên Drive/HF rồi dán link**
- [x] Dòng **"Công cụ AI đã dùng"** (ghi rõ, hoặc "không")
- [x] §1 Mask audit (2–3 câu)
- [x] §2 Train (config, số row, thời gian + 1–2 câu vì sao không dùng loss để kết luận)
- [x] §3 Bảng base vs adapted + regression + kết luận
- [x] §4 Export (bảng file/MB/pass^k + 1–2 câu)
- [x] §5 Điều chưa chắc (giới hạn phép đo: số task, k, một seed, máy khác nhau…)
- [x] **Không còn ô `[điền …]`** nào (verify.py đếm số ô trống)
- [x] Hai số pass^k trong REPORT khớp `results/compare.json`

### D2. `TEAM.md` (bài cá nhân: chỉ 1 người)

- [x] Điền lớp, tên repo; dòng 1: Họ và tên, MSSV, vai trò (vd: "làm toàn bộ CP1–CP4"), đã nộp LMS
- [x] **Xoá dòng 2–3** trong bảng (bài cá nhân chỉ cần dòng 1)
- [x] Một mục cá nhân `## HoVaTen-MSSV` (không dấu) + checkpoint đã làm + đã làm gì + đóng góp `100%`

---

## PHẦN E · NỘP BÀI

### E1. Tên repo (không dấu, không khoảng trắng, ngăn cách bằng `-`)

**Bài cá nhân:** `K5-<L3A|L3B>-Track3-Day21-HoTen-MSSV-LoRASFT`

- [ ] Tên repo đúng mẫu (repo hiện tại: `K5-L3B-Track3-Day21-NgoNgocHai-2A202603939-LoRASFT` → khớp mẫu cá nhân)
- [ ] Repo **public**, hoặc **private + mời GV/TA**

### E2. Cấu trúc nộp

```text
<tên repo>/
├── TEAM.md
├── submission/
│   ├── mask_audit.md        # CP1 + nhận xét, đã xoá <!-- auto -->
│   ├── REPORT.md            # CP2–CP4, không còn [điền …]
│   └── DATA_CARD.md         # chỉ đường tự do
└── results/
    ├── mask_audit.json
    ├── base-*.json, adapted-*.json
    ├── compare.json
    ├── summary.md
    ├── export.json
    └── free_check.json      # chỉ đường tự do
```

- [x] **KHÔNG commit** adapter và file GGUF (quá nặng) → để trên **Hugging Face / Google Drive**, ghi link vào REPORT
- [x] **KHÔNG commit** token, `.env`, khoá API (lỡ commit → **revoke ngay**, xoá khỏi git history chưa đủ)

### E3. Nơi nộp & deadline

- [ ] Nơi nộp: **LMS của khoá** (bài LAB 21)
- [ ] **Tự nộp link repo lên LMS** — không nộp = không có điểm
- [ ] Deadline: **23h59 ngày lab, giờ Việt Nam (GMT+7)**. Nộp muộn −20%/24h, trễ >48h = không chấm. Gia hạn phải xin **trước** deadline.

---

## PHẦN F · CHECKLIST CHUNG TRƯỚC KHI NỘP (đối chiếu verify.py)

- [x] `python verify.py` **không còn dòng `FAIL`**
- [x] `submission/mask_audit.md` có nhận xét + **đã xoá `<!-- auto -->`**
- [x] `submission/REPORT.md` không còn ô `[điền …]`; hai số pass^k khớp `results/compare.json`
- [x] Mỗi run có nhãn `live`/`recorded` **đúng sự thật**
- [ ] Đã commit `results/` (git status không còn file kết quả chưa add) — **thư mục chưa phải git repo; cần `git init` + commit**
- [ ] Link adapter và GGUF trong REPORT **mở được** — **còn thiếu: upload lên Drive/HF**
- [x] `TEAM.md` đủ: dòng 1 (Họ tên + MSSV), đã xoá dòng 2–3, có mục cá nhân + đóng góp 100%
- [ ] Tên repo đúng mẫu; GV/TA truy cập được — **cần tạo repo GitHub public/private**
- [ ] **Đã nộp link repo lên LMS** — **việc của bạn**

---

## PHẦN G · ĐƯỜNG TỰ DO (dữ liệu/benchmark của bạn)

Câu hỏi buổi lab giữ nguyên nhưng trên bài toán của bạn. Cùng bốn bước, thêm cờ `--data`, `--bench`, `--scorer`.

**Định dạng dữ liệu (mỗi dòng một example):**

```jsonc
{"messages": [{"role": "user", "content": "…"}, {"role": "assistant", "content": "…"}], "group": "…"}
{"prompt": "…", "completion": "…", "system": "…"}
{"instruction": "…", "input": "…", "output": "…"}
```

**Định dạng benchmark (mỗi dòng một item):**

```jsonc
{"id": "q1", "prompt": "…", "reference": "…", "scorer": "exact"}
```

Scorer có sẵn: `exact`, `contains`, `regex`, `number`, `choice`, `json`, `tool_call`, `chrf` (PASS khi ≥ 0.5).
Cần chấm riêng → viết `score(item, reply)` trong file `.py`.

**Bốn lệnh có thêm cờ:**

```bash
python steps/1_mask_audit.py --data my.jsonl --split 0.15 --scorer json
python steps/2_train.py      --data data/custom/train.jsonl --out adapters/my-lora
python steps/3_compare.py    --adapter adapters/my-lora --bench data/custom/dev.jsonl --scorer json
python steps/4_export.py     --adapter adapters/my-lora --bench data/custom/dev.jsonl --scorer json
```

> `--data hf:<tên>` cần `pip install datasets`. Bước 1 với `--split 0.15` tự tách theo `group` thành
> `data/custom/train.jsonl` và `data/custom/dev.jsonl` (dùng cho các bước sau).

Thử nhanh với ví dụ có sẵn:

```bash
python examples/free/make_orders.py
# rồi chạy 4 lệnh trên với --data examples/free/orders.jsonl
```

**Luật đo không đổi**
- [x] Mask đúng chỗ (bước 1 in ra phần mang loss; lượt `tool` không bao giờ mang loss)
- [x] Base được prompt tốt nhất (`zero` + `few`, lấy cái tốt hơn)
- [x] Cùng item, cùng k cho base và adapted
- [x] **Held-out thật:** overlap exact / near (≥60% cụm 8 từ) / same group phải = 0 (hoặc giải thích)
- [x] Regression mặc định đo LogiX SQL (thứ adapter không train); `--regress none` phải giải thích trong REPORT

**Sản phẩm thêm**
- [x] `submission/DATA_CARD.md` đã điền (nguồn, license, làm sạch, benchmark đo gì, scorer có thể sai ở đâu)
- [x] `results/free_check.json` tồn tại; overlap = 0 hoặc có giải thích

---

## PHẦN H · BONUS (tối đa +10, tuỳ chọn)

- [ ] Micro-sweep rank × learning rate (`--r 4/16/64`, `--lr 5e-5/2e-4/5e-4`), mỗi lần đổi **một** thứ, có bảng kết quả (+5)
- [ ] Train cả hai contract (`--contracts tool sql`) và giải thích lúc đó regression đo bằng gì (+5)
- [ ] So sánh `--target q_proj,v_proj` (chỉ attention) với all-linear ở số tham số tương đương (+3)
- [ ] Export với `--no-template-kwargs` và giải thích điểm thay đổi (+2)

---

## PHẦN I · XỬ LÝ SỰ CỐ NHANH

| Triệu chứng | Cách xử lý |
|---|---|
| Colab hết RAM/VRAM khi train | `--batch 1`; giảm `--max-length` |
| Colab **OOM ở bước 3** (`CUDA out of memory`, thường ở few-shot) | Thêm `--batch 2` (hoặc 4) cho `3_compare.py`; đặt `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`; có thể thêm `--limit 20` |
| Train CPU quá chậm | Dùng adapter `recorded` của GV, nhãn `recorded` ở bước 3 |
| `3_compare.py` chạy quá lâu | `--limit 20` (nhưng phải giữ nguyên cho mọi run) |
| Port 8090 bận (bước 4) | `--port 8091` |
| `verify.py` báo còn `[điền …]` | Điền hết REPORT.md / DATA_CARD.md |
| `verify.py` báo mask thiếu nhận xét | Viết ≥2 câu cuối `mask_audit.md`, xoá `<!-- auto -->` |
| `verify.py` báo base/adapted khác task IDs | Đừng đổi `--limit`/`--k` giữa base và adapted |
| Bước 4 báo `FileNotFoundError: results/adapted-tool-zero.json` | Bước 3 chưa chạy xong → chạy lại bước 3 (`--batch 4`); kiểm tra đang ở đúng thư mục repo (tránh clone lồng `/content/lab21/lab21`) |
| Không tìm thấy task trong pool | Task phải thuộc **split train** và có **verdict PASS** |
