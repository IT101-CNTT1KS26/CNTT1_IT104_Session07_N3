### 1. Thuộc tính `position` và điểm tựa

| Thành phần | `position` | Điểm tựa (khung định vị) |
|---|---|---|
| Nút "Gọi đặt bàn" (`.call-button`) | `fixed` | Khung nhìn (viewport) của trình duyệt |
| Phần đầu trang (`header`) | `sticky` | Khung cuộn / khung nhìn (viewport) |
| Nhãn "Món mới" (`.new-tag`) | `absolute` | Thẻ món `.menu-item` chứa nó (vì `.menu-item` có `position: relative`) |

### 2. Giải thích vì sao bỏ `z-index` của nút thì nút bị thẻ món đè dù là `fixed`

Khi cả nút `.call-button` (`position: fixed`) và thẻ món `.menu-item` (`position: relative`) đều không có `z-index` (hoặc cùng giá trị `auto`), trình duyệt sẽ xếp lớp theo **thứ tự viết trong mã HTML** — phần tử nào viết sau sẽ nằm đè lên phần tử viết trước.

Trong tệp `index.html`, thẻ `<a class="call-button">` nằm **trước** `<main>` và các thẻ `<article class="menu-item">`. Vì vậy, khi cuộn trang qua vùng danh sách món, các thẻ `.menu-item` sẽ đè lên nút `.call-button` dù nút đó đang dùng `position: fixed`. Thêm `z-index: 20` cho `.call-button` sẽ ép nút luôn nằm ở lớp trên cùng so với các thẻ món.

### 3. Kết quả kiểm tra ở 390 px

| Kiểm | Kết quả mong đợi |
|---|---|
| Cuộn 300 px, 600 px, cuộn hết trang | Nút cách mép phải và mép dưới khung nhìn 16 px; chuột phải vào giữa nút, chọn Kiểm tra: phần tử là nút |
| Cuộn hết trang | Dòng địa chỉ ở chân trang nằm trọn phía trên nút |
| Nhãn "Món mới" | Cách viền trên và viền phải thẻ 12 px; không đè lên chữ của tên món |