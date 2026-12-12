# Kế hoạch thực hiện — Day 26 Voice Agent hỏi đáp (cá nhân, L3B)

Repo: `K5-L3B-Track3-Day26-HoangDucAn-2A202603800-VoiceAgent` (tên **đã đúng mẫu** bài cá nhân).
Hiện trạng: chưa có `.venv`, chưa có `.env`; máy có Python 3.12 (đúng yêu cầu 3.11–3.14).
`knowledge/faq.md` + `eval/questions.json` vẫn là bản demo (10 câu, 2 câu ngoài phạm vi);
`ARCHITECTURE.md` và `docs/EVALUATION.md` còn đầy `TODO`; `report/README.md` chưa điền.

## Tổng quan lộ trình (≈ 4 giờ + bonus)

```mermaid
flowchart LR
    S0["Bước 0 · Setup<br/>15'"] --> S1["Bước 1 · Baseline<br/>15'"]
    S1 --> S2["Bước 2 · Knowledge base<br/>60'"]
    S2 --> S3["Bước 3 · Bộ eval<br/>40'"]
    S3 --> S4["Bước 4 · Tuning<br/>60'"]
    S4 --> S5["Bước 5 · Eval giọng nói<br/>30'"]
    S5 --> S6["Bước 6 · Tài liệu<br/>20'"]
    S6 --> S7["Bước 7 · Video + nộp<br/>20'"]
    S5 -.-> B["Bước 8 · Bonus (tuỳ chọn)"]
```

| Bước | Checkpoint | Điểm rubric liên quan |
| --- | --- | --- |
| 0–1 | CP1 | điều kiện để có mọi điểm khác |
| 2–3 | CP2, CP3 | Grounding (25) |
| 4 | CP4 | Tuning có số liệu (20) |
| 5–6 | CP5 | ARCHITECTURE + EVALUATION (15), Grounding (25) |
| 7 | CP5 | Demo E2E (25), Chất lượng repo (15) |
| 8 | Nâng cao | Bonus ≤ 10 |

---

## Bước 0 — Cài đặt môi trường (15 phút)

**Làm:**
```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1          # nếu bị chặn: Set-ExecutionPolicy -Scope Process RemoteSigned
python -m pip install -e ".[dev]"
Copy-Item .env.example .env
# Mở .env, thay OPENAI_API_KEY=sk-replace_me bằng key thật
ruff check . ; pytest -q
voice-agent check --online
```

**Đầu ra:**
- [ ] Thư mục `.venv/` cài xong `pipecat-ai` (không commit).
- [ ] File `.env` có key thật — **nằm trong `.gitignore`, tuyệt đối không commit**.
- [ ] `pytest -q` toàn bộ pass; `ruff check .` sạch.
- [ ] `voice-agent check --online` in `✓ openai: key hợp lệ`.

---

## Bước 1 — Chạy baseline, quan sát (15 phút) · CP1

**Làm:**
1. `voice-agent run` → mở <http://localhost:7860/client> (dùng `localhost`, **đeo tai nghe**) → Connect.
2. Hỏi 5 câu: "Voice agent là gì?", "Làm sao giảm độ trễ?", "VAD dùng làm gì?",
   "Giá vàng hôm nay?" (ngoài phạm vi), thử nói chen ngang khi bot đang trả lời.
3. Quan sát log terminal: dòng `tool=search_knowledge ... found=...` và các dòng `TTFB` của STT/LLM/TTS.
4. Mở `logs/transcript-<session>.jsonl` xem cấu trúc (role, text, interrupted).

**Đầu ra:**
- [ ] Nghe được bot chào + trả lời bằng giọng nói.
- [ ] File ghi chú cá nhân (scratch, không bắt buộc commit) gồm: 5 câu đã hỏi, TTFB đọc được,
      vấn đề thấy được (bị cắt lời? STT sai dấu? trả lời dài?). Dùng lại làm **dòng 0 – Baseline**
      ở Bước 4 nếu đo đủ 5 câu.
- [ ] Hiểu luồng VAD → STT → LLM → `search_knowledge` → TTS (cần cho mục 1 ARCHITECTURE).

---

## Bước 2 — Chọn domain, viết knowledge base (60 phút) · CP2

