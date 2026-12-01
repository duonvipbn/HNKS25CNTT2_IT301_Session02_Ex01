# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của `i` với danh sách 4 đơn

Điều kiện cũ là `i < len(orders) - 1`, nên với `len(orders) == 4`, `i` chỉ có thể là `0, 1, 2`. Đơn ở vị trí `3` (`DH1004`) không bao giờ được xét. Điều kiện đúng là `i < len(orders)`.

## 2. Bảng chạy tay lần tra `DH0903` với mã cũ

| Lượt | `i` | `checked` | Đơn đang xét | Ghi chú |
|---|---:|---:|---|---|
| 1 | 0 | 1 | DH0901 – Đã giao | Không khớp; `i` tăng lên 1 |
| 2 | 1 | 1 | DH0902 – Đã hủy | Chạy `continue` trước khi tăng `i` |
| 3 trở đi | 1 | 1 | DH0902 – Đã hủy | Trạng thái lặp lại mãi |

Từ lượt 2, `i` không thay đổi vì nhánh `continue` bỏ qua `i += 1`. Điều kiện `i < 2` luôn đúng nên vòng lặp không dừng.

## 3. Sửa vòng lặp

Dòng `continue` trong nhánh đơn đã hủy bỏ qua lệnh `i += 1`. Bản sửa không dùng `continue`: mỗi lượt cộng một vào `checked`, chỉ so mã nếu đơn chưa hủy, rồi tăng `i`. Vì vậy `i` tăng ở mọi lượt.

## 4. Đơn đã hủy và số đơn đã xét

Quy ước yêu cầu tính cả đơn đã hủy. Mã cũ gặp đơn hủy thì `continue` trước `checked += 1`, vì thế không cộng đơn này vào bộ đếm. Bản sửa tăng `checked` trước khi kiểm tra trạng thái.

Tra `DH0902` phải trả về `(None, 3)`: mã này thuộc đơn đã hủy nên được coi như không có; vị trí `1` không được trả về như một đơn tìm thấy.

## 5. Số đơn đã xét

- Tốt nhất: 1 đơn, khi mã cần tìm nằm ở vị trí đầu tiên và đơn đó chưa hủy.
- Xấu nhất: `n` đơn, khi mã nằm ở vị trí cuối, không tồn tại, hoặc chỉ xuất hiện ở đơn đã hủy. Khi không có kết quả, phải xét hết danh sách.

## 6. Bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `today`, mã `DH1002` | `(1, 2)` | `(1, 2)` |
| Mã ở cuối | `today`, mã `DH1004` | `(3, 4)` | `(3, 4)` |
| Mã không có | `today`, mã `DH9999` | `(None, 4)` | `(None, 4)` |
| Danh sách rỗng | `[]`, mã `DH1001` | `(None, 0)` | `(None, 0)` |
| Qua đơn hủy | `week`, mã `DH0903` | `(2, 3)` | `(2, 3)` |
| Mã của đơn hủy | `week`, mã `DH0902` | `(None, 3)` | `(None, 3)` |
