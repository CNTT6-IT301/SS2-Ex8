# Phân tích lỗi – Bài 08: Phân trang lịch sử đơn hàng

## Câu 1. Số trang

7 // 3 = 2, phép chia nguyên làm mất trang cuối thiếu đơn.

Công thức làm tròn lên chỉ dùng số nguyên: `(n_orders + size - 1) // size`

Kiểm tra với size = 3:
- 6 đơn: (6 + 2) // 3 = 2
- 7 đơn: (7 + 2) // 3 = 3
- 0 đơn: (0 + 2) // 3 = 0

## Câu 2. Vị trí bắt đầu

Với trang 1, mã cũ tính `start = 1 * 3 = 3`. Đơn mới nhất nằm ở vị trí 0 trong `newest_first`, nên trang 1 bị lệch 3 đơn và bắt đầu từ DH8004.

Sửa: `start = (page - 1) * size`

## Câu 3. Trang 0

Với `page = 0`, `start = 0 * 3 = 0` nên lát cắt lấy đúng 3 đơn mới nhất.

Cần kiểm tra `page < 1` hoặc `page > total_pages(len(orders), size)` trước khi lấy đơn, nếu đúng thì trả về `[]`.

## Câu 4. Bộ nhớ của lát cắt đảo ngược

`orders[::-1]` tạo thêm 50.000 phần tử với khách có 50.000 đơn. Bộ nhớ phụ của `get_page` hiện tại là O(n).

## Câu 5. Viết lại get_page chỉ tạo size phần tử

Đơn mới nhất của trang `page` nằm ở vị trí `len(orders) - (page - 1) * size - 1` trong `orders`. Các đơn của trang đi lùi từ vị trí này xuống, tối đa `size` đơn, dừng ở vị trí 0 nếu trang cuối thiếu đơn.

Chạy tay trang 2 (7 đơn, 3 đơn mỗi trang):
- `total_pages` = 3, trang 2 hợp lệ
- `end = 7 - 1 * 3 = 4`
- `start = max(4 - 3, 0) = 1`
- Duyệt i = 3, 2, 1 → DH8004, DH8003, DH8002

## Câu 6. Bảng độ phức tạp của get_page

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |
