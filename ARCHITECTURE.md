# Voice Agent Architecture Record

Các cấu hình ở mục 2 phản ánh `.env` tại ngày 12/12/2026, chưa phải cấu hình chốt. Các chỉ số tuning ở mục 4 chỉ được điền sau khi đo bằng các phiên nói thật.

## 1. System overview

**Domain:** hướng dẫn cơ bản về đăng ký thường trú và tạm trú tại Việt Nam.\
**Người dùng:** công dân cần tra cứu hồ sơ và cách nộp thủ tục cư trú.\
**Phạm vi:** các nội dung có trong `knowledge/faq.md`, gồm điều kiện cơ bản, giấy tờ, nơi nộp, thời hạn, đăng ký trực tuyến và các trường hợp phổ biến. Trường hợp pháp lý đặc thù cần được xác nhận với cơ quan đăng ký cư trú.

```mermaid
flowchart LR
    U([Người dùng nói]) --> W[WebRTC input]
    W --> S[STT: Deepgram]
    S --> V[VAD và user turn]
    V --> L[LLM: Gemini qua OpenAI-compatible API]
    L <-->|search_knowledge| K[(knowledge/faq.md · 22 mục)]
    L --> T[TTS: Cartesia]
    T --> O[WebRTC output]
    O --> U
    L -.-> J[(logs/transcript-*.jsonl)]
```

Trong pipeline, Pipecat nối transport input, STT, user aggregator có VAD, LLM, TTS và transport output. Transcript chỉ lưu lượt chữ của người dùng và trợ lý.

## 2. Thành phần và cấu hình hiện tại

| Thành phần | Cấu hình trong `.env` | Trạng thái / ghi chú |
| --- | --- | --- |
| STT | Deepgram `nova-3`, ngôn ngữ `vi` | Lần `voice-agent check --online` ngày 12/12/2026 trả HTTP 401 cho Deepgram; cần key hợp lệ trước khi đo giọng nói. |
| LLM | Gemini `gemini-3.5-flash-lite` qua adapter OpenAI-compatible; temperature 0.3; max tokens 300 | Endpoint models phản hồi khi kiểm tra key, nhưng chưa xác minh lượt sinh nội dung và gọi tool trong pipeline. |
| TTS | Cartesia `sonic-3.6`; speed 1.0 | Key qua kiểm tra endpoint Cartesia; chất lượng giọng và latency chưa đo. |
| VAD / turn-taking | Silero; `VAD_STOP_SECS=0.2`; `VAD_CONFIDENCE=0.7`; `ALLOW_INTERRUPTIONS=true` | Cấu hình hiện tại, chưa đo số lần cắt lời. |
| Knowledge base | 22 mục; Luật Cư trú hợp nhất và thủ tục trên Cổng Dịch vụ công Bộ Công an | `KB_TOP_K=3`; `KB_MIN_SCORE=0.3`; nguồn chi tiết ở cuối `knowledge/faq.md`. Retrieval eval đạt 20/20 offline. |

Các giá trị trên là cấu hình hiện tại trong `.env`, không phải kết luận tuning. Key Deepgram đang bị từ chối nên không được ghi nhận là dịch vụ hoạt động.

## 3. Grounding và an toàn

- `prompts.py` yêu cầu gọi `search_knowledge` cho câu hỏi kiến thức và chỉ trả lời theo kết quả tool.
- Khi `found=false`, prompt yêu cầu nói “Xin lỗi, mình chưa có thông tin này trong tài liệu” rồi gợi ý người dùng hỏi chủ đề khác.
- Câu trả lời dành cho giọng nói: tiếng Việt, tối đa ba câu ngắn, không markdown, emoji, bảng hay danh sách dài.
- Nếu nghe không rõ hoặc câu hỏi mơ hồ, prompt yêu cầu hỏi lại ngắn gọn.
- `transcript.py` ghi timestamp, session, role và text; không ghi âm thanh hay API key. Transcript được lưu trong `logs/`, không đưa vào Git.

