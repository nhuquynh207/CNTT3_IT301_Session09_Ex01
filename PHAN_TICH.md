# Phân tích lỗi: chồng thùng hàng trên kệ

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | _items sau thao tác | Trả về |
|---|---|---|
|Khởi tạo | [] | None |
| push("TH01") | ["TH01"] | None |
| push("TH02") | ["TH01", "TH02"] | None |
|push("TH03") | ["TH01", "TH02", "TH03"] | None |
| peek() | Không đổi | TH01 |
| pop() | ["TH02", "TH03"] | TH01 |
| size() | Không đổi | 2 |
| peek() | Không đổi | TH02 |
| pop() | ["TH03"] | TH02 |
| pop() | [] | TH03 |
| is_empty() | Không đổi | True |
| peek() | Không đổi | IndexError: list index out of range |
## 2. Đỉnh ở đầu hay cuối list; push và pop
Mã hiện tại đặt đỉnh ở đầu list khi sử dụng pop(0) và peek() tại vị trí [0].
push() thêm thùng ở cuối list.
pop() lấy thùng ở đầu list.Hai thao tác làm việc ở hai đầu khác nhau nên không đảm bảo LIFO.
Cần đặt đỉnh ở cuối list để cả push() và pop() cùng thực hiện tại cuối list. Khi đó thùng vào sau sẽ được lấy ra trước.
## 3. Số tham chiếu dịch; Big-O trước và sau khi sửa
Với n thùng, mỗi lần pop(0) phải dịch các phần tử còn lại sang trái.
Một lần lấy: dịch n - 1 tham chiếu.
Lấy hết chồng: tổng số tham chiếu phải dịch là:
(n - 1) + (n - 2) + ... + 1 = n(n - 1)/2
Vì vậy, lấy hết chồng tốn O(n²).
Sau khi sửa, sử dụng pop() ở cuối list nên không phải dịch các phần tử.
- Trước khi sửa:
push():O(1)
pop():O(n)
peek():O(1)
is_empty():O(1)
size():O(1)
Lấy hết n thùng:O(n²)
- Sau khi sửa :
push():O(1)
pop():O(1)
peek():O(1)
is_empty():O(1)
size():O(1)
Lấy hết n thùng:O(n)
## 4. peek trên chồng rỗng
peek() hiện tại truy cập trực tiếp _items[0] mà không kiểm tra chồng rỗng.
Khi list không có phần tử, truy cập vị trí [0] gây lỗi IndexError("list index out of range").
Cách sửa: kiểm tra is_empty() trước khi lấy phần tử. Nếu chồng rỗng thì báo:
IndexError("ngăn xếp rỗng")
## 5. Các thứ tự lấy ra có thể với 3 thùng
Với thứ tự đưa vào TH01, TH02, TH03 và được phép push, pop xen kẽ, có 5 thứ tự lấy ra:
- TH01, TH02, TH03
- TH01, TH03, TH02
- TH02, TH01, TH03
- TH02, TH03, TH01
- TH03, TH02, TH01
Thứ tự TH01, TH02, TH03 có thể xảy ra nếu mỗi lần push một thùng thì pop ngay thùng đó trước khi push thùng tiếp theo.
## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chồng rỗng: peek(), pop() | Cả hai báo IndexError("ngăn xếp rỗng")| Đạt |
| Chồng 1 thùng: push("TH01"), peek(), pop() | TH01, TH01; chồng rỗng | Đạt |
| push("TH01"), pop(), push("TH02"), pop() | TH01, TH02 | Đạt |
| push("TH01"), peek(), peek() | Cả hai lần đều trả về TH01, chồng không đổi | Đạt |
