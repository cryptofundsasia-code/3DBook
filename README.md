# 3DBook · Sách tương tác tiếng Việt

[Mở Địa lý 10](https://cryptofundsasia-code.github.io/3DBook/#dia-ly) · [Mở Vật lý 11](https://cryptofundsasia-code.github.io/3DBook/#vat-ly)

Chọn môn ở góc trên bên trái hoặc mở Mục lục. Tải index.html và mở trực tiếp để học ngoại tuyến. Giọng đọc tùy trình duyệt và thiết bị.

## Địa lý 10 · Chuyển động của Trái Đất

1. **Ngày và đêm** — Theo dõi chấm đỏ ở Việt Nam trong 24 giờ tính từ giữa trưa. Góc nhìn từ cực Bắc vẫn hiển thị chấm đỏ khi điểm quan sát bị khuất trên địa cầu. Mỗi bước bằng 1 giờ.
2. **Quỹ đạo** — Kéo thanh vị trí từ 0° đến 360° hoặc bấm Bắt đầu. Mốc 0° ứng với xuân phân. Mỗi bước bằng 1/48 vòng.
3. **Các mùa** — Chọn 22/6 và 22/12, so sánh ánh sáng ở hai cực. Tên mùa theo Bắc bán cầu.

Mô hình giáo khoa dùng quỹ đạo tròn chiếu nghiêng, tốc độ góc đều và ngày phân, chí gần đúng. Hình phóng to bên phải minh họa vùng chiếu sáng với cực Bắc hướng lên. Kích thước và khoảng cách không theo tỉ lệ.

Đường bờ giản lược từ [Natural Earth 1:110m](https://www.naturalearthdata.com/downloads/110m-physical-vectors/110m-land/) thuộc phạm vi công cộng. Phông [Be Vietnam Pro](https://fonts.google.com/specimen/Be+Vietnam+Pro) nhúng dạng WOFF2 qua Fontsource, giấy phép SIL OFL 1.1 nằm cuối index.html.

## Vật lý 11 · Con lắc đơn

1. **Khám phá** — Cho học sinh dự đoán chu kỳ khi tăng chiều dài dây gấp bốn lần. Mở Mã thí nghiệm và nhấn Chạy và so sánh.
2. **Thực hành** — Chọn kết quả 1 m, kéo mô hình để xoay. Đặt lại, chọn tốc độ 0,25× và theo dõi góc lệch. Mỗi lần nhấn nút tiến sẽ dừng hoạt ảnh và cộng 0,05 s.
3. **Vận dụng** — Tìm chiều dài cho chu kỳ gần 2 s. Chọn đáp án để đọc giải thích.

Dùng phím trái/phải, vuốt trên giấy hoặc chọn mục lục để chuyển phần. Chỉnh chiều dài sẽ đưa con lắc về góc thả 10°. Mô hình dùng xấp xỉ góc nhỏ, không ma sát, g = 9,81 m/s².

## Mã nguồn

Toàn bộ CSS, Canvas với phép chiếu phối cảnh 3D và JavaScript nằm trong index.html. Sửa mảng pages để thay nội dung và câu hỏi. Hàm draw dựng hình, frame cập nhật theo thời gian, init tính chu kỳ. Hàm measure nhận tối đa 30 lệnh do_chu_ky(0.50), mỗi dòng một lệnh, chiều dài 0,25–2 m theo bước 0,05 m. Web Worker xử lý các lệnh này, với phương án tính trực tiếp nếu trình duyệt chặn Worker. Không chạy JavaScript tùy ý.

Có thể phục vụ trực tiếp từ thư mục gốc của nhánh main bằng dịch vụ lưu trữ web tĩnh.
