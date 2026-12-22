# Thiết kế giao diện bài N3 - Quán lẩu Khói Chiều

## 1. Bảng thuộc tính định vị và điểm tựa

| Thành phần | `position` | Tọa độ | `z-index` | Điểm tựa (khung định vị) |
|---|---|---|---|---|
| Phần đầu trang (`header`) | `sticky` | `top: 0` | `10` | Khung cuộn / khung nhìn (viewport) |
| Nút "Gọi đặt bàn" (`.call-button`) | `fixed` | `right: 1rem; bottom: 1rem` | `20` | Khung nhìn (viewport) |
| Thẻ món (`.menu-item`) | `relative` | *(không dời)* | *(mặc định)* | Vị trí ban đầu trong luồng tài liệu |
| Nhãn "Món mới" (`.new-tag`) | `absolute` | `top: 0.75rem; right: 0.75rem` | *(mặc định)* | Thẻ món `.menu-item` chứa nó |

## 2. Xử lý thứ tự lớp (`z-index`)
- Trong `index.html`, nút `<a class="call-button">` được viết **trước** `<main>` và các thẻ `<article class="menu-item">`.
- Nếu bỏ `z-index` của nút, cả nút (`fixed`) và thẻ món (`relative`) đều có thứ tự lớp mặc định ngang nhau nên phần tử viết sau trong HTML (thẻ món) sẽ nằm đè lên phần tử viết trước (nút).
- Gán `z-index: 10` cho `header` và `z-index: 20` cho `.call-button` (đều là số nhỏ ≤ 100) đảm bảo hai thành phần này luôn nổi lên trên thẻ món khi cuộn trang.

## 3. Xử lý khoảng đệm (chống che/đè chữ ở 390 px)
- **Tên món (`.menu-item h3`):** `padding-right: 5rem;` để chừa không gian cho nhãn "Món mới" ở góc trên bên phải.
- **Chân trang (`footer`):** `padding: 1rem 1rem 5rem;` để khi cuộn xuống cuối trang, nội dung địa chỉ không bị nút "Gọi đặt bàn" che mất.