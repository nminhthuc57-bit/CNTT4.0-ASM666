# CNTT4.0-ASM666 – Ứng dụng nhận diện khuôn mặt

Ứng dụng web chạy hoàn toàn trên trình duyệt (GitHub Pages), không cần máy chủ.

## Tính năng

1. **Nhận diện khuôn mặt** theo thời gian thực qua camera, hỗ trợ **nhiều khuôn mặt cùng lúc**.
2. **Đăng ký khuôn mặt**: nhập tên và lưu đặc trưng khuôn mặt để nhận diện trong các lần sau.

Dữ liệu được lưu **cục bộ trong trình duyệt** (`localStorage`). Không có ảnh hay dữ liệu nào được gửi lên máy chủ; chỉ lưu vector đặc trưng 128 số cho mỗi mẫu.

## Cách sử dụng

1. Mở trang web và chờ trạng thái **“Sẵn sàng”** (lần đầu cần tải mô hình AI từ CDN).
2. Bấm **Bật camera** và cho phép trình duyệt truy cập camera.
3. Để đăng ký một người:
   - Nhập tên vào ô **Nhập tên người**.
   - Nếu có nhiều khuôn mặt trong khung hình, **bấm vào khuôn mặt** cần lưu (khung chuyển sang màu vàng).
   - Bấm **Lưu khuôn mặt**. Nên lưu 3–5 mẫu ở các góc mặt và ánh sáng khác nhau.
4. Khung **xanh** là người đã lưu (kèm tên và độ tin cậy), khung **đỏ** là người chưa biết.
5. Dùng thanh **Độ nghiêm ngặt** để cân bằng giữa việc nhận nhầm và bỏ sót (mặc định 0.50).

### Sao lưu dữ liệu

- **Xuất file**: tải danh sách khuôn mặt về dạng JSON.
- **Nhập file**: nạp lại file JSON đã xuất (gộp vào dữ liệu hiện có).
- **Xóa tất cả**: xóa toàn bộ dữ liệu đã lưu trên trình duyệt này.

> Dữ liệu gắn với từng trình duyệt và từng tên miền. Xóa dữ liệu duyệt web sẽ làm mất danh sách, vì vậy hãy xuất file để sao lưu.

## Triển khai lên GitHub Pages

1. Đưa `index.html` và `README.md` vào nhánh `main` của repo.
2. Vào **Settings → Pages**, chọn **Deploy from a branch**, nhánh `main`, thư mục `/ (root)`, rồi **Save**.
3. Truy cập: `https://nminhthuc57-bit.github.io/CNTT4.0-ASM666/`

Camera chỉ hoạt động trên **HTTPS** (hoặc `localhost`), GitHub Pages đã đáp ứng điều này.

## Công nghệ

- [`@vladmandic/face-api`](https://github.com/vladmandic/face-api) (TensorFlow.js) – phát hiện, landmark và nhận diện khuôn mặt
- HTML, CSS, JavaScript thuần – một file `index.html` duy nhất
- `localStorage` để lưu dữ liệu

## Cấu trúc

```
├── index.html   # toàn bộ ứng dụng
└── README.md    # tài liệu này
```

## Lưu ý

- Độ chính xác phụ thuộc vào ánh sáng, góc mặt và chất lượng camera.
- Nếu hay nhận nhầm người, giảm **Độ nghiêm ngặt** xuống khoảng 0.45 và lưu thêm nhiều mẫu cho mỗi người.
- Dự án phục vụ mục đích học tập. Hãy xin phép trước khi lưu khuôn mặt của người khác.
