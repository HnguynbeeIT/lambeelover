# lambeelover

Ứng dụng web cặp đôi tương tác thời gian thực (**love-web — Ngôi nhà số của 2 đứa mình**) xây dựng bằng **Node.js**, **Express**, **Socket.IO**, **Multer** và **PostgreSQL**, hỗ trợ nhắn tin trực tiếp và tải lên hình ảnh kỷ niệm.

## Tính năng nổi bật

- **Nhắn tin trực tiếp thời gian thực:** Đồng bộ tin nhắn tức thì giữa hai người thông qua **Socket.IO**.
- **Tải lên hình ảnh kỷ niệm:** Xử lý upload tệp tin an toàn bằng **Multer** và phục vụ tài nguyên qua thư mục `public/`.
- **Lưu trữ dữ liệu tập trung:** Kết nối cơ sở dữ liệu **PostgreSQL (`pg`)** qua `server.js`.

## Công nghệ sử dụng (Tech Stack)

- **Backend:** Node.js, Express (`^4.18.2`), `server.js`
- **Thời gian thực (Realtime):** Socket.IO (`^4.7.2`)
- **Lưu trữ & Cơ sở dữ liệu:** PostgreSQL (`pg ^8.22.0`), Multer (`^1.4.5-lts.1`)
- **Giao diện tĩnh:** Thư mục `public/`

## Hướng dẫn cài đặt & khởi chạy

```bash
# 1. Clone repository
git clone https://github.com/HnguynbeeIT/lambeelover.git
cd lambeelover

# 2. Cài đặt các gói phụ thuộc
npm install

# 3. Khởi chạy máy chủ
npm start
```

---
## Hệ Sinh Thái HNG, Tác Giả & Bản Quyền (HNG Ecosystem & License)

**lambeelover** — Powered by HNT là sản phẩm thuộc hệ sinh thái [HNG — Hyper Next Generation Group](https://hng-hypernextgenerationgroup.vercel.app/):

- **Tập đoàn chủ quản:** [HNG — Hyper Next Generation Group](https://hng-hypernextgenerationgroup.vercel.app/)
- **Công nghệ & Hạ tầng (HNT):** [Hyper Next Technologies](https://hng-hypernextgenerationgroup.vercel.app/) — Kiến trúc hệ thống, phát triển phần mềm & giải pháp công nghệ
- **Âm nhạc & Nội dung (HNM):** [Hyper Next Media](https://hng-hypernextgenerationgroup.vercel.app/) — Sản xuất âm nhạc, truyền thông & nội dung số đa nền tảng
- **Tác giả:** Nguyễn Ngọc Hà Nguyên — `@_hnguynbee.hng_` ([HnguynbeeIT](https://github.com/HnguynbeeIT)) • [Portfolio](https://hanguynbeeit-portfolio.vercel.app/)
- **Hỗ trợ & Liên hệ kỹ thuật:** `hnguynbee.hng@gmail.com` • `hnbeestudio@gmail.com`
- **Giấy phép:** Phát hành dưới giấy phép MIT License © 2026 Nguyễn Ngọc Hà Nguyên — [HNG (Hyper Next Generation Group)](https://hng-hypernextgenerationgroup.vercel.app/).
