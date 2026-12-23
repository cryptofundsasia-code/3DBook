# 3DBook · Vật lý 11

Sách tương tác tiếng Việt cho bài **Con lắc đơn**. Tải index.html rồi mở trong trình duyệt, không cần cài thư viện hay chạy máy chủ. Giọng đọc tiếng Việt tùy thuộc trình duyệt và thiết bị.

## Gợi ý lên lớp

1. **Khám phá** — Cho học sinh dự đoán chu kỳ khi tăng chiều dài dây gấp bốn lần. Mở Mã thí nghiệm và nhấn Chạy và so sánh.
2. **Thực hành** — Chọn kết quả 1 m, kéo mô hình để xoay. Đặt lại, chọn tốc độ 0,25× và theo dõi góc lệch. Mỗi lần nhấn nút tiến sẽ dừng hoạt ảnh và cộng 0,05 s.
3. **Vận dụng** — Tìm chiều dài cho chu kỳ gần 2 s. Chọn đáp án để đọc giải thích.

Dùng phím trái/phải, vuốt trên giấy hoặc chọn mục lục để chuyển phần. Chỉnh chiều dài sẽ đưa con lắc về góc thả 10°. Mô hình dùng xấp xỉ góc nhỏ, không ma sát, g = 9,81 m/s².

## Mã nguồn

Toàn bộ CSS, Canvas với phép chiếu phối cảnh 3D và JavaScript nằm trong index.html. Sửa mảng pages để thay nội dung và câu hỏi. Hàm draw dựng hình, frame cập nhật theo thời gian, init tính chu kỳ. Hàm measure nhận tối đa 30 lệnh do_chu_ky(0.50), mỗi dòng một lệnh, chiều dài 0,25–2 m theo bước 0,05 m. Web Worker xử lý các lệnh này, với phương án tính trực tiếp nếu trình duyệt chặn Worker. Không chạy JavaScript tùy ý.

Có thể phục vụ trực tiếp từ thư mục gốc của nhánh main bằng dịch vụ lưu trữ web tĩnh.
