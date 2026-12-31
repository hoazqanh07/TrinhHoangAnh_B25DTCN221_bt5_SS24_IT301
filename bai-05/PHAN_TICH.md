# Phân tích và thiết kế: ghép phụ kiện theo ngân sách FPT Shop

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh mục | Không | `<stt>. <mã> \| <tên> \| <giá>`, cuối: `Có <n> phụ kiện` | Rỗng: `Có 0 phụ kiện` |
| 2. Ghép vừa đúng | Ngân sách (`str`) | `<ngân sách>: <cặp>, <s> bước` hoặc `<ngân sách>: không có hai món nào vừa đúng, <s> bước` | Bẫy 1 (180.000đ): không có cặp, 7 bước. Bẫy 2 (500.000đ): ghép `FS207` + `FS209`. Sai tiền: `Lỗi: Số tiền phải là số nguyên từ 1000 đến 50000000` |
| 3. Ghép sát nhất | Ngân sách (`str`) | `<ngân sách>: <cặp>, còn dư <số tiền>` | Bẫy 3 (< tổng 2 món rẻ nhất / < 2 món): `<ngân sách>: không đủ mua hai món`. Sai tiền: `Lỗi: Số tiền phải là số nguyên từ 1000 đến 50000000` |
| 4. Thêm phụ kiện | Giá (`str`), mã (`str`), tên (`str`) | `Đã thêm <mã> ở vị trí <i>` (tính từ 1) | Bẫy 4: `FS208` (250.000đ) chèn giữa `FS207` và `FS209`. Sai giá/mã/tên hoặc trùng mã: in `Lỗi: ...`, không thêm |
| 5. Thoát | `"5"` (`str`) | `Danh mục có <n> phụ kiện. Tạm biệt!` | Nhập ngoài `1-5`: báo lỗi lựa chọn và lặp lại menu |

## 2. Luồng chương trình

1. Khởi tạo `catalog = make_catalog()` và tập `codes = {item[1] for item in catalog}`.
2. Lặp vô hạn: in menu -> nhập lựa chọn -> rẽ nhánh 1–5 (bọc `try/except ValueError` in `Lỗi: <thông báo>`).
   - 1: Duyệt `catalog` in từng món và tổng số lượng.
   - 2: `check_amount` -> `exact_pair` -> in kết quả và số bước.
   - 3: `check_amount` -> `closest_pair` -> in kết quả và tiền dư.
   - 4: `add_accessory` (kiểm tra giá, mã, trùng mã, tên rồi chèn đúng vị trí) -> in vị trí.
   - 5: In tổng số phụ kiện và `break`.

## 3. Các bước, lưu đồ của exact_pair; chạy tay

**Các bước:**
- B1: Khởi tạo `lo = 0`, `hi = len(catalog) - 1`, `steps = 0`.
- B2: Lặp khi `lo < hi`.
- B3: Tăng `steps += 1`, tính `total = catalog[lo][0] + catalog[hi][0]`.
- B4: Nếu `total == budget` -> trả `(catalog[lo], catalog[hi], steps)`.
- B5: Nếu `total < budget` -> `lo += 1`; ngược lại -> `hi -= 1`.
- B6: Hết vòng lặp -> trả `(None, None, steps)`.

**Chạy tay 800.000đ:**

| Bước | lo | hi | Tổng | So với ngân sách | Dịch |
|---|---|---|---|---|---|
| 1 | 0 (90.000) | 7 (890.000) | 980.000 | > 800.000 | `hi -= 1` |
| 2 | 0 (90.000) | 6 (650.000) | 740.000 | < 800.000 | `lo += 1` |
| 3 | 1 (150.000) | 6 (650.000) | 800.000 | == 800.000 | Dừng, trả `FS201 + FS202` |

**Chạy tay 180.000đ:**

| Bước | lo | hi | Tổng | So với ngân sách | Dịch |
|---|---|---|---|---|---|
| 1 | 0 (90.000) | 7 (890.000) | 980.000 | > 180.000 | `hi -= 1` |
| 2 | 0 (90.000) | 6 (650.000) | 740.000 | > 180.000 | `hi -= 1` |
| 3 | 0 (90.000) | 5 (490.000) | 580.000 | > 180.000 | `hi -= 1` |
| 4 | 0 (90.000) | 4 (390.000) | 480.000 | > 180.000 | `hi -= 1` |
| 5 | 0 (90.000) | 3 (250.000) | 340.000 | > 180.000 | `hi -= 1` |
| 6 | 0 (90.000) | 2 (250.000) | 340.000 | > 180.000 | `hi -= 1` |
| 7 | 0 (90.000) | 1 (150.000) | 240.000 | > 180.000 | `hi -= 1` (`lo == hi`, dừng) |

## 4. Vì sao bỏ được một món

- Điều kiện cần: danh mục phải **sắp xếp tăng dần theo giá**.
- `total < budget` bỏ được `lo`: vì `hi` là món đắt nhất chưa xét, nên `lo` ghép với bất kỳ món nào bên trái `hi` đều nhỏ hơn `budget`.
- `total > budget` bỏ được `hi`: vì `lo` là món rẻ nhất chưa xét, nên `hi` ghép với bất kỳ món nào bên phải `lo` đều vượt `budget`.

## 5. Thiết kế closest_pair; chạy tay 1.000.000đ

- Khi `total <= budget`: cập nhật kỷ lục nếu `total > best_total` (nếu `total == budget` thì dừng luôn); tăng `lo += 1` để thử tổng lớn hơn mà không vượt ngân sách.
- Khi `total > budget`: giảm `hi -= 1`.

**Chạy tay 1.000.000đ:**

| Bước | lo | hi | Tổng | Kỷ lục | Dịch |
|---|---|---|---|---|---|
| 1 | 0 (90.000) | 7 (890.000) | 980.000 | `FS204 + FS205` (980.000) | `lo += 1` |
| 2 | 1 (150.000) | 7 (890.000) | 1.040.000 | giữ 980.000 | `hi -= 1` |
| 3 | 1 (150.000) | 6 (650.000) | 800.000 | giữ 980.000 | `lo += 1` |
| 4 | 2 (250.000) | 6 (650.000) | 900.000 | giữ 980.000 | `lo += 1` |
| 5 | 3 (250.000) | 6 (650.000) | 900.000 | giữ 980.000 | `lo += 1` |
| 6 | 4 (390.000) | 6 (650.000) | 1.040.000 | giữ 980.000 | `hi -= 1` |
| 7 | 4 (390.000) | 5 (490.000) | 880.000 | giữ 980.000 | `lo += 1` (dừng) |

Kết quả: `FS204 + FS205`, còn dư `20.000đ`.

## 6. Big-O

- `exact_pair`: cũ `O(n²)` | mới `O(n)` (tối đa `n - 1` bước).
- `closest_pair`: cũ `O(n²)` | mới `O(n)`.
- `add_accessory`: `O(n)` (tìm vị trí `O(log n)` bằng `bisect`, chèn list `O(n)`).
