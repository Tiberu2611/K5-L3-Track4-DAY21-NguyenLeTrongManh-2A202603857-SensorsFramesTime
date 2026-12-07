# Báo cáo Lab Day 21: Cảm biến, hệ toạ độ và thời gian

## 1. Dự đoán

Điền mục này **trước** khi viết mã, và không sửa lại sau đó. Bạn sẽ đối chiếu dự đoán với kết quả ở mục 6.

| # | Câu hỏi | Dự đoán và lý do |
|---|---|---|
| 1 | Robot đứng yên mà điểm LiDAR vẫn lệch khỏi cọc trong ảnh. Nguyên nhân là gì? | Mình dự đoán phép biến đổi từ LiDAR sang camera sai góc quay hoặc vị trí tương đối. Khi robot và cọc đều đứng yên, sai số hình học này vẫn làm điểm chiếu lệch khỏi cọc. |
| 2 | Khi robot chạy, điểm LiDAR lệch thêm theo hướng chạy. Nguyên nhân là gì? | Mình dự đoán thời điểm quét LiDAR và thời điểm chụp ảnh bị ghép lệch nhau. Robot đã đi thêm một đoạn giữa hai lần đo, nên dùng cùng một tư thế cho cả hai sẽ làm cọc lệch dọc theo hướng chuyển động. |
| 3 | Loại lệch nào thay đổi theo khoảng cách tới vật, và thay đổi thế nào? | Với cùng một sai số tịnh tiến ngang, độ lệch trên ảnh giảm gần theo 1/Z, với Z là độ sâu của cọc trong hệ camera. Cọc xa gấp đôi sẽ lệch khoảng một nửa số pixel. Sai số góc quay nhỏ tạo độ lệch pixel gần như không đổi theo Z ở cùng hướng nhìn. |
| 4 | Loại lệch nào thay đổi theo vận tốc, và thay đổi thế nào? | Với cùng độ trễ, độ lệch vị trí khi chạy thẳng xấp xỉ tốc độ nhân độ trễ. Vì vậy mình dự đoán độ lệch tính bằng mét ở S1 gấp đôi S2. Khi quay tại chỗ, độ lệch góc cũng tăng theo tốc độ quay. |
| 5 | Đoạn nào (S0 đứng yên, S1 chạy 1,5 m/s, S2 chạy 0,75 m/s, S3 quay 90°/s) đo độ lệch thời gian rõ nhất? | Mình chọn S3. Ở tốc độ quay 90°/s, ghép lệch 10 ms đã làm hướng nhìn khác nhau 0,9°. Ngay cả cọc ở xa cũng dịch trên ảnh, nên dễ nhận ra khi ghép sai thời điểm. |
| 6 | Khi mất GNSS 30 s, nguồn nào đáng tin nhất: IMU, encoder hay giữ nguyên mẫu GNSS cuối? | Mình chọn encoder nếu robot đang chạy và bánh ít trượt. Encoder vẫn đo được quãng đường qua số vòng bánh xe. Giữ mẫu GNSS cuối sẽ bỏ qua quãng đường đó, còn sai số gia tốc cố định của IMU tích lũy thành sai số vị trí tăng theo bình phương thời gian. |

## 2. Cảm biến (CP1)

Các số đo dưới đây lấy từ `results/cp1_sensors.json` trên log của MSHV `2A202603857`. Mỗi khoảng mất mẫu được tính từ mẫu cuối trước khoảng trống đến mẫu kế tiếp.

| Luồng | Tần số đo được (Hz) | Khoảng mất mẫu (thời điểm, độ dài) | Độ cũ p95 của mẫu khi có ảnh (ms) |
|---|---|---|---|
| camera | 29,9904 | Từ 14,207201 s, dài 66,119 ms và từ 17,607203 s, dài 66,674 ms | — |
| LiDAR | 9,9995 | Không phát hiện | 93,79 |
| odom | 100,0000 | Không phát hiện | 9,84 |
| GNSS | 10,0000 | Từ 11,950 s, dài 3,100 s | 2 018,58 |

