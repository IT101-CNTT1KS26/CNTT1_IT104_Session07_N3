# Nhật ký làm bài N3 - Nút "Gọi đặt bàn" cố định của quán lẩu

- **Ngày thực hiện:** 22/12/2026
- **Nội dung:** Hoàn thiện bố cục định vị (`sticky`, `fixed`, `relative`, `absolute`), xử lý thứ tự lớp `z-index` và tránh che khuất nội dung ở màn hình 390 px.

## Các bước đã thực hiện
1. Thêm `position: sticky; top: 0; z-index: 10;` cho `header` để thanh điều hướng dính ở mép trên khi cuộn và nằm trên các thẻ món.
2. Thêm `position: fixed; right: 1rem; bottom: 1rem; z-index: 20;` cho `.call-button` để nút cố định ở góc dưới bên phải khung nhìn và luôn nổi trên danh sách món.
3. Đặt `position: relative;` cho `.menu-item` để làm điểm tựa định vị cho nhãn "Món mới" mà không làm xê dịch thẻ.
4. Đặt `position: absolute; top: 0.75rem; right: 0.75rem; margin: 0;` cho `.new-tag` để ghim nhãn gọn ở góc trên bên phải mỗi thẻ món.
5. Thêm `padding-right: 5rem;` cho `.menu-item h3` để trên màn hình 390 px tên món dài không bị nhãn "Món mới" đè lên chữ.
6. Cập nhật `padding: 1rem 1rem 5rem;` cho `footer` để khi cuộn hết trang dòng địa chỉ nằm trọn phía trên nút "Gọi đặt bàn".

## Kiểm tra kết quả
- Chạy `python N3/kiem_tra.py` (hoặc `cd N3` rồi `python kiem_tra.py`).
- Kiểm tra trên trình duyệt ở chế độ thiết bị **390 px**:
  - Cuộn 300 px, 600 px, cuộn hết trang: nút cách mép phải và mép dưới khung nhìn 16 px, luôn nằm trên thẻ món.
  - Cuộn hết trang: dòng địa chỉ ở chân trang nằm trọn phía trên nút.
  - Nhãn "Món mới": cách viền trên và viền phải thẻ 12 px, không đè lên chữ của tên món.