## 4. Thí nghiệm tuning

Mỗi cấu hình sẽ dùng cùng sáu câu dưới đây. Đo latency từ lúc ngừng nói đến lúc nghe âm thanh đầu tiên; ghi TTFB trong terminal nếu có, đồng thời bấm giờ để có số end-to-end. Ghi nhận riêng câu trả lời đúng, từ chối đúng, câu bị cắt và câu bị VAD chia tách.

| # | Thay đổi so với baseline hiện tại | Latency TB (s) | Bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline `.env` hiện tại: VAD 0.2s, max tokens 300 | Chưa đo | Chưa đo | Chưa đo | Chờ key STT hợp lệ và phiên nói. |
| 1 | Chỉ đổi `VAD_STOP_SECS=0.6` | Chưa đo | Chưa đo | Chưa đo | Chưa chạy. |
| 2 | Chỉ đổi `VAD_STOP_SECS=1.0` | Chưa đo | Chưa đo | Chưa đo | Chưa chạy. |
| 3 | Chỉ đổi `LLM_MAX_TOKENS=150` so với baseline | Chưa đo | Chưa đo | Chưa đo | Chưa chạy. |

Câu hỏi cố định cho mỗi cấu hình:

1. “Thường trú và tạm trú khác nhau thế nào?”
2. “Đăng ký tạm trú trực tuyến cần hồ sơ gì?”
3. “Tôi thuê trọ ở xã khác từ 30 ngày thì phải đăng ký tạm trú thế nào?”
4. “Trẻ dưới sáu tuổi về ở với bố mẹ có cần chủ nhà đồng ý để đăng ký thường trú không?”
5. “Xin cấp hộ chiếu phổ thông cần giấy tờ gì?” — ngoài phạm vi, bot cần từ chối.
6. “Cho mình hỏi… ờ… đăng ký thường trú nộp hồ sơ ở đâu?” — dừng ngập ngừng khoảng nửa giây sau “ờ” để kiểm tra VAD.

Không cộng các câu trả lời thành số đo trước khi thực hiện phiên. Sau khi thu đủ bốn cấu hình mới chọn cấu hình chốt và ghi trade-off.

## 5. Failure policy

| Tình huống | Hành vi theo code / dự kiến | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | `search_knowledge` trả `found=false`; prompt yêu cầu từ chối lịch sự. | Offline eval từ chối đúng 4/4; giọng nói chưa đo. |
| STT nghe sai hoặc câu mơ hồ | Prompt yêu cầu hỏi lại một câu ngắn nếu không nghe rõ hoặc chưa đủ ý. | Chưa kiểm tra bằng giọng nói. |
| Người dùng ngắt lời | `.env` bật `ALLOW_INTERRUPTIONS=true`; cần xác nhận hành vi thực tế khi bot đang phát tiếng. | Chưa kiểm tra bằng giọng nói. |
| Provider lỗi 401/429 hoặc mất kết nối | `voice-agent check --online` kiểm tra endpoint provider trước phiên. | Đã kiểm tra: Cartesia và Gemini models endpoint hợp lệ; Deepgram trả HTTP 401. |
| Người dùng im lặng lâu | Trong code hiện tại không có bộ hẹn giờ nhắc hoặc kết thúc lượt; pipeline chờ lượt nói tiếp theo. | Chưa kiểm tra thực tế. |

## 6. Reproducibility

- Python 3.12.6; `pipecat-ai` 1.18.0; môi trường chạy Windows.
- Lệnh đánh giá retrieval: `voice-agent eval`.
- Lệnh chạy voice agent: `voice-agent run`; giao diện WebRTC tại `http://localhost:7860/client`.
- Model và tham số hiện tại được ghi ở mục 2. Không ghi API key vào tài liệu.
- CPU, RAM và loại kết nối mạng chưa được ghi nhận trong môi trường đo; cần bổ sung khi thu số liệu cuối.