Trong thử nghiệm mất GNSS 30 s, robot đi được 45 m. Encoder có sai số vị trí cuối nhỏ nhất (0,459 m), tiếp theo là IMU (14,546 m). Giữ mẫu GNSS cuối cho sai số 45,000 m.

Nếu gia tốc đo được lệch một lượng cố định `b` và trạng thái ban đầu chính xác, tích phân lần đầu cho sai số vận tốc `Δv = b·t`. Tích phân lần hai cho sai số vị trí `Δp = b·t²/2`. Vì vậy, khi thời gian mất GNSS tăng gấp đôi, phần sai số vị trí do độ lệch gia tốc tăng gấp bốn.

## 3. Bảng chẩn đoán (CP4, CP5)

| Triệu chứng | Nguyên nhân | Phép thử để phân biệt | Số đo trên log của bạn | Cách sửa | Sửa ở đâu |
|---|---|---|---|---|---|
| Ở S0, tâm LiDAR chiếu sang trái tâm cọc trên ảnh từ 14,03 đến 17,19 px. | Có cả sai góc quay quanh trục z và sai vị trí theo trục y. | Khớp độ lệch ngang của 5 cọc theo độ sâu Z (m). Mô hình cho Δu ≈ −17,94 + 22,15/Z (px). Thành phần góc làm điểm lệch trái, còn thành phần tịnh tiến bù lại một phần, rõ nhất ở cọc gần. | Sau tinh chỉnh, θ = −1,289° và d = +3,849 cm. RMS tái chiếu giảm từ 16,220 px xuống 0,066 px. | Quét lưới góc quay và độ dịch ngang trên S0, chọn cặp cho RMS tái chiếu nhỏ nhất. | Hàm `refine_extrinsics` trong `starter/extrinsics.py` cập nhật `T_B_L` theo quy ước của lab. Kết quả nằm trong `results/calib_corrected.json`. |
| Khi chưa bù thời gian, vị trí cọc trong hệ thế giới dịch theo hướng chạy so với S0. Độ dịch là +0,1510 m ở S1 và +0,0763 m ở S2. | Dấu thời gian đầu vòng LiDAR trễ. Dùng mốc này để tra tư thế khiến cọc được đặt quá xa theo hướng chạy. | Dùng cùng hiệu chuẩn CP4 và so hai tốc độ. Khi tốc độ giảm một nửa, độ dịch cũng giảm gần một nửa. Kiểm tra độc lập bằng sai số pixel khi quay ở S3. | Tỷ số S1/S2 là 1,98. Với τ = 100,5 ms, độ dịch còn +0,21 mm ở S1 và +0,82 mm ở S2. | Tính thời điểm từng điểm bằng `scan_stamp − τ + t_rel`, rồi nội suy tư thế tại thời điểm điểm đó và tại thời điểm chụp ảnh. | Trên robot, sửa mốc đầu vòng tại driver LiDAR. Trong lab, `starter/timing.py` bù τ ở bước ghép dữ liệu và dùng `t_meas` cho ảnh. Chỉ bù τ một lần. |

[Độ lệch ngang theo độ sâu của cọc](../results/fig_cp4_du_vs_Z.png) · [Sai số tái chiếu theo độ trễ ở S0–S3](../results/fig_cp5_cost.png)

## 4. Đo được và không đo được

1. Vì sao từ dữ liệu này chỉ xác định được ᶜT_L, mà không tách được lỗi của ᴮT_L với lỗi của ᴮT_C? Phép chiếu tâm cọc chỉ phụ thuộc vào tích `inv(T_B_C) @ T_B_L`. Nếu cùng quay hoặc dịch cả cụm cảm biến so với đế robot, phép biến đổi chung triệt tiêu trong tích này và các pixel dự đoán vẫn như cũ. Vì vậy lab chọn `T_B_C` làm mốc và áp dụng phần hiệu chỉnh vào `T_B_L`.
2. Khi τ lần lượt bằng **90, 100 và 110 ms**, RMS của S0 lần lượt là **0,96 / 0,93 / 0,94 px**. Robot đứng yên nên thay đổi thời điểm hầu như chỉ làm thay đổi nhiễu tư thế. Ở S2, robot chạy chậm và đường sai số cũng khá phẳng (**0,94 / 0,92 / 0,92 px**). Ở S1, robot chạy nhanh hơn và đáy rõ hơn (**1,51 / 1,00 / 1,44 px**). S3 cho đáy nhọn nhất (**17,06 / 1,52 / 15,75 px**) vì khi quay 90°/s, chỉ 10 ms đã làm hướng nhìn đổi 0,9°. [Các đường `curves.S0`–`curves.S3`](../results/cp5_time.json) · [Hình so sánh](../results/fig_cp5_cost.png)
3. Nếu chỉ có log đứng yên thì tìm được gì, không tìm được gì? Muốn hiệu chuẩn lại sau va chạm thì log cần có những đoạn chuyển động nào? Ở S0, các cọc tại nhiều độ sâu cho phép ước lượng sai góc quay và độ dịch ngang giữa hai cảm biến. Dịch thời điểm ghép mẫu khi robot đứng yên vẫn cho cùng một tư thế, nên mọi giá trị độ trễ đều cho cùng phép chiếu. Sau va chạm, nên ghi một đoạn đứng yên để hiệu chuẩn hình học, rồi chạy thẳng ở hai tốc độ và quay tại chỗ để đo độ trễ và kiểm tra ảnh hưởng của chuyển động.
4. Hiệu chuẩn ban đầu cho τ = **110,0 ms**. Sau CP4, τ = **100,5 ms**, nên chênh lệch ban đầu trừ đã sửa là **+9,5 ms**. Khi robot quay, cả góc lắp sai lẫn thời điểm sai đều có thể dịch cọc theo phương ngang trên ảnh. Với hiệu chuẩn ban đầu, giá trị τ làm RMS nhỏ nhất đã bù một phần sai số góc. Đo sai số hình học ở S0 trước giúp tách hai hiệu ứng. [Kết quả ước lượng τ](../results/cp5_time.json)

## 5. Bốn lỗi cài sẵn

| Lỗi | Triệu chứng (thông báo của test trước khi sửa) | Nguyên nhân | Cách sửa |
|---|---|---|---|
| B1 `camera.normalize` | Với pixel (720, 400), `test_normalize_b1` trên ảnh 1280 × 720 kỳ vọng (0,10, 0,05) nhưng hàm ban đầu trả (0,45, −0,30). | Hàm trừ nhầm tọa độ tâm ảnh, dùng cy cho u và cx cho v. Với ảnh vuông có tâm chính giữa, cx = cy nên phép thử đó bỏ sót lỗi. | Tính x = (u − cx)/fx và y = (v − cy)/fy, lấy cx từ `K[0, 2]` và cy từ `K[1, 2]`. |
| B2 `frames.chain` | Trong `test_chain_order_b2`, phần tịnh tiến của `chain(A, B)` ban đầu là (1; 2; 0), còn `A @ B` cho (−1; 0; 0). | Mỗi ma trận mới được nhân vào bên trái nên hàm trả về `B @ A`. Khi đó vectơ dịch chuyển của B không được quay theo A. | Đổi bước tích lũy thành `out = out @ T`. Với `A @ B`, điểm chịu phép biến đổi B trước rồi mới đến A. |
| B3 `frames.R_B_from_C` | Trong `test_R_B_from_C_slide29_b3`, vectơ (1; 0,5; 10) trong hệ camera cho kết quả ban đầu (10; 1; −0,5) trong hệ robot. Giá trị đúng là (10; −1; −0,5). | Ma trận gán nhầm `y_B = x_C`. Trục x của camera hướng sang phải, còn trục y của robot hướng sang trái. | Đổi phần tử hàng 2, cột 1 từ +1 thành −1. Phép đổi trục đúng là `(x_B, y_B, z_B) = (z_C, −x_C, −y_C)`. |
| B4 `timing.camera_time` | Trong `test_camera_time_b4`, hai ảnh chụp lúc 1,00 và 2,00 s được hàm ban đầu gán mốc 1,03 và 2,03 s. | Hàm đọc `t_recv`, bao gồm 30 ms truyền ảnh. Tra odom theo mốc đó sẽ lấy tư thế muộn 30 ms. | Trả về `cam["t_meas"]` để dùng tư thế tại giữa thời gian phơi sáng. |

