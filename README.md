# Học Thẻ — Kinh tế chính trị Mác–Lênin

Website học bằng thẻ ghi nhớ miễn phí, chạy hoàn toàn bằng một file `index.html` trên GitHub Pages.

## Tính năng

- **Thẻ ghi nhớ:** lật thẻ, trộn thẻ, đánh dấu đã thuộc / chưa thuộc, dùng phím Space và phím mũi tên.
- **Học:** trắc nghiệm từng câu, chấm ngay, gom câu sai để ôn lại.
- **Kiểm tra:** mỗi câu giữ nguyên một cụm cố định gồm câu hỏi và 4 đáp án A/B/C/D, không trộn đáp án; mỗi lần bấm vào Kiểm tra, hệ thống chỉ trộn lại thứ tự câu hỏi trong đề 10, 20, 30 hoặc tối đa 45 câu và loại toàn bộ câu của đề ngay trước đó để tránh lặp lại; chọn đáp án là biết đúng/sai ngay, nếu sai đáp án đúng hiện ngay bên dưới câu đó; nộp bài xem điểm tổng.
- **Ghép cặp:** ghép khái niệm với định nghĩa, tính thời gian và số lượt chọn.
- **Danh sách thẻ:** tìm kiếm, lọc theo chủ đề, bấm vào thẻ để học ngay.
- **Thêm thẻ của anh:** thêm từng thẻ hoặc nhập nhiều thẻ theo mẫu `Mặt trước | Mặt sau`, tải bộ thẻ JSON. Thẻ tự thêm và tiến độ được lưu trên trình duyệt.

## Bộ thẻ mặc định

182 thẻ thuộc 6 chủ đề, được viết lại để ôn các khái niệm trọng tâm của học phần Kinh tế chính trị Mác–Lênin. Bộ thẻ không sao chép nguyên văn ngân hàng câu hỏi từ tài liệu nguồn.

## Cập nhật nội dung

Sửa mảng `BASE_CARDS` trong `index.html`, mỗi thẻ gồm:

```js
["Chủ đề", "Mặt trước", "Mặt sau", "Gợi nhớ"]
```

Sau đó đẩy file mới lên nhánh `main`, GitHub Pages sẽ tự cập nhật.