**Chọn domain** có tài liệu thật, câu hỏi ngắn trả lời được trong 1–3 câu. Gợi ý:
quy chế học vụ VinUni / chương trình AI20K, thủ tục hành chính (làm CCCD, hộ chiếu),
FAQ một sản phẩm/dịch vụ (ví điện tử, nhà mạng), nội quy ký túc xá…
⚠️ Không dùng lại domain "Thư viện trường" của bài mẫu (RULES §2).

**Làm:**
1. Viết lại `knowledge/faq.md` theo định dạng:
   ```markdown
   # Tiêu đề (bị bỏ qua)

   ## Câu hỏi người dùng hay nói?
   Trả lời 1–3 câu, văn nói, số viết dễ đọc.
   ```
2. Quy tắc để retrieval (keyword + IDF, heading nặng 1.0, thân 0.6) hoạt động tốt:
   - **≥ 15 mục** (nên 18–20 để dư), heading **không trùng nhau**.
   - Heading chứa từ khoá người dùng sẽ **nói** ("Học phí một tín chỉ bao nhiêu?"), không viết "Điều 4.2".
   - Mỗi mục **một ý**; không bảng, không gạch đầu dòng, không ký hiệu (TTS đọc khó).
   - Tránh các mục có heading quá giống nhau (dễ lấy nhầm).
3. Sửa `.env` (và nên sửa luôn `.env.example` cho đồng bộ, giữ `sk-replace_me`):
   `AGENT_NAME`, `AGENT_PERSONA` (giọng điệu, **không nhét kiến thức**), `AGENT_GREETING`.
4. Kiểm tra từng mục: `voice-agent ask "<câu hỏi kiểu văn nói>"` → mục đúng đứng đầu, score > `KB_MIN_SCORE`.
5. Ghi lại **nguồn tài liệu** (link/tên văn bản) — cần cho ARCHITECTURE mục 2.

**Đầu ra:**
- [ ] `knowledge/faq.md` ≥ 15 mục, domain thật, có nguồn.
- [ ] `.env` / `.env.example` có persona + greeting mới.
- [ ] `pytest -q` vẫn pass `test_project_knowledge_base_is_valid`
      (lúc này `test_project_eval_set_meets_accuracy` sẽ **fail** cho đến khi làm xong Bước 3 — bình thường).
- [ ] Commit: `feat(kb): add <domain> knowledge base (N entries)`.

---

## Bước 3 — Viết bộ đánh giá (40 phút) · CP3

**Làm:**
1. Viết lại `eval/questions.json`:
   ```json
   [
     {"question": "câu văn nói khác heading", "expect": "Heading chính xác trong faq.md"},
     {"question": "câu ngoài phạm vi", "expect": null}
   ]
   ```
   - **≥ 15 câu** (nên 18–20), trong đó **≥ 3 câu `expect: null`** (nên 4–5, có 1–2 câu "gần" domain để thử độ chặt).
   - `expect` phải **khớp nguyên văn** heading (test sẽ báo nếu lệch).
   - Diễn đạt đa dạng: đồng nghĩa, **không dấu**, văn nói ("cho mình hỏi…", "bao nhiêu tiền vậy").
2. Chạy `voice-agent eval`, với câu sai:
   - dùng `voice-agent ask` xem điểm; thêm từ khoá vào **heading** trong `faq.md`; hoặc
   - chỉnh `KB_MIN_SCORE` (0.15–0.3) / `KB_TOP_K`.
   - **Không** sửa câu eval cho giống heading để "ăn gian" — mất ý nghĩa đánh giá.
3. Lưu output dòng cuối (dán vào EVALUATION mục 1).

**Đầu ra:**
- [ ] `eval/questions.json` ≥ 15 câu, ≥ 3 ngoài phạm vi.
- [ ] `voice-agent eval` → `Retrieval accuracy: ≥ 80%` (mục tiêu 90–100%).
- [ ] `pytest -q` xanh toàn bộ.
- [ ] Commit: `test(eval): add N eval questions for <domain>`.

---

## Bước 4 — Tuning có số liệu thật (60 phút) · CP4

**Nguyên tắc:** mỗi cấu hình chỉ đổi **một** tham số; mỗi cấu hình hỏi **cùng ≥ 5 câu** (chọn cố định
5–6 câu: 3–4 trong phạm vi, 1 ngoài phạm vi, 1 câu nói ngập ngừng để thử cắt lời).
Đổi `.env` → Ctrl+C → `voice-agent run` lại.

**Ma trận đề xuất:**