## 6. Đối chiếu dự đoán

| # | Đối chiếu với log cá nhân |
|---|---|
| 1 | **Đúng.** Ngay khi đứng yên, RMS là 16,220 px. Chỉ cần hiệu chỉnh góc và vị trí tương đối của hai cảm biến, RMS đã giảm còn 0,066 px. |
| 2 | **Đúng.** Cùng dùng hiệu chuẩn CP4, khi thay τ từ 0 thành 100,5 ms thì độ dịch dọc hướng chạy ở S1 giảm từ +151,0 mm xuống +0,21 mm. |
| 3 | **Đúng với từng thành phần.** Thành phần tịnh tiến theo mô hình là +22,15/Z px, tức +3,87 px ở 5,72 m và +0,64 px ở 34,68 m. Nó bù một phần thành phần góc −17,94 px. Vì hai thành phần trái dấu, độ lệch tổng đo được ở cọc xa (−17,19 px) lại lớn hơn về độ lớn so với cọc gần (−14,03 px). |
| 4 | **Đúng trong sai số đo.** Khi chưa bù τ, tỷ số độ dịch S1/S2 là 1,98, gần tỷ số tốc độ 2,00. Các ước lượng τ độc lập từ độ dịch và tốc độ là 100,64 ms ở S1 và 101,60 ms ở S2. |
| 5 | **Đúng.** Tăng τ từ 100 lên 110 ms làm RMS ở S3 tăng từ 1,52 lên 15,75 px. Cùng thay đổi ấy ở S2 cho RMS xấp xỉ 0,92 px ở cả hai mốc. |
| 6 | **Đúng trên log này.** Sau 30 s, encoder lệch 0,459 m, IMU lệch 14,546 m và giữ mẫu GNSS cuối lệch 45,000 m. |

## 7. Deskew

Trên 32 vòng quét khi quay ở S3, trung vị RMS khoảng cách từ điểm tường tới đường thẳng giảm từ **0,14006 m** xuống **0,01687 m** sau deskew. Robot quay khoảng 9° trong một vòng quét 100 ms, nên hai đầu của bức tường được ghi từ hai hướng khác nhau. Đưa từng điểm về hệ đế robot tại đầu vòng bằng tư thế ở thời điểm đo giúp bức tường thẳng lại. [Số đo](../results/cp5_deskew.json) · [Hình trước và sau deskew](../results/fig_cp5_deskew.png)

Deskew cần mốc đầu vòng, thời gian tương đối của từng điểm và tư thế robot. Sai số ngoại chuẩn hoặc độ trễ chung giữa hai cảm biến vẫn có thể làm cả bức tường lệch vị trí dù tường đã thẳng.

## 8. Giới hạn

- Các cọc mô phỏng đứng yên, có bán kính và nhãn đã biết. Trên robot thật, cọc bị che hoặc ghép nhầm với vật khác có thể kéo lệch cả góc hiệu chuẩn lẫn τ.
- Log dùng một độ trễ chung và có odom để nội suy tư thế. Nếu đồng hồ hai cảm biến trôi dần hoặc bánh xe trượt, một giá trị τ có thể khớp đoạn này nhưng cho sai số lớn ở đoạn khác. Khi đó cần kiểm tra lại trên các khoảng thời gian riêng và với mốc vị trí độc lập.
- Kết quả encoder tốt nhất chỉ áp dụng cho thử nghiệm mất GNSS này. Trên nền trơn, bánh có thể quay dù robot dịch chuyển rất ít, làm encoder ước lượng quá quãng đường.
