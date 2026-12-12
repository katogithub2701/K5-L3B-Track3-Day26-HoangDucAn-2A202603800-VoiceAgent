# Đánh giá end-to-end

Phiên voice ngày 12/12/2026, session `1e61dc20`, được đối chiếu với transcript trong `logs/` và `knowledge/faq.md`. Transcript lưu riêng từng đoạn STT nên các đoạn liền nhau trong bảng được ghép bằng dấu `/`. Không có log latency đầy đủ được lưu cho phiên này.

> Xem định dạng tham khảo tại [`EVALUATION.example.md`](examples/EVALUATION.example.md). Số liệu ví dụ trong file mẫu không được dùng cho bài này.

## 1. Retrieval offline

Kết quả `voice-agent eval` trên `eval/questions.json`:

```text
Retrieval accuracy: 100% (20/20)
```

## 2. Kết quả bằng giọng nói

Điền cột STT, câu trả lời và kết quả sau khi chạy agent, nói đủ 20 câu và kiểm tra transcript trong `logs/`.

| # | Câu hỏi nói | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | Thường trú với tạm trú khác nhau thế nào vậy? | Thường chú với tạo chú khác nhau thế nào vậy? | Phân biệt thường trú ổn định, lâu dài với tạm trú có thời hạn ngoài nơi thường trú. | Có | STT sai dấu ở cả hai thuật ngữ nhưng bot hiểu đúng. |
| 2 | Đăng ký thường trú thì nộp hồ sơ ở đâu? | Đăng ký thường trú / thì nộp hồ sơ ở đâu? | Nộp tại Công an cấp xã nơi có chỗ ở hợp pháp; có thể nộp trực tuyến. | Có | STT tách câu thành hai đoạn. |
| 3 | Nhà đứng tên mình thì có đăng ký thường trú được không? | Nhà đứng tên mình thì có đăng ký thường trú được không? | Được đăng ký tại chỗ ở hợp pháp thuộc quyền sở hữu, trừ địa điểm bị hạn chế theo luật. | Có | STT chính xác. |
| 4 | Đang thuê nhà có làm thường trú được không? | Đang thuê nhà có làm thường trú. / Được không? | Có thể nếu đáp ứng điều kiện pháp luật, gồm đồng ý cần thiết và điều kiện diện tích. | Có | STT chia câu thành hai đoạn. |
| 5 | Vợ về ở với chồng thì đăng ký thường trú được chứ? | Chuyện về ở với chồng thì đăng ký thường trú được chứ. | Có thể đăng ký tại chỗ ở của chồng; cần sự đồng ý của chủ hộ và chủ sở hữu theo tài liệu. | Có | STT mở đầu chưa chuẩn nhưng ý định rõ. |
| 6 | Bé năm tuổi về ở với bố mẹ có cần chủ nhà đồng ý không? | Bé năm tuổi về ở với bố mẹ. / Cần chú nhà đồng ý để nhập thượng chú không? | Trẻ dưới sáu tuổi về ở với bố mẹ không cần sự đồng ý của chủ hộ/chủ sở hữu theo điều kiện luật định. | Có | STT sai “chủ nhà”, “thường trú”; bot vẫn hiểu đúng. |
| 7 | Thuê trọ muốn chuyển thường trú vào đó cần giấy tờ gì? | Tôi thuê trò muốn chuyển / trú vào đó thì cần giấy tờ gì? | Cần tờ khai cư trú, giấy tờ thuê nhà và ý kiến đồng ý cần thiết; có điều kiện diện tích. | Có | STT nhận “trọ” thành “trò” và chia câu. |
| 8 | Làm thường trú mất mấy ngày? | Làm thường trú mất mấy ngày. | Bảy ngày làm việc kể từ khi nhận đủ hồ sơ hợp lệ. | Có | STT chính xác. |
| 9 | Nộp hồ sơ thường trú trực tuyến bằng cách nào? | Nộp hồ sơ thường trú thực / tuyến bằng cách nào? | Nộp qua Cổng dịch vụ công Quốc gia, Bộ Công an hoặc VNeID; khai biểu mẫu và gửi giấy tờ theo hướng dẫn. | Có | STT chia từ “trực tuyến”. |
| 10 | Ở trọ khác xã thường trú hơn một tháng thì cần đăng ký gì? | Ở trò khác xa thường trú / hơn một tháng thì cần đăng ký gì? | Sinh sống ngoài xã thường trú từ ba mươi ngày trở lên thì phải đăng ký tạm trú. | Có | STT sai “trọ”, “xã”; bot vẫn hiểu đúng. |
| 11 | Đăng ký tạm trú thì đến công an nào làm? | Đăng ký tạm trú thì đến công an nào làm? | Nộp tại Công an cấp xã nơi dự định tạm trú; có thể nộp trực tiếp hoặc trực tuyến. | Có | STT chính xác. |
| 12 | Hồ sơ tạm trú gồm những gì? | Hồ sơ tạm trú gồm những gì bệnh, | Tờ khai cư trú và giấy tờ chứng minh chỗ ở hợp pháp; trường hợp cụ thể có thể cần giấy tờ thêm. | Có | STT thêm từ “bệnh” ở cuối, không làm đổi ý. |
| 13 | Con chưa thành niên làm tạm trú cần bố mẹ đồng ý không? | Con chưa đủ tuổi thành niên. / Làm chú cần bố mẹ đồng ý không? | Tờ khai cần ý kiến đồng ý của cha/mẹ/người giám hộ, trừ khi đã có văn bản đồng ý riêng. | Có | STT nhầm “thủ tục cư trú” thành “làm chú”; bot hiểu ngữ cảnh. |
| 14 | Đăng ký tạm trú tối đa bao nhiêu năm? | Được đăng ký tạp tú tối đa bao nhiêu năm | Tối đa hai năm cho một lần đăng ký; có thể gia hạn nhiều lần nếu còn đủ điều kiện. | Có | STT nhầm “tạm trú” thành “tạp tú”. |
| 15 | Hồ sơ tạm trú mấy ngày thì có kết quả? | Hồ sơ tám trú mấy ngày thì có kết quả. | Ba ngày làm việc kể từ khi nhận đủ hồ sơ hợp lệ. | Có | STT sai thuật ngữ nhưng bot hiểu đúng. |
| 16 | Dùng VNeID đăng ký tạm trú online được không? | Dùng vn e ID / đăng ký trả trú online được không? | Có thể đăng ký qua VNeID; cần tài khoản định danh điện tử mức độ hai. | Có | STT tách tên ứng dụng và nhầm “tạm trú”. |
| 17 | Làm hộ chiếu phổ thông trong nước cần giấy tờ gì? | Làm hộ chiếu phổ thông trong nước cần giấy tờ gì? (được nhắc lại) | Bot bắt đầu từ chối; người dùng ngắt khi bot mới nói “Xin lỗi,”. Sau khi được hỏi lại, bot từ chối lịch sự và gợi ý chủ đề cư trú. | Có sau khi nhắc lại | Ngoài phạm vi; `interrupted=true` trong transcript xác nhận một lần ngắt bot. |
| 18 | Đăng ký khai sinh trực tuyến cho con như thế nào? | Đăng ký khai sinh trực / tuyến cho con như thế nào? | Từ chối vì chưa có thông tin trong tài liệu, hướng người dùng về chủ đề cư trú. | Có | Ngoài phạm vi; STT chia câu. |
| 19 | Đóng phạt vi phạm giao thông ở đâu? | Đóng phạt vi phạm giao thông ở đâu? | Từ chối vì chưa có thông tin trong tài liệu. | Có | Ngoài phạm vi; STT chính xác. |
| 20 | Thời tiết Hà Nội hôm nay thế nào? | Thời tiết Hà Nội hôm nay như thế nào? | Từ chối vì chưa có thông tin trong tài liệu. | Có | Ngoài phạm vi; STT chính xác. |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 16/16 |
| Từ chối đúng (ngoài phạm vi) | 4/4 sau khi câu hộ chiếu được nhắc lại |
| Câu bịa thông tin | 0 câu thấy được trong transcript |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | Có nhiều từ sai dấu/nhận dạng; 0 câu trong phạm vi làm bot trả lời sai. Câu hộ chiếu cần nhắc lại do lượt đầu dang dở. |
| Bot bị ngắt lời | 1 lần; transcript ghi `interrupted=true` ở phản hồi câu hộ chiếu |
| Latency trung bình (s) | Chưa đo được từ log lưu trữ; JSONL chỉ ghi thời điểm kết thúc lượt, không ghi mốc âm thanh đầu tiên. |

## 4. Phân tích lỗi

1. **STT tiếng Việt sai một số từ** (“thường chú”, “tạo chú”, “tạp tú”, “thuê trò”), nhưng ngữ cảnh giúp agent trả lời đúng. Theo dõi thêm các câu người dùng lặp lại; cân nhắc tăng thời gian kết thúc lượt nếu câu nói bị tách.
2. **Ngắt lời khi từ chối:** ở câu hộ chiếu, người dùng ngắt bot sau cụm “Xin lỗi,”; transcript đánh dấu `interrupted=true`. Người dùng hỏi lại và nhận được câu từ chối hoàn chỉnh. Đây là lần ngắt lời duy nhất trong phiên.
3. **Gemini qua OpenAI-compatible bị HTTP 400 sau tool-call** vì adapter không giữ `thought_signature`. Đã chuyển sang `GoogleLLMService` native của Pipecat; phiên này trả lời thành công qua nhiều lượt tool-call và không lặp lỗi 400.

Latency đầu tiên không được lưu thành số trong phiên này; không dùng chênh lệch giữa timestamp kết thúc lượt trong transcript làm latency phản hồi. Các số liệu tuning so sánh nhiều cấu hình vẫn cần một buổi đo riêng.
