# Tự đánh giá (Reflection)

## Dùng AI

| Công cụ | Dùng cho việc gì | Chỗ AI gợi ý sai và cách bạn phát hiện |
|---|---|---|
| Claude Code (Claude Opus 5.5 và Sonnet 5.5) | Đọc và tóm tắt repo, hướng dẫn cài và chạy. Viết 21 hàm TODO và sửa 4 lỗi B1–B4 trong `starter/`. Chạy test, `run.py all`, `evaluate.py`. Giải thích code, tóm tắt số đo cho báo cáo và rà soát hồ sơ nộp. | Claude cho rằng ảnh vuông luôn che lỗi B1 vì `cx = cy`. Mình nhờ Codex kiểm tra bằng một ảnh vuông 640 × 640 với `cx = 310`, `cy = 325` và `fx = fy = 800`. Với pixel (400, 400), công thức đúng cho x = (400 − 310)/800 = 0,1125. Khi hoán đổi cx và cy, x thành (400 − 325)/800 = 0,09375. Vậy ảnh vuông vẫn phát hiện được lỗi khi hai tọa độ tâm quang học khác nhau. |
| OpenAI Codex | Cung cấp nội dung tham khảo về ảnh hưởng của khoảng cách và vận tốc đến độ lệch giữa LiDAR và camera. Hỗ trợ đối chiếu báo cáo với số đo trên log cá nhân. | Nhận xét “cọc xa gấp đôi thì lệch khoảng một nửa số pixel” chỉ áp dụng cho thành phần tịnh tiến ngang. Ở CP4, cọc gần lệch trái 14,03 px còn cọc xa lệch trái 17,19 px vì thành phần góc và thành phần tịnh tiến trái dấu. |

Một phép kiểm tra độc lập cho kết quả CP5 là lấy độ dịch của cọc chia cho tốc độ thay vì dùng sai số pixel. Ở S1, 0,15101 m / 1,50041 m/s cho khoảng 100,65 ms. Ở S2, 0,07627 m / 0,75066 m/s cho khoảng 101,60 ms. Hai phép tính từ quỹ đạo đều gần giá trị 100,5 ms tìm bằng tái chiếu. [Số liệu dùng để kiểm tra](../results/cp5_time.json)

## Việc tốn nhiều thời gian nhất

Xét thời gian chạy kiểm thử, bước lâu nhất là `test_refine_extrinsics[P2]` với 1,07 s trong lần chạy `pytest --durations=5`. Bước này thử nhiều cặp góc quay và độ dịch ngang. Mỗi cặp cần chiếu lại các tâm cọc để tính RMS, trước khi thu hẹp lưới quanh nghiệm tốt nhất.

## Một điều bạn sẽ kiểm tra ngay khi làm với robot thật

Mình sẽ kiểm tra đồng hồ và ý nghĩa timestamp ở driver trước khi ước lượng độ trễ. Hai cột của khung ảnh đầu tiên trong log là 0,006992 s khi đo và 0,036992 s khi nhận. Chọn nhầm cột đã thêm 30 ms. Trên robot thật, mình sẽ ghi cả hai mốc rồi xem hiệu của chúng có ổn định suốt chuyến chạy hay không.
