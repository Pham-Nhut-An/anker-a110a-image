# Ảnh cho sạc Anker

Đưa ảnh bất kỳ lên màn hình pin sạc dự phòng Anker Prime A110A (26K, 300W) qua Bluetooth. App Anker chỉ cho chọn hình có sẵn, trang này cho dùng ảnh của bạn.

Tác giả: [Pham-Nhut-An](https://github.com/Pham-Nhut-An)

**Mở app: https://jardani-pham.work/anker-a110a-image/**

Hoặc tải `index.html` về rồi mở bằng Chrome hay Edge.

## Cách dùng

1. Tắt hẳn app Anker trên điện thoại, vì sạc chỉ nhận một kết nối.
2. Mở trang bằng Chrome hoặc Edge trên máy tính có Bluetooth.
3. Bấm nút trên sạc cho màn hình sáng, rồi bấm **Kết nối** và chọn sạc.
4. Lần đầu, sạc sẽ chờ bạn bấm nút trên thân máy để cho phép.
5. Bấm **Mở ảnh** (hoặc thả, dán ảnh vào trang), kéo để canh khung, lăn chuột để phóng to, rồi bấm **Gửi ảnh**. Để sạc gần máy khoảng 10–20 giây.
6. Chờ màn hình chuyển sang đồng hồ. Ảnh nằm phía sau giờ.

Muốn bỏ ảnh, bấm **Về đồng hồ gốc**.

Mỗi lần kết nối, app cũng chỉnh giờ trên sạc theo múi giờ của máy bạn, và hiện pin, nhiệt độ, công suất từng cổng.

## Máy nào dùng được

| Thiết bị | Tình trạng |
| --- | --- |
| A110A, firmware v0.0.5.2, gửi từ Windows 11 | Chạy được |
| Các mẫu Anker khác | Chưa thử. Có mẫu dùng lệnh khác nên có thể không nhận ảnh |
| iPhone | Safari không hỗ trợ Web Bluetooth. Có thể thử app Bluefy, chưa kiểm tra |
| Android, macOS | Chưa thử |

## Riêng tư

Trang không gửi gì lên mạng: ảnh đi thẳng từ máy bạn sang sạc. Trang chỉ lưu một mã ngẫu nhiên trong trình duyệt để sạc nhớ máy bạn. Không cần tài khoản Anker.

Nếu gặp lỗi, mở **Nhật ký kỹ thuật** và chép nội dung vào mục Issues. Xem lại nhật ký trước khi đăng công khai.

## Lưu ý

Dự án cá nhân, không thuộc Anker và không được Anker hỗ trợ. Trang chỉ gửi lệnh kết nối, đọc trạng thái và đổi hình, không đụng tới firmware. Bạn tự chịu rủi ro khi dùng.

## Tham khảo

Giao thức Bluetooth dựa trên tài liệu công khai của [LYJW131/anker-prime-desktop](https://github.com/LYJW131/anker-prime-desktop), [orangeboyChen/ha-anker](https://github.com/orangeboyChen/ha-anker), [flip-dots/SolixBLE](https://github.com/flip-dots/SolixBLE), [Goldfishy56/Anker-Time-Left](https://github.com/Goldfishy56/Anker-Time-Left) và [atc1441/Anker_Prime_BLE_hacking](https://github.com/atc1441/Anker_Prime_BLE_hacking). Lệnh đổi hình của A110A được tìm ra từ bản ghi Bluetooth trên máy của tác giả.

## Bản quyền

Phông chữ Be Vietnam Pro và Space Grotesk dùng theo giấy phép SIL OFL 1.1, nhúng sẵn trong trang.

© 2026 Pham-Nhut-An. Bạn được dùng app miễn phí. Vui lòng không sửa rồi đăng lại khi chưa hỏi tác giả.
