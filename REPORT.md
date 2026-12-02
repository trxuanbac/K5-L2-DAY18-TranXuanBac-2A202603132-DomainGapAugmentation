# Báo cáo Day 18

Mã số: 2A202603132

Link fork GitHub: <https://github.com/trxuanbac/K5-L2L3-Lab-Day18-TranXuanBac-2A202603132-DomainGap-Augmentation>

Nơi train và thiết bị (CPU/GPU): Kaggle, GPU CUDA (thiết bị `0` trong log).

## 1. Dữ liệu và rà nhãn

Sau khi rà, tập `test_real` có 24 ảnh với 106 box `car` và 32 box `person`. So với nhãn gán sẵn, tập này giữ 137 box, chỉnh 0, thêm 1 và xóa 6. Tập `real_train` có 30 ảnh với 139 box `car` và 13 box `person`. Tập này giữ 149 box, chỉnh 0, thêm 3 và xóa 28.

Ở `r045.jpg`, box `car` ở cạnh dưới ảnh được xóa vì nó khoanh nắp capo xe gắn camera. Ở `r060.jpg`, bản rà bổ sung một box cho xe ở xa gần giữa đường. `r058.jpg` là trường hợp khó vì người đi bộ đứng sát nhau và vùng che mặt làm ranh giới giữa các box khó thấy.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 53.2

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 55.0 | 62.9 | 47.1 | 83.8 |
| synth_only | 46.8 | 50.9 | 42.7 | 100.0 |

Khi train bằng 448 ảnh CARLA, `synth_only` đạt AP50 100.0 trên ảnh mô phỏng và 46.8 trên ảnh thật. Trên tập thật, kết quả thấp hơn `real_only` 8.2 điểm. Trong `r011.jpg`, xe tải thùng ở làn bên trái có box đỏ, tức là không có dự đoán khớp theo tiêu chí đánh giá. Đuôi thùng trắng nằm trên phần gầm tối trong cảnh có bóng cây và vùng sáng mạnh. Trong ảnh CARLA minh họa ở batch huấn luyện, ánh sáng và bố cục thay đổi theo cảnh mô phỏng. Chênh lệch về bối cảnh và tương phản là một giả thuyết cho lỗi này. [Ảnh lỗi của synth_only](results/synth_only_misses.jpg) · [Batch của thu3](results/thu3_batch.jpg)

## 3. Quá trình thử nghiệm

Các lượt thử đều dùng 30 ảnh thật, seed 0, ngân sách cấu hình 400 bước, kích thước 480 và freeze 10. Ảnh CARLA được lấy theo seed, không lọc theo thời tiết, số vật thể hay danh sách loại trừ. `thu2`, `thu3` và `thu4` lấy cùng nhóm 100 ảnh vì dùng cùng seed và điều kiện chọn.

- `thu1` thêm 200 ảnh CARLA để kiểm tra liệu dữ liệu mô phỏng có giúp trên ảnh thật. AP50 thật đạt 67.0, tăng 12.0 điểm so với `real_only`. Lượt sau giảm số ảnh CARLA để kiểm tra ảnh hưởng của lượng dữ liệu.
- `thu2` giảm còn 100 ảnh CARLA. AP50 thật đạt 61.9, giảm 5.1 điểm so với `thu1`. Lượt sau giữ nhóm 100 ảnh để đo riêng tác động của lật ngang.
- `thu3` bật `fliplr: 0.5` để kiểm tra ảnh hưởng của việc đổi vị trí trái và phải trong ảnh. AP50 thật đạt 64.2, tăng 2.3 điểm so với `thu2`. Trong ảnh batch, mảnh cảnh `r059.jpg` cho thấy các box vẫn bám theo xe sau biến đổi. Lượt sau giữ lật ngang và thêm mosaic. [Batch của thu3](results/thu3_batch.jpg)
- `thu4` thêm `mosaic: 0.5` để kiểm tra việc ghép cảnh có cải thiện phát hiện hay không. AP50 thật đạt 69.5, tăng 5.3 điểm so với `thu3`. Ở ô trên cùng bên trái của batch, box người vẫn bám quanh người cạnh xe buýt. Một số box xe dừng sát mép vùng ghép do vật thể bị cắt, nên có ít thông tin hình dạng hơn. Lượt này có AP50 thật cao nhất và được chọn để kết luận. [Batch của thu4](results/thu4_batch.jpg)

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 55.0 | 62.9 | 47.1 | 53.6 | 75.5 | 83.8 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 46.8 | 50.9 | 42.7 | 37.0 | 92.7 | 100.0 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 69.5 | 68.5 | 70.6 | 61.6 | 85.0 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 67.0 | 72.7 | 61.4 | 61.6 | 78.7 | 97.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 64.2 | 68.7 | 59.8 | 60.9 | 80.0 | 100.0 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 61.9 | 69.1 | 54.7 | 58.0 | 79.2 | 100.0 |

Cấu hình được chọn là **`thu4`**. AP50 thật đạt 69.5, tăng 14.5 điểm so với 55.0 của `real_only`. AP50 của `person` tăng từ 47.1 lên 70.6, còn `car` tăng từ 62.9 lên 68.5. `thu1` đạt AP50 `car` cao hơn, ở mức 72.7, trong khi `thu4` đứng đầu khi lấy trung bình cả hai lớp. Vì cùng 24 ảnh và một seed được dùng để so và chọn cấu hình, mức tăng 14.5 điểm có thể thay đổi trên tập ảnh độc lập hoặc khi lặp với seed khác.
