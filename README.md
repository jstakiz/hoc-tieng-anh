# Học tiếng Anh mỗi ngày

Ứng dụng web học tiếng Anh dành cho người Việt, chạy hoàn toàn trên trình duyệt (một file `index.html`, không cần cài đặt).

- **Từ vựng** theo 4 bậc: Cơ bản A1–A2, Trung cấp B1, Khá B2, Nâng cao C1 (IELTS)
- **Kiểm tra**: chọn nghĩa, nghe và chọn, viết từ
- **Phát âm**: kiểm tra phát âm bằng micro (nhận diện giọng nói), ghi âm và nghe lại, các âm người Việt hay nói sai
- **Ghép câu**: luyện ngữ pháp theo từng bậc
- **IELTS**: Reading, Listening, Writing (Task 1, Task 2), Speaking (Part 1–3)
- **Lộ trình**: ước tính thời gian đạt mục tiêu, 4 giai đoạn có mốc cần đạt, lịch học mẫu, kế hoạch 20 phút mỗi ngày, mẹo học, lỗi hay mắc, nguồn học miễn phí

Đề và bài mẫu IELTS được soạn theo dạng đề, không phải đề thi thật.

## Dùng như app trên điện thoại

Mở trang bằng Safari (iPhone) hoặc Chrome (Android) → **Chia sẻ / Menu** → **Thêm vào Màn hình chính**.

## Giọng đọc
Giọng mẫu được thu sẵn thành file mp3 trong thư mục `audio/` bằng mô hình mã nguồn mở [Kokoro-82M](https://github.com/hexgrad/kokoro) (giấy phép Apache 2.0), nên app phát được tiếng trên mọi điện thoại mà không cần giọng đọc của máy. Nếu thiếu file, app dùng giọng đọc của trình duyệt.

## Nhận diện giọng nói trên máy
Nếu dịch vụ nhận diện giọng nói của Google trên điện thoại bị lỗi, tab Phát âm có chế độ **"Nhận diện trên máy"**. Chế độ này chạy bộ nhận diện [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) (WebAssembly, giấy phép Apache 2.0, xem `asr/LICENSE`) với mô hình `streaming-zipformer-en-2023-06-26`. Lần đầu dùng sẽ tải khoảng 85 MB.
