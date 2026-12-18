# Báo cáo kiểm tra phông chữ — Tiệm may áo dài Lụa Mây (N4)

## 1. Số tệp phông thẻ Network tải về ở mỗi trang (lọc Font, tắt bộ nhớ đệm)

* **Trang `index.html`**:

  * Số tệp phông tải về: `2`
  * Tên các tệp: `Lexend vietnamese, Literata vietnamese`
* **Trang `dat-lich.html`**:

  * Số tệp phông tải về: `2`
  * Tên các tệp: `Lexend vietnamese, Literata vietnamese`

---

## 2. Rendered Fonts và giải thích

|Phần tử|Rendered Fonts|Ghi chú / Giải thích|
|-|-|-|
|`h1` của hai trang |`Literata`|Tiêu đề chính dùng `Literata` độ đậm `700`|
|Liên kết `"Đặt lịch đo"`|`Lexend`|Kế thừa từ `body` và đặt `font-weight: 500` trên `nav a`|
|Ô `"Kiểu áo"`|`Lexend`|Dùng `Lexend` theo quy định phông cho nội dung/bảng trên trang|
|Nhãn `"Họ tên"`|`Lexend`|Kế thừa `Lexend` từ `body` và có quy tắc `label { font-weight: 500; }` |
|Ô nhập `"Họ tên"` |`Điền phông thực tế đo được ở ô input`|Các phần tử điều khiển biểu mẫu như `<input>` không tự kế thừa `font-family` từ `body` theo mặc định của trình duyệt nếu không khai báo `font-family: inherit`, nên trình duyệt hiển thị bằng phông mặc định riêng của điều khiển biểu mẫu trên hệ điều hành|
