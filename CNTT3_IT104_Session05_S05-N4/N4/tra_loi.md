# Báo cáo kiểm tra phông chữ — Tiệm may áo dài Lụa Mây (N4)

## 1\. Số tệp phông thẻ Network tải về ở mỗi trang (lọc Font, tắt bộ nhớ đệm)

> \*\*Lưu ý:\*\* Trong dữ liệu bạn đã gửi ở trên, kết quả kiểm tra `kiem\_tra.py` mới ghi nhận trạng thái quy tắc CSS (`style\_2.css`), chưa có ảnh chụp hoặc danh sách tên tệp `.woff2` thực tế từ tab \*\*Network\*\* trên trình duyệt của bạn. Hãy mở DevTools (`F12`), bật \*\*Disable cache\*\*, chọn tab \*\*Network\*\* -> lọc \*\*Font\*\*, tải lại từng trang rồi điền chính xác tên tệp vào các ô `\[...]` dưới đây.

* **Trang `index.html`**:

  * Số tệp phông tải về: `\[Điền số lượng tệp đo được, ví dụ: 2]`
  * Tên các tệp: `\[Điền tên các tệp .woff2 tải về ở index.html, ví dụ: Lexend vietnamese, Literata vietnamese]`
* **Trang `dat-lich.html`**:

  * Số tệp phông tải về: `\[Điền số lượng tệp đo được, ví dụ: 2]`
  * Tên các tệp: `\[Điền tên các tệp .woff2 tải về ở dat-lich.html, ví dụ: Lexend vietnamese, Literata vietnamese]`

*Giải thích thêm:* Số tệp phông tải về không bằng số độ đậm đã khai báo vì Google Fonts chia mỗi họ phông thành nhiều tệp theo bảng chữ (`vietnamese`, `latin-ext`, `latin`...) và trình duyệt chỉ tải các nhánh bảng chữ cần thiết cho nội dung trang; đồng thời mỗi tệp của `Lexend` và `Literata` có thể phủ nhiều độ đậm.

\---

## 2\. Rendered Fonts và giải thích

|Phần tử|Rendered Fonts|Ghi chú / Giải thích|
|-|-|-|
|`h1` của hai trang |`Literata`|Tiêu đề chính dùng `Literata` độ đậm `700`|
|Liên kết `"Đặt lịch đo"`|`Lexend`|Kế thừa từ `body` và đặt `font-weight: 500` trên `nav a`|
|Ô `"Kiểu áo"`|`Lexend`|Dùng `Lexend` theo quy định phông cho nội dung/bảng trên trang|
|Nhãn `"Họ tên"`|`Lexend`|Kế thừa `Lexend` từ `body` và có quy tắc `label { font-weight: 500; }` |
|Ô nhập `"Họ tên"` |`Điền phông thực tế đo được ở ô input`|Các phần tử điều khiển biểu mẫu như `<input>` không tự kế thừa `font-family` từ `body` theo mặc định của trình duyệt nếu không khai báo `font-family: inherit`, nên trình duyệt hiển thị bằng phông mặc định riêng của điều khiển biểu mẫu trên hệ điều hành|



