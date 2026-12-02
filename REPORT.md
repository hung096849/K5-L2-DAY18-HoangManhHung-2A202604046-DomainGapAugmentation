# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202604046
Link fork GitHub: https://github.com/hung096849/K5-L2-DAY18-HoangManhHung-2A202604046-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): máy cá nhân macOS, GPU chip Apple (mps)

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Lệnh `labels` cho kết quả: tập test_real giữ 121 box, chỉnh 2, thêm 4, xóa 20; tập real_train giữ 146, chỉnh 16, thêm 17, xóa 15. Lỗi gặp nhiều nhất của nhãn gán sẵn là gán `person` cho người đang đi xe máy hoặc xe đạp, trong khi quy tắc chỉ gán `person` cho người đi bộ hoặc đứng, ví dụ ở ảnh r012, nên tôi xóa các box này. Trường hợp khó quyết định là box nắp capo ở mép dưới ảnh r030: đó không phải một xe khác trên đường nhưng vẫn là phần nhìn thấy của một ô tô, nên tôi giữ nhãn `car`.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 67.6

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 47.7 | 63.4 | 32.0 | 74.3 |
| synth_only | 32.2 | 47.8 | 16.7 | 99.8 |

Model synth_only đạt AP50 99.8 trên ảnh mô phỏng nhưng chỉ 32.2 trên ảnh thật, nên domain gap là 67.6 điểm AP50. Trong results/synth_only_misses.jpg, ở ảnh r011 model bỏ sót chiếc xe tải hộp màu trắng ở giữa đường, dù vẫn tìm được xe con màu trắng ngay phía trước. Tôi cho rằng nguyên nhân là ảnh CARLA có ít xe tải, chủ yếu là xe con, nên model chưa học được dáng xe tải hộp vuông. Khác biệt rõ nhất giữa ảnh thật và ảnh mô phỏng là ánh sáng và bóng râm: ảnh thật có bóng cây và độ tương phản mạnh, còn ảnh CARLA có ánh sáng đều và màu phẳng hơn.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Tôi không lọc ảnh synthetic mà lấy ngẫu nhiên với seed 0, chỉ thay đổi số lượng. thu1 thêm 200 ảnh synth vào 30 ảnh thật với giả thuyết AP50 thật sẽ tăng. Kết quả AP50 thật giữ nguyên 47.7: car tăng từ 63.4 lên 69.7 nhưng person giảm từ 32.0 xuống 25.7, vì ảnh synth có nhiều xe nhưng ít người. Vì vậy tôi giảm số ảnh synth. thu2 dùng 100 ảnh synth, AP50 thật tăng lên 49.9 (person 33.8), nên tôi giữ mức 100 ảnh. thu3 giữ nguyên thu2 và chỉ thêm augmentation đơn giản fliplr 0.5. AP50 thật tăng lên 52.6 (car 70.9, person 34.3) và precision tăng lên 74.0; trong results/thu3_batch.jpg ảnh lật ngang vẫn giữ box đúng vật thể. thu4 giữ nguyên thu3 và thêm augmentation nâng cao: dán tối đa 4 người cắt từ simulator vào một bản sao của mỗi ảnh thật (offline paste_person). Trong results/thu4_augmented.jpg người được dán trông khá tự nhiên và box đúng vị trí. Recall tăng lên 58.3 nhưng precision giảm còn 67.9 và AP50 thật chỉ đạt 50.7, nghĩa là model đưa ra nhiều dự đoán sai hơn, nên tôi không giữ thu4.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 47.7 | 63.4 | 32.0 | 55.1 | 70.7 | 74.3 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 32.2 | 47.8 | 16.7 | 28.3 | 92.3 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 52.6 | 70.9 | 34.3 | 55.9 | 74.0 | 99.8 |
| thu4 | 30+100+30 | 400 | 480 | 10 | 50.7 | 69.2 | 32.2 | 58.3 | 67.9 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 49.9 | 66.1 | 33.8 | 55.9 | 71.7 | 98.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 47.7 | 69.7 | 25.7 | 58.3 | 68.5 | 99.8 |

Cấu hình đã chọn: thu3 (AP50 thật 52.6, +4.9 so với real_only).

Cấu hình được chọn là thu3 (30 ảnh thật, 100 ảnh synth, fliplr 0.5), đạt AP50 thật 52.6, cao hơn real_only 4.9 điểm. Giới hạn của bằng chứng là cả 24 ảnh test_real vừa dùng để so vừa dùng để chọn cấu hình, và mỗi lượt chỉ chạy một seed, nên chênh lệch vài điểm giữa các lượt (ví dụ thu3 so với thu4) có thể do ngẫu nhiên. Kết quả cần được xác nhận lại trên tập chấm riêng hoặc với nhiều seed.
