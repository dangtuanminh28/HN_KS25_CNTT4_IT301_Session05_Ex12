# Phân tích và thiết kế: dọn danh sách đơn tại chỗ

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `remove_cancelled` | order: list[mã(str), trạng thái(str)]| Số đơn bị hủy và danh sách chưa bị hủy | Bẫy 1: xóa sạch <br> Bẫy 2: Trả 0 và list giữ nguyên hoặc list thành rỗng|
| `keep_last` | orders: list, k(int) | Số đơn bị hủy và chỉ giữ tại chỗ k đơn cuối list theo đúng thứ tự; trả về số đơn đã bỏ | Bẫy 3: <br> k >= số đơn -> 0 giữ nguyên <br> k <= 0 -> list rỗng và trả số đơn đã có |
| `cleanup_message` | orders: list, k(int) | In ra "Đã xóa (đơn bị hủy) đơn hủy, bỏ (đơn đã bỏ) đơn cũ, còn <đơn còn lại> đơn" | Bẫy 4: list truyền vào vẫn là cùng một list |

## 2. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch
Code cũ: for order in orders: if hủy: orders.remove(order)

VD: Chạy 7 đơn hàng
- Chỉ số 0, đọc GF1 (Done): giữ nguyên
- Chỉ số 1, đọc GF2 (Cancelled): remove xóa GF2, list còn [GF1, GF3, GF4, GF5, GF6, GF7]
- Chỉ số 2, đọc GF4 (Done): GF3 (Cancelled) đã nhảy xuống chỉ số 1 nên không bao giờ được đọc
- Chỉ số 3, đọc GF5 (Pending): giữ nguyên
- Chỉ số 4, đọc GF6 (Cancelled): remove xóa GF6, list còn [GF1, GF3, GF4, GF5, GF7]
- Chỉ số 5: hết list, dừng

Vì sao sót: xóa một phần tử khi đang duyệt làm các phần tử sau dồn lên một ô, nên phần tử ngay sau đơn vừa xóa bị nhảy qua. Kết quả còn GF3 (đã hủy) và chỉ đếm được 2 đơn thay vì 3

Số tham chiếu phải dịch: remove(GF2) dịch 5 tham chiếu, remove(GF6) dịch 1, tổng 6. Chưa kể mỗi remove còn phải tìm lại từ đầu list
## 3. Cách dọn một lượt; chạy tay ví dụ
- Dùng 2 chỉ số: read (duyệt mỗi đơn đúng một lần), (write là ô kế tiếp để ghi đơn được giữ)
- Đơn không hủy thì ghi vào orders[write] rồi write += 1. Đơn hủy thì bỏ qua. Cuối cùng del orders[write:] cắt phần thừa ở đuôi

| Bước | Chỉ số đọc | Chỉ số ghi | List |
|---|---|---|---|
| Đầu | | 0 | GF1, GF2, GF3, GF4, GF5, GF6, GF7 |
| GF1 (giữ) | 0 | 0 -> 1 | GF1, GF2, GF3, GF4, GF5, GF6, GF7 |
| GF2 (hủy) | 1 | 1 | không đổi |
| GF3 (hủy) | 2 | 1 | không đổi |
| GF4 (giữ) | 3 | 1 -> 2 | GF1, GF4, GF3, GF4, GF5, GF6, GF7 |
| GF5 (giữ) | 4 | 2 -> 3 | GF1, GF4, GF5, GF4, GF5, GF6, GF7 |
| GF6 (hủy) | 5 | 3 | không đổi |
| GF7 (giữ) | 6 | 3 -> 4 | GF1, GF4, GF5, GF7, GF5, GF6, GF7 |
| Cắt đuôi | | 4 | del orders[4:] -> GF1, GF4, GF5, GF7; đã xóa 7 - 4 = 3 |

Đơn hủy liền nhau (GF2, GF3) cùng bị bỏ qua vì read luôn tiến đủ từng đơn, không bị dồn ô

## 4. keep_last có ghi đè không
Không. Vì start = n - k, bước i đọc ô start + i và ghi ô i, chạy i từ 0 tăng dần. Vì start >= 1 (khi k < n) nên ô đọc luôn nằm sau ô ghi; ô i chỉ bị ghi sau khi nó đã được đọc ở bước i - start (nếu i >= start)

## 5. Cách orders = [o for o in orders if ...]
Không. Vì câu lệnh tạo list mới rồi gán cho tên orders bên trong hàm. Tên này chỉ là biến cục bộ, còn list mà màn hình và bộ đếm doanh thu đang tham chiếu không bị sửa. 

Kiểm chứng: gọi hàm đó với a = [...], b = a, sau đó a is b vẫn là True nhưng a vẫn còn nguyên các đơn hủy list cũ không được dọn

## 6. Lệnh cắt đuôi
Lệnh cắt đuôi: del orders[write:] xóa n - write ô, tối đa n thao tác. Nó chỉ là một lượt tuyến tính thêm vào sau vòng lặp O(n), nên tổng vẫn là O(n) + O(n) = O(n); Big-O của hàm không đổi
## 7. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật | Bẫy |
|---|---|---|---|
| 7 đơn của ví dụ, remove_cancelled | Trả về 3, còn GF1, GF4, GF5, GF7 | Giống mong đợi | 1 |
| [DONE, PENDING], remove_cancelled | Trả về 0, list giữ nguyên | Giống mong đợi | 2 |
| [CANCELLED, cancelled], remove_cancelled | Trả về 2, list rỗng | Giống mong đợi | 2 |
| 4 đơn, keep_last với k = 4 và k = 10 | Trả về 0, giữ nguyên | Giống mong đợi | 3 |
| 4 đơn, keep_last với k = 0 và k = -2 | Trả về 4, list [] | Giống mong đợi | 3 |
| same = orders, gọi cleanup_message, rồi same is orders | True | True | 4 |
| 200.000 đơn (cứ 3 đơn có 1 đơn hủy), k = 1000 | In ra "Đã xóa 66667 đơn hủy, bỏ 132333 đơn cũ, còn 1000 đơn, đơn đầu GF198500" dưới 1 giây | Giống mong đợi | 5 |

## 8. Độ phức tạp

| Cách | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Bản cũ | O(n^2) | O(1)
| remove_cancelled | O(n) | O(1)
| keep_last | O(n), O(1) khi k >= n | O(1)