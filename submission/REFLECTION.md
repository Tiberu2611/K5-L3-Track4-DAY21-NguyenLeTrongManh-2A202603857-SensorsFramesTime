# Tự đánh giá (Reflection)

## Dùng AI

| Công cụ | Dùng cho việc gì | Chỗ AI gợi ý sai và cách bạn phát hiện |
|---|---|---|
| OpenAI Codex | Hỗ trợ viết sáu dự đoán, giải thích B1–B4, chạy các phép kiểm tra và soạn báo cáo từ số đo của log cá nhân. | Câu “cọc xa gấp đôi sẽ lệch khoảng một nửa số pixel” trong dự đoán 3 dễ gây hiểu nhầm nếu áp dụng cho độ lệch tổng. Kết quả CP4 cho thấy chỉ thành phần tịnh tiến giảm theo 1/Z. Tổng độ lệch còn có thành phần góc và hai thành phần trái dấu trên log này. |

Một phép kiểm tra độc lập cho kết quả CP5 là lấy độ dịch của cọc chia cho tốc độ thay vì dùng sai số pixel. Ở S1, 0,15101 m / 1,50041 m/s cho khoảng 100,65 ms. Ở S2, 0,07627 m / 0,75066 m/s cho khoảng 101,60 ms. Hai phép tính từ quỹ đạo đều gần giá trị 100,5 ms tìm bằng tái chiếu. [Số liệu dùng để kiểm tra](../results/cp5_time.json)

## Việc tốn nhiều thời gian nhất

Xét thời gian chạy kiểm thử, bước lâu nhất là `test_refine_extrinsics[P2]` với 1,07 s trong lần chạy `pytest --durations=5`. Bước này thử nhiều cặp góc quay và độ dịch ngang. Mỗi cặp cần chiếu lại các tâm cọc để tính RMS, trước khi thu hẹp lưới quanh nghiệm tốt nhất.

## Một điều bạn sẽ kiểm tra ngay khi làm với robot thật

Mình sẽ kiểm tra đồng hồ và ý nghĩa timestamp ở driver trước khi ước lượng độ trễ. Hai cột của khung ảnh đầu tiên trong log là 0,006992 s khi đo và 0,036992 s khi nhận. Chọn nhầm cột đã thêm 30 ms. Trên robot thật, mình sẽ ghi cả hai mốc rồi xem hiệu của chúng có ổn định suốt chuyến chạy hay không.
