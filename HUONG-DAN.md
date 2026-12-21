# Smart Task Manager — Hướng dẫn sử dụng (bản MVP 1.0)

## Mở ứng dụng (không cần cài gì)

1. Tải file `smart-task-manager.zip` về máy.
2. Nhấp chuột phải vào file zip, chọn **Extract All / Giải nén tất cả**. Bạn được thư mục `smart-task-manager`.
3. Mở thư mục đó, nhấp đúp vào file **index.html**. Ứng dụng mở trong trình duyệt (nên dùng Chrome hoặc Edge).
4. Mẹo: sau khi mở, bấm Ctrl + D để lưu trang vào dấu trang, lần sau mở nhanh hơn.

Không cần mạng, không cần tài khoản. Dữ liệu được lưu ngay trong trình duyệt trên máy bạn.

## Dùng hằng ngày

- **Thêm việc:** gõ một câu vào ô trên cùng rồi nhấn Enter, ví dụ
  `Gửi báo cáo quý cho sếp trước 17h thứ 6, khoảng 2 tiếng, quan trọng #congviec`.
  Ứng dụng tự điền form; bạn kiểm tra rồi bấm **Lưu**. Ứng dụng đề xuất chỗ trống trong lịch, bấm **Áp dụng**.
- Các từ ứng dụng hiểu: ngày (`hôm nay`, `mai`, `thứ 6`, `t5 tuần sau`, `25/12`, `cuối tuần`, `trong tuần`, `cuối tháng`),
  giờ (`17h`, `5h chiều`, `9:30`), thời lượng (`2 tiếng`, `30 phút`, `mất 1,5h`),
  hạn cố định (`trước`, `hạn chót`, `deadline`, `nộp`), mức quan trọng (`quan trọng`, `gấp`, `rất quan trọng`, `không gấp`),
  danh mục (`#congviec`, `#canhan`).
- **Kế hoạch đầu ngày:** lần đầu mở ứng dụng mỗi ngày, bạn xác nhận giờ rảnh hôm nay, đánh dấu các khối hôm qua, rồi bấm **Đề xuất lịch**.
- **Chen task:** bấm **Chen task**, chọn task và giờ. Các khối tự động phía sau được đẩy lùi; khối đã khóa giữ nguyên.
- **Sửa giờ một khối:** bấm **Sửa giờ** (màn Hôm nay) hoặc bấm vào khối (màn Lịch tuần). Khối sửa tay tự động được khóa.
- **Xong việc:** bấm **Đã làm** trên khối, hoặc **Xong task** rồi ghi thời gian thực tế. Con số này giúp ứng dụng học tốc độ của bạn.
- **Giờ rảnh:** màn **Giờ rảnh** có mẫu giờ mỗi tuần, giờ chỉnh riêng cho từng ngày, và sự kiện cố định (họp, hẹn).

## Quan trọng: sao lưu

Dữ liệu chỉ nằm trong trình duyệt này. Xóa lịch sử duyệt web, đổi trình duyệt hoặc đổi máy sẽ **mất dữ liệu**.
Mỗi tuần vào **Cài đặt → Xuất file sao lưu** và cất file `.json` vào nơi an toàn (ví dụ OneDrive cá nhân).
Khi đổi máy: mở ứng dụng trên máy mới, vào **Cài đặt → Nhập từ file sao lưu**.

## Các file trong thư mục

| File | Việc nó làm |
| --- | --- |
| index.html | Trang chính |
| css/style.css | Giao diện, màu sắc |
| js/utils.js | Hàm tiện ích ngày giờ |
| js/storage.js | M8 Lưu trữ, sao lưu |
| js/availability.js | M5 Giờ rảnh, sự kiện cố định |
| js/estimate.js | M4 Ước tính thời gian |
| js/priority.js | M3 Điểm ưu tiên |
| js/scheduler.js | M6 Lập lịch |
| js/parser.js | M1 Hiểu câu tiếng Việt |
| js/app.js | M2 Quản lý task, M7 các màn hình |