| # | Thay đổi | Mục đích quan sát |
| --- | --- | --- |
| 0 | Baseline `.env.example` (VAD 0.2, gpt-4.1-mini, max_tokens 300) | mốc so sánh |
| 1 | `VAD_STOP_SECS=0.6` | latency ↑ bao nhiêu, số lần bị cắt lời ↓? |
| 2 | `VAD_STOP_SECS=1.0` (hoặc `LLM_MODEL=gpt-4.1`) | điểm cực của trade-off / model lớn hơn |
| 3 | `LLM_MAX_TOKENS=150` (hoặc `KB_TOP_K=1`, `TTS_SPEED=1.1`, voice khác) | độ dài câu trả lời / thời gian nói |

**Cách đo mỗi lượt:** latency = từ lúc ngừng nói → nghe tiếng đầu tiên. Ghi
`VAD_STOP_SECS + TTFB STT + TTFB LLM (cả 2 lần gọi: chọn tool + trả lời) + TTFB TTS` từ log,
hoặc bấm giờ. Đếm số lần bị cắt lời, số câu đúng tài liệu. Lưu log/số thô vào file scratch để đối chiếu.

**Đầu ra:**
- [ ] Bảng `ARCHITECTURE.md` mục 4 đủ 4 dòng (0–3): Latency TB, số lần bị cắt lời, Đúng/tổng, nhận xét.
- [ ] Đoạn "Kết luận cấu hình chốt và trade-off" có **lý do** (ví dụ: chọn 0.6s vì +0.4s latency nhưng hết cắt lời).
- [ ] `.env` đặt về **cấu hình chốt**.
- [ ] ⚠️ Mọi số phải đo thật — số bịa = 0 điểm mục Tuning (RULES §1, RUBRIC).
- [ ] Commit: `docs(arch): add tuning experiments`.

---

## Bước 5 — Đánh giá end-to-end bằng giọng nói (30 phút) · CP5

**Làm:**
1. Với cấu hình chốt, `voice-agent run`, **nói** lần lượt toàn bộ câu trong `eval/questions.json`
   (có thể 1–2 phiên).
2. Mở `logs/transcript-*.jsonl`: lấy câu `user` (STT nghe được) và `assistant` (bot trả lời).
3. Đối chiếu với `faq.md`: đúng tài liệu? từ chối đúng? có bịa không? lỗi do STT/retrieval/prompt/TTS?

**Đầu ra — `docs/EVALUATION.md` hoàn chỉnh:**
- [ ] Mục 1: dòng cuối `voice-agent eval`.
- [ ] Mục 2: bảng đủ **N dòng** (= số câu eval): câu nói, STT nghe được, tóm tắt trả lời, đúng?, ghi chú.
- [ ] Mục 3: tổng hợp (đúng x/y trong phạm vi, từ chối x/y, số câu bịa, lỗi STT, latency TB).
- [ ] Mục 4: 3 lỗi đáng chú ý + nguyên nhân + cách sửa/đề xuất (nếu sửa được thì sửa và ghi lại).
- [ ] Không còn chữ `TODO`; transcript chỉ trích đoạn, **xoá thông tin cá nhân**; không commit `logs/`.
- [ ] Commit: `docs(eval): add end-to-end voice evaluation`.

---

## Bước 6 — Hoàn thiện ARCHITECTURE.md (20 phút) · CP5

| Mục | Cần điền |
| --- | --- |
| 1. System overview | Sơ đồ (giữ hoặc sửa), domain, người dùng mục tiêu, phạm vi câu hỏi |
| 2. Thành phần | STT `gpt-4o-transcribe`, LLM `gpt-4.1-mini` (temp, max_tokens), TTS (`gpt-realtime-2.1-mini`, voice, speed), VAD Silero (stop_secs, confidence, interruptions), KB (số mục, nguồn, top_k, min_score) + lý do — **khớp `.env` chốt** |
| 3. Grounding & an toàn | Tóm tắt quy tắc trong `prompts.py`: bắt buộc gọi `search_knowledge`, `found=false` → câu từ chối cố định, temperature thấp, không markdown; log chỉ ghi text hội thoại (không key, không audio) |
| 4. Tuning | Đã xong ở Bước 4 |
| 5. Failure policy | Điền hành vi + "Đã kiểm tra?" (Có/Chưa, kèm bằng chứng): ngoài phạm vi, STT sai → hỏi lại, ngắt lời → bot dừng ngay (`ALLOW_INTERRUPTIONS`), 401/429 → `check --online` báo trước, im lặng lâu → hành vi hiện tại (hoặc bonus D) |
| 6. Reproducibility | Python 3.12.x, `pip show pipecat-ai` version, model, lệnh chạy, CPU/RAM, mạng (wifi/LAN) |

