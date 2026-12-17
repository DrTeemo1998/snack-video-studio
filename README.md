# Snack Studio — Làm video sắp xếp đồ ăn vặt

Web cá nhân chuyên làm video **sắp xếp đồ ăn vặt** dạng dọc 9:16, chạy hoàn toàn trên trình duyệt (GitHub Pages), không cần đăng nhập hay máy chủ.

## Tính năng

- **6 mẫu dựng sẵn**: khay kẹo pastel, hộp bánh quy, kệ snack restock, bàn tiệc sinh nhật, khay trái tim, đêm xem phim.
- **12 loại đồ ăn vặt vẽ vector**: kẹo gói, kẹo mút, bánh quy, donut, cupcake, snack gói, nước ngọt, sô-cô-la, bắp rang, macaron, sữa hộp, dâu tây.
- **Tải ảnh đồ ăn thật** của bạn lên làm sticker tròn.
- **5 bố cục sắp xếp**: khay 3×3, hộp 4 ngăn, kệ 3 tầng, vòng tròn, trái tim — tự xếp lại ngay ngắn.
- **5 màu nền**: hồng pastel, bạc hà, kem sữa, xanh trời, đêm ASMR.
- **Kéo thả** từng món, chỉnh kích thước, xoay, đổi màu, nhân đôi, xóa.
- **4 hiệu ứng xếp món**: nảy lên từng món (pop), rơi xuống khay, trượt vào từ hai bên, xoay rồi đứng yên.
- **Tiếng "pop" ASMR** tổng hợp bằng WebAudio khi từng món vào khay.
- **Tiêu đề, dòng chữ nhỏ, tên kênh/watermark** hiển thị trực tiếp trên video.
- **Xuất video** 5–15 giây (WebM, hoặc MP4 nếu trình duyệt hỗ trợ) kèm âm thanh, và **xuất ảnh bìa PNG**.
- **Gợi ý ý tưởng video + caption + hashtag**, sao chép một chạm.
- Dự án tự lưu trong `localStorage` của trình duyệt.

## Cách dùng

1. Chọn mẫu dựng sẵn hoặc tự thêm từng món vào khay.
2. Kéo thả, đổi màu, viết tiêu đề và tên kênh.
3. Bấm **Xem thử hiệu ứng** để kiểm tra nhịp xếp món.
4. Bấm **Xuất video**, tải về rồi đăng Facebook Reels / TikTok.

> Lưu ý: xuất video dùng `MediaRecorder` + `canvas.captureStream`. Chrome trên máy tính cho kết quả tốt nhất; một số trình duyệt iPhone có thể không hỗ trợ tải video — khi đó hãy xuất ảnh bìa PNG.

## Công nghệ

HTML/CSS/JavaScript thuần, một file `index.html` duy nhất, không thư viện ngoài. Đồ ăn được vẽ bằng Canvas 2D.
