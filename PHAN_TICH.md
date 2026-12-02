# Phân tích và thiết kế: Tiết kiệm tích lũy Techcombank

## 1. Input / Output

**Quy tắc chung:** Mỗi tháng, lãi = `số_dư * rate_bp // 120000`; lãi được cộng ngay vào gốc. Mọi phép tính tiền dùng số nguyên đồng.

| Chức năng | Dữ liệu nhập | Kết quả khi hợp lệ | Trường hợp đặc biệt hoặc nhập sai |
|---|---|---|---|
| 1. Nhập tiền gửi và lãi suất | Tiền gửi dạng số nguyên từ 1.000.000 đến 10.000.000.000; lãi suất từ 0 đến 20%/năm, tối đa 2 chữ số thập phân (chấp nhận dấu `,` hoặc `.`) | `Đã lưu: gửi <tiền>đ, lãi <x.xx>%/năm.` | `Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000` hoặc `Lỗi: Lãi suất phải từ 0 đến 20 (%/năm), tối đa 2 chữ số thập phân`; không ghi đè dữ liệu cũ nếu lần nhập mới sai |
| 2. Số dư sau n tháng | Số tháng là số nguyên 1–600 | `Sau <n> tháng: <tiền>.` (tiền có hậu tố `đ`) | `Lỗi: Số tháng phải là số nguyên từ 1 đến 600`; lãi 0% thì số dư không đổi |
| 3. Số tháng đạt mục tiêu | Số tiền mục tiêu hợp lệ theo `parse_money` | `Cần <k> tháng để đạt <tiền>.` | Mục tiêu không lớn hơn tiền gửi: k = 0; lãi tháng bằng 0 khi chưa đạt: `Lỗi: Số dư không tăng, không bao giờ đạt mục tiêu`; quá 600 tháng: `Lỗi: Cần hơn 600 tháng để đạt mục tiêu`; mục tiêu sai: thông báo lỗi tiền của `parse_money` |
| 4. Bảng số dư cuối năm | Số năm là số nguyên 1–50 | Một dòng mỗi năm: `Năm <i>: <tiền>` | `Lỗi: Số năm phải là số nguyên từ 1 đến 50`; lãi 0% thì các năm giữ nguyên số dư |
| 5. Thoát | Không | `Cảm ơn quý khách đã sử dụng dịch vụ Techcombank!` | Không |
| Menu | Chọn 1–5 | Thực hiện chức năng tương ứng | Chọn khác 1–5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

**Chưa có dữ liệu:** Với chức năng 2–4 khi chưa nhập thành công chức năng 1, in đúng `Chưa nhập tiền gửi và lãi suất (chức năng 1).`, rồi quay lại menu.

## 2. Luồng chương trình

1. Khởi tạo `principal = None`, `rate_bp = None`.
2. Lặp menu, đọc lựa chọn. Nếu là 5 thì in lời cảm ơn và kết thúc.
3. Lựa chọn không thuộc 1–5: thông báo không hợp lệ và quay lại menu.
4. Chức năng 2–4 nhưng chưa có thông tin: thông báo cần nhập chức năng 1, quay lại menu.
5. Chức năng 1: đọc tiền gửi và lãi suất, kiểm tra với `parse_money`, `parse_rate`. Chỉ gán cho biến lưu trạng thái sau khi **cả hai** giá trị hợp lệ; in xác nhận.
6. Chức năng 2: dùng `read_count` kiểm tra số tháng 1–600; tính `balance_after`; in số dư.
7. Chức năng 3: đọc tiền mục tiêu và kiểm tra; gọi `months_to_reach`; in số tháng.
8. Chức năng 4: kiểm tra số năm 1–50; gọi `yearly_table`; in từng dòng của danh sách kết quả.
9. Khi `ValueError` xảy ra ở bất kỳ chức năng nào, bắt lỗi, in `Lỗi: <thông báo>` và tiếp tục menu. Nếu hết đầu vào (EOF), kết thúc có kiểm soát.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao chắc chắn dừng |
|---|---|---|---|
| `balance_after(principal, rate_bp, months)` | `months == 0`: trả về số dư ban đầu | Gọi chính nó với `months - 1`, cộng lãi tháng cuối | Số tháng nguyên không âm giảm 1 mỗi lần, kể cả lãi suất 0% |
| `months_to_reach(principal, rate_bp, target, months=0)` | `principal >= target`: trả `months`; lãi tháng bằng 0 khi chưa đạt: báo lỗi; `months >= 600` khi chưa đạt: báo lỗi | Cộng `principal * rate_bp // 120000` vào số dư và gọi chính nó với `months + 1` | Nếu chưa đạt mà lãi không tăng thì dừng ngay; nếu có tăng thì số tháng tiến tới ngưỡng 600, không thể đệ quy mãi |
| `yearly_table(principal, rate_bp, years)` | `years == 0`: trả về `[]` | Lấy bảng của `years - 1` năm, từ số dư cuối năm trước tính tiếp 12 tháng bằng `balance_after`, nối vào danh sách | `years` giảm tới 0. Mỗi lần gọi `balance_after` chỉ sâu tối đa 13 tầng, không tạo 600 lời gọi lồng nhau |

Trường hợp `balance_after` cũng cho phép 0 tháng để dùng làm điểm dừng, mặc dù giao diện chỉ nhận 1–600. `yearly_table` tương tự cho phép 0 năm để trả danh sách rỗng.

## 4. Độ sâu đệ quy và giới hạn 600 tháng

- Với `months_to_reach`, nếu mục tiêu không đạt trong 600 tháng và lãi vẫn tăng, các lần gọi tương ứng `months = 0, 1, ..., 600`: **601 tầng gọi hàm**. Ở lần gọi có `months == 600`, hàm báo `ValueError` trước khi gọi tầng thứ 602.
- Nếu đạt mục tiêu ở tháng 600 thì tầng thứ 601 trả ngay kết quả 600; nếu đã đạt từ đầu thì chỉ cần 1 tầng; nếu lãi tháng là 0 thì ngay tại tầng hiện tại dừng bằng lỗi.
- Giới hạn 600 bảo đảm không có tăng vô hạn của số lần gọi `months_to_reach`. Với giới hạn đệ quy mặc định của CPython thường là khoảng 1.000 tầng, 601 tầng nằm dưới mức đó trong điều kiện chạy thông thường; môi trường có giới hạn đệ quy thấp bất thường vẫn có thể khác.
- `balance_after` tối đa 601 tầng với 600 tháng. Đối với `yearly_table`, 50 năm tạo tối đa 51 tầng gọi `yearly_table`, cộng khoảng 13 tầng của một phép tính 12 tháng; không cộng dồn 600 tầng `balance_after`.

## 5. Một số ví dụ kiểm thử

| Đầu vào | Kết quả kỳ vọng |
|---|---|
| `balance_after(100000000, 650, 12)` | `106697178` |
| `months_to_reach(100000000, 650, 120000000)` | `34` |
| `months_to_reach(100000000, 650, 100000000)` | `0` |
| `months_to_reach(1000000, 0, 2000000)` | Báo lỗi số dư không tăng |
| `months_to_reach(1000000, 650, 10000000000)` | Báo lỗi cần hơn 600 tháng |
| `yearly_table(100000000, 650, 3)` | `[106697178, 113842881, 121467143]` |

**Phân tách trách nhiệm:** `tiet_kiem.py` chỉ tính toán/kiểm tra dữ liệu và trả về giá trị hoặc phát sinh `ValueError`; `main.py` đảm nhiệm giao tiếp người dùng bằng `input()`/`print()`.
