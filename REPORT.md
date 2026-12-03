# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603170
Link fork GitHub: https://github.com/Anhnato/K5-L2-Lab-Day18-NGUYENHUUHUYANH-2A202603170DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): GPU RTX 3050

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Sau rà nhãn, 24 ảnh test có 106 box `car` và 23 box `person`; so với nhãn gán sẵn, kết quả là giữ nguyên 120, chỉnh 5, thêm 1 và xóa 18 box. Với 30 ảnh train, có 145 box `car` và 16 box `person`; so với nhãn gán sẵn, kết quả là giữ nguyên 137, chỉnh 6, thêm 10 và xóa 34 box. Một lỗi gán nhãn điển hình là mô hình tạo box thừa cho ô tô nhỏ ở xa hoặc bỏ vật ở mép ảnh, trong khi người có thể bị nhầm với vật che. Trong `r015.jpg`, nhiều ô tô và người đứng dày đặc làm quyết định sát phần nhìn thấy khó; trong `r024.jpg`, người và các xe ở nhiều khoảng cách dễ làm box bị chọn thừa hoặc thiếu.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 62.8

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 53.8 | 66.7 | 40.8 | 81.8 |
| synth_only | 37.0 | 48.5 | 25.4 | 99.8 |

Theo hàng `synth_only`, AP50 synth 99.8 trừ AP50 thật 37.0 bằng 62.8 điểm, cho thấy mô hình chỉ học synthetic không chuyển tốt sang ảnh thật. Trong `synth_only_misses.jpg`, nhiều vật ở ảnh thật bị bỏ sót, ví dụ các xe và người nhỏ trên `r015.jpg`, `r019.jpg`, `r020.jpg` và `r028.jpg`; khung đỏ là vật chưa phát hiện, xanh là vật đã phát hiện. Ảnh thật có bề mặt, cây, ánh sáng và mức che đan xen tự nhiên, trong khi ảnh mô phỏng có khung cảnh/raster và vật thể đơn giản hơn, do đó nét, tương phản và kích thước vật thể khác.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Lượt đầu tiên ngoài hai baseline là `thu1`: giả thuyết là thêm 200 ảnh mô phỏng sẽ cung cấp thêm đa dạng cảnh và nâng AP50 trên ảnh thật. Cấu hình giữ 30 ảnh thật, thêm đúng 200 ảnh mô phỏng, không augmentation, huấn luyện 400 bước với `imgsz=480` và `freeze=10`; kết quả AP50 thật đạt 49.0, giảm 4.8 điểm so với `real_only`, trong đó AP50 car tăng nhẹ từ 66.7 lên 67.1 nhưng person giảm từ 40.8 xuống 30.9. Vì thêm synthetic làm model lệch về domain mô phỏng nhưng chưa cải thiện tổng thể, quyết định cho lượt sau là giảm số synthetic xuống 100 rồi xem ảnh `thu1_batch.jpg` có box/vật thể còn rõ và `thu1_misses.jpg` có còn bỏ sót; repo hiện chưa có lượt giảm số lượng hoặc augmentation đơn giản/nâng cao khác để so sánh.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.
| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 53.8 | 66.7 | 40.8 | 61.1 | 72.6 | 81.8 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 37.0 | 48.5 | 25.4 | 31.0 | 88.6 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 49.0 | 67.1 | 30.9 | 56.3 | 78.0 | 99.8 |

Cấu hình đã chọn là `real_only` vì trên 24 ảnh thật này, nó đạt AP50 cao nhất là 53.8, cao hơn `thu1` 4.8 điểm và cao hơn `synth_only` 16.8 điểm. Cấu hình này có recall 61.1 và precision 72.6; `thu1` có precision cao hơn 78.0 nhưng recall chỉ 56.3. Giới hạn là ba cấu hình được chọn và so sánh trên cùng 24 ảnh thật cũng dùng làm tập đánh giá; vì vậy thứ hạng có thể phụ thuộc vào mẫu ảnh, seed và ngưỡng chọn, nên kết quả chưa chắc tổng quát trên tập ngoài và cần tập chấm độc lập để xác nhận.
