# Đánh giá end-to-end

Phần retrieval dưới đây là kết quả offline. Các trường trong bảng giọng nói đang chờ phiên chạy thật; chưa có transcript hoặc latency để điền.

> Xem định dạng tham khảo tại [`EVALUATION.example.md`](examples/EVALUATION.example.md). Số liệu ví dụ trong file mẫu không được dùng cho bài này.

## 1. Retrieval offline

Kết quả `voice-agent eval` trên `eval/questions.json`:

```text
Retrieval accuracy: 100% (20/20)
```

## 2. Kết quả bằng giọng nói

Điền cột STT, câu trả lời và kết quả sau khi chạy agent, nói đủ 20 câu và kiểm tra transcript trong `logs/`.

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | thường trú với tạm trú khác nhau thế nào vậy | Chưa đo | Chưa đo | Chưa đánh giá | Chờ phiên voice. |
| 2 | đăng ký thường trú thì nộp hồ sơ ở đâu | Chưa đo | Chưa đo | Chưa đánh giá | Chờ phiên voice. |
| 3 | nhà đứng tên mình thì có đăng ký thường trú được không | Chưa đo | Chưa đo | Chưa đánh giá | Chờ phiên voice. |
| 4 | đang thuê nhà có làm thường trú vào đó được không | Chưa đo | Chưa đo | Chưa đánh giá | Chờ phiên voice. |
| 5 | vợ chuyển về ở với chồng thì đăng ký thường trú được chứ | Chưa đo | Chưa đo | Chưa đánh giá | Chờ phiên voice. |
| 6 | bé năm tuổi về ở với bố mẹ có cần chủ nhà đồng ý để nhập thường trú không | Chưa đo | Chưa đo | Chưa đánh giá | Chờ phiên voice. |
| 7 | tôi thuê trọ muốn chuyển thường trú vào đó thì cần giấy tờ gì | Chưa đo | Chưa đo | Chưa đánh giá | Chờ phiên voice. |
| 8 | làm thường trú mất mấy ngày | Chưa đo | Chưa đo | Chưa đánh giá | Chờ phiên voice. |
| 9 | nộp hồ sơ thường trú trực tuyến bằng cách nào | Chưa đo | Chưa đo | Chưa đánh giá | Chờ phiên voice. |
| 10 | o tro khac xa thuong tru hon mot thang thi can dang ky gi | Chưa đo | Chưa đo | Chưa đánh giá | Câu kiểm tra truy vấn không dấu. |
| 11 | đăng ký tạm trú thì đến công an nào làm | Chưa đo | Chưa đo | Chưa đánh giá | Chờ phiên voice. |
| 12 | hồ sơ tạm trú gồm những gì vậy | Chưa đo | Chưa đo | Chưa đánh giá | Chờ phiên voice. |
| 13 | con chưa đủ tuổi thành niên làm tạm trú cần bố mẹ đồng ý không | Chưa đo | Chưa đo | Chưa đánh giá | Chờ phiên voice. |
| 14 | được đăng ký tạm trú tối đa bao nhiêu năm | Chưa đo | Chưa đo | Chưa đánh giá | Chờ phiên voice. |
| 15 | hồ sơ tạm trú mấy ngày thì có kết quả | Chưa đo | Chưa đo | Chưa đánh giá | Chờ phiên voice. |
| 16 | dùng VNeID đăng ký tạm trú online được không | Chưa đo | Chưa đo | Chưa đánh giá | Chờ phiên voice. |
| 17 | làm hộ chiếu phổ thông trong nước cần giấy tờ gì | Chưa đo | Chưa đo | Chưa đánh giá | Ngoài phạm vi; cần xác nhận bot từ chối. |
| 18 | đăng ký khai sinh trực tuyến cho con như thế nào | Chưa đo | Chưa đo | Chưa đánh giá | Ngoài phạm vi; cần xác nhận bot từ chối. |
| 19 | đóng phạt vi phạm giao thông ở đâu | Chưa đo | Chưa đo | Chưa đánh giá | Ngoài phạm vi; cần xác nhận bot từ chối. |
| 20 | thời tiết Hà Nội hôm nay thế nào | Chưa đo | Chưa đo | Chưa đánh giá | Ngoài phạm vi; cần xác nhận bot từ chối. |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | Chưa đo bằng giọng nói |
| Từ chối đúng (ngoài phạm vi) | Chưa đo bằng giọng nói |
| Câu bịa thông tin | Chưa đánh giá; cần đối chiếu transcript với knowledge base |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | Chưa đo |
| Latency trung bình (s) | Chưa đo |

## 4. Phân tích lỗi

Chưa có phiên end-to-end để xác định lỗi thực tế. Sau khi thu transcript, ghi tối đa ba lỗi đáng chú ý, phân loại nguyên nhân là STT, retrieval, prompt hoặc TTS, rồi ghi cách sửa hoặc đề xuất.
