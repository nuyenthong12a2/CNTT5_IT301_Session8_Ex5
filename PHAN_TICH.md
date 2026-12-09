# Phân tích lỗi: thống kê thời lượng danh sách phát

## 1. 8:48 là bao nhiêu giây? Thiếu số giây của bài nào? Vòng lặp bắt đầu từ node nào?

8:48 = 8 × 60 + 48 = 528 giây. So với 743 giây thì thiếu 743 − 528 = 215 giây,
đúng bằng số giây của bài ZM001, tức bài đầu tiên. Vậy vòng lặp của total_seconds
bắt đầu từ node thứ hai (head.next) thay vì từ head, nên bỏ sót bài đầu.

## 2. Dòng khởi tạo current đã sửa; kết quả trên danh sách rỗng

Sửa `current = playlist.head.next` thành `current = playlist.head`.
Với danh sách rỗng, head là None nên vòng `while current is not None` không chạy,
hàm trả về 0 và không còn báo lỗi. Trước khi sửa, `None.next` gây AttributeError.

## 3. Kiểu dữ liệu đang được so sánh trong longest_song; vì sao "95" > "248" là True

Cả hai giá trị là chuỗi (str), vì split(" - ")[1] trả về chuỗi. Python so sánh
chuỗi từng ký tự từ trái sang phải: "9" > "2" ngay ở ký tự đầu nên "95" > "248"
là True, bất kể độ dài hay giá trị số.

## 4. Với "ZM001 - 95", "ZM002 - 1000" mã hiện tại chọn bài nào? Phép so sánh đúng

So chuỗi: "1000" > "95" là False (vì "1" < "9"), nên mã hiện tại chọn
ZM001 - 95, sai. Phép so sánh đúng là so theo số:
`int(current.value.split(" - ")[1]) > int(best.value.split(" - ")[1])`

## 5. Hai bài cùng số giây: giữ bài nào, vì sao

Giữ bài đứng trước. Mã dùng `>` (lớn hơn hẳn) nên khi hai bài bằng nhau điều kiện
sai, best không bị thay. Nếu dùng `>=` thì sẽ lấy bài đứng sau.

## 6. Kiểm tra cần thêm để danh sách rỗng trả về None

Thêm ở đầu hàm: `if playlist.head is None: return None`, để không truy cập
.value hay .next của None.

## 7. Vì sao format_duration(185) ra 3:5; cách sửa

185 // 60 = 3 và 185 % 60 = 5; str(5) là "5", chỉ một chữ số nên không có số 0
đứng trước. Cách sửa: `str(rest).zfill(2)` (hoặc `f"{rest:02d}"`).

## 8. Các hàm có làm đổi danh sách không? Big-O thời gian

Không. Cả ba hàm chỉ đọc: duyệt bằng biến current, không gán lại head, không sửa
next hay value. total_seconds và longest_song đều duyệt mỗi node đúng một lần
nên thời gian là O(n) (n là số bài), bộ nhớ phụ O(1).