**Đầu ra:**
- [ ] `ARCHITECTURE.md` không còn `TODO`, nội dung khớp code + `.env`.
- [ ] Commit: `docs(arch): complete architecture record`.

---

## Bước 7 — Video demo, report và nộp bài (20 phút)

**Làm:**
1. Quay màn hình **có tiếng** 1–2 phút (Xbox Game Bar `Win+Alt+R` hoặc OBS), gồm đủ:
   ① một câu trả lời đúng tài liệu, ② một câu ngoài phạm vi bị từ chối, ③ một lần **ngắt lời bot**.
2. Upload Google Drive → quyền "Bất kỳ ai có đường liên kết" → kiểm tra bằng **tab ẩn danh**.
3. Điền `report/README.md`: họ tên + MSSV (Hoàng Đức An – 2A202603800), lớp L3B, domain,
   link dạng `https://drive.google.com/file/d/...`, bảng **Khai báo sử dụng AI** (công cụ + phần dùng).
4. `TEAM.md`: bài cá nhân → để nguyên (hoặc ghi "Bài cá nhân").
5. Kiểm tra cuối:
   ```powershell
   ruff check . ; pytest -q
   voice-agent submission-check     # phải in "Sẵn sàng nộp bài."
   git status                       # không có .env, logs/, file .mp4/.wav
   git push origin main
   ```
6. Mở tab **Actions** trên GitHub → workflow `quality` **xanh**.
7. Nộp link repo lên **LMS** trước **23h59 (GMT+7)**.

**Đầu ra:**
- [ ] Video trên Drive, mở được ở chế độ ẩn danh.
- [ ] `report/README.md` đầy đủ.
- [ ] `submission-check`: tất cả ✓; CI xanh; lịch sử commit rõ ràng theo từng bước.
- [ ] Link repo đã nộp trên LMS.

---

## Bước 8 — Bonus (tuỳ chọn, ≤ 10 điểm, làm sau Bước 7)

Mỗi bài cần: **code + test mới + cập nhật ARCHITECTURE + số liệu trước/sau trong EVALUATION**.

| Bài | Độ khó | Gợi ý |
| --- | --- | --- |
| **C. Đo latency tự động** | Trung bình | **Khuyến nghị** — bổ trợ trực tiếp cho Bước 4: observer ghi `UserStoppedSpeakingFrame` → `BotStartedSpeakingFrame` vào JSONL, lệnh `voice-agent latency logs/*.jsonl` in mean/p90; test hàm tính thống kê thuần Python |
| B. Tool thứ hai | Dễ–TB | vd. `get_schedule(date)` đọc JSON lịch theo domain; logic thuần Python + test, đăng ký trong `bot.py`, cập nhật prompt |
| D. Xử lý im lặng | Dễ | `on_user_turn_idle`, biến `.env` `IDLE_TIMEOUT_SECS` |
| A. Retrieval embedding | TB | giữ interface `KnowledgeBase.search`; so eval trước/sau với câu đồng nghĩa; cần cache vector để test offline |
| E. Speech-to-speech | Khó | OpenAI Realtime / Gemini Live, so sánh với cascade |

**Đầu ra:** code + test mới pass, mục bổ sung trong `ARCHITECTURE.md`, bảng trước/sau trong
`docs/EVALUATION.md`, commit `feat(bonus-c): ...`.

---

## Rủi ro & lưu ý

> [!CAUTION]
> Commit `.env`/API key = 0 điểm Chất lượng repo. Nếu lỡ commit: **thu hồi key ngay** trên trang OpenAI, xoá commit là chưa đủ.

> [!WARNING]
> Số latency, transcript, kết quả eval **phải đo thật**; AI chỉ được hỗ trợ viết code/tài liệu và phải khai báo.

- Bot tự ngắt vì nghe loa → dùng tai nghe hoặc `ALLOW_INTERRUPTIONS=false` (nhưng video vẫn cần cảnh ngắt lời → nên dùng tai nghe).
- Bot báo "chưa có thông tin" với câu có trong KB → `voice-agent ask`, thêm từ khoá vào heading, hạ `KB_MIN_SCORE`.
- 401/429 → kiểm tra key/credit trước buổi đo tuning (tốn API nhất).
