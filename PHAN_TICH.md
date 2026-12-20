# Phân tích và thiết kế: sổ tài xế

## 1. Input / Output

| Hàm / phương thức | Dữ liệu đầu vào | Trường hợp thường | Các bẫy / trường hợp bị từ chối |
|---|---|---|---|
| `normalize(code)` | `code` kiểu `str` | Bỏ khoảng trắng hai đầu và đổi chữ thường thành chữ hoa; ví dụ `" tx1002 "` → `"TX1002"` | Hàm có sẵn, không nêu thông báo riêng; nếu không phải chuỗi có thể phát sinh lỗi ngoài hợp đồng của bài |
| `is_valid_code(code)` | `code` kiểu `str`, giả định đã chuẩn hóa | `True` khi bắt đầu bằng `"TX"` và phần sau đúng 4 hoặc 5 chữ số ASCII | `False` với chuỗi rỗng, `"TX"`, `"TX123"`, `"TX123456"`, `"TX12a4"`, `"AB1234"` |
| `register(code, name)` | `code: str`, `name: str` | Đăng ký mã chuẩn hóa, tên được lưu, trạng thái ban đầu `"Nghỉ"`; trả `"Đã đăng ký TX1001: An"` | Mã sai: `"Mã không hợp lệ: <mã chuẩn hóa>"`; mã đã có: `"Mã đã tồn tại: <mã chuẩn hóa>"`; tên cũ không bị ghi đè khi trùng |
| `set_status(code, status)` | `code: str`, `status: str` | Mã hợp lệ/tồn tại và trạng thái hợp lệ thì đổi trạng thái, cập nhật bộ đếm và trả `"TX1001: Sẵn sàng"` | Trạng thái sai được kiểm tra trước: `"Trạng thái không hợp lệ: <status>"`; mã sai: `"Mã không hợp lệ: <mã chuẩn hóa>"`; mã hợp lệ nhưng không có: `"Không có tài xế <mã>"` |
| `lookup(code)` | `code: str` | Mã hợp lệ/tồn tại: `"<mã> | <tên> | <trạng thái>"` | Mã sai: `"Mã không hợp lệ: <mã chuẩn hóa>"`; mã hợp lệ nhưng không có: `"Không có tài xế <mã>"` |
| `count_available()` | Không có tham số | Trả số nguyên là số tài xế đang `"Sẵn sàng"` | Không có bẫy dữ liệu; nếu không có tài xế thì trả `0` |

Các thông báo `register`, `set_status`, `lookup` luôn dùng mã đã chuẩn hóa.

## 2. Thiết kế và giá trị lưu

`HashTable` lưu cặp `[khóa, giá trị]`. Sổ tài xế lưu:

```text
khóa = mã tài xế đã chuẩn hóa
giá trị = [tên tài xế, trạng thái]
```

Ví dụ sau đăng ký `TX1001`, `TX1002`, mỗi ô cần có dạng:

```text
HashTable:
[...,
 một ô bucket chứa:
   [ "TX1001", ["Nguyễn Văn An", "Nghỉ"] ],
 một ô bucket khác chứa:
   [ "TX1002", ["Trần Thị Bình", "Nghỉ"] ],
 ...]
```

Hai mã có thể rơi vào cùng bucket do va chạm; trường hợp đó bucket sẽ chứa nhiều cặp `[khóa, giá trị]`. `DriverRegistry._table.get(code)` lấy trực tiếp danh sách `[tên, trạng thái]`, nên `set_status` sửa `driver[1]` mà không cần gọi `put` lại. `_available_count` là thuộc tính bộ đếm số tài xế `"Sẵn sàng"` của `DriverRegistry`.

## 3. Chạy tay sáu lệnh `set_status`

Sau hai lệnh đăng ký, TX1001 và TX1002 đều `"Nghỉ"`:

| Lệnh trong kịch bản | TX1001 | TX1002 | `_available_count` |
|---|---|---|---|
| Ban đầu sau đăng ký | Nghỉ | Nghỉ | 0 |
| `set_status("TX1001", "Sẵn sàng")` | Sẵn sàng | Nghỉ | 1 |
| `set_status("tx1002", "Sẵn sàng")` | Sẵn sàng | Sẵn sàng | 2 |
| `set_status("TX1002", "Đang chở khách")` | Sẵn sàng | Đang chở khách | 1 |
| `set_status("TX1001", "Sẵn sàng")` | Sẵn sàng | Đang chở khách | 1 |
| `set_status("TX9999", "Nghỉ")` | Sẵn sàng | Đang chở khách | 1; mã chưa tồn tại, không đổi |
| `set_status("TX1001", "Bay")` | Sẵn sàng | Đang chở khách | 1; trạng thái sai, kiểm tra trước nên không đổi |

Khi trạng thái cũ khác trạng thái mới: nếu cũ là `"Sẵn sàng"` thì giảm 1; nếu mới là `"Sẵn sàng"` thì tăng 1. Đặt cùng một trạng thái hai lần không thay đổi bộ đếm.

## 4. Vì sao `count_available()` không được duyệt bảng

`count_available()` trả `_available_count` nên chi phí O(1). Nếu mỗi lần gọi phải duyệt 100.000 tài xế:

- Một lần gọi cần khoảng 100.000 phép kiểm tra trạng thái.
- Gọi 100.000 lần cần khoảng `100.000 × 100.000 = 10.000.000.000` phép kiểm tra (10 tỷ), chưa kể chi phí khác.

Với bộ đếm duy trì khi đổi trạng thái, mỗi lần `count_available()` chỉ đọc một thuộc tính, đáp ứng yêu cầu màn hình điều phối gọi mỗi giây.

## 5. Kiểm tra mã đã tồn tại và chuẩn hóa

`register` chuẩn hóa `code` trước, sau đó gọi `self._table.get(cleaned_code)`. Trong bảng băm `get` tính chỉ số bucket bằng hàm băm rồi tìm trong bucket tương ứng. Với hàm băm và phân phối đều, chi phí trung bình O(1). Nếu xảy ra nhiều va chạm, tìm kiếm trong một bucket có thể tốn O(k), với k là số phần tử trong bucket; tổng thời gian phụ thuộc kích thước và chất lượng hàm băm.

Chuẩn hóa trước khi kiểm tra là bắt buộc vì `" tx1001 "`, `"tx1001"` và `"TX1001"` phải là cùng một mã. Nếu không chuẩn hóa, cùng một tài xế có thể được lưu/tra cứu thành nhiều khóa khác nhau hoặc bị coi là mã không hợp lệ.

## 6. Bộ dữ liệu thử

Kết quả chạy thật ghi nhận bằng `python -m pytest -q`: **6 passed**.

| Nhóm bẫy | Đầu vào / thao tác | Kết quả mong đợi tính tay | Kết quả chạy thật |
|---|---|---|---|
| 1. Mã khác kiểu | `register(" tx1002 ", "Bình")`, `lookup("Tx1002")` | Đăng ký/tra cứu thành công; mã in là `TX1002` | Qua test `test_chuan_hoa_ma` |
| 2. Đăng ký trùng | `register("TX1001","An")`, `register("tx1001","Cường")` | `"Mã đã tồn tại: TX1001"`; tên cũ `An` được giữ | Qua test `test_ma_trung_va_ma_sai` |
| 3. Mã sai | `register("TX123456","X")` | `"Mã không hợp lệ: TX123456"` | Qua test `test_ma_trung_va_ma_sai` |
| 3. Mã sai chữ | `register("TX12a4","X")` | Chuẩn hóa thành `TX12A4`, trả `"Mã không hợp lệ: TX12A4"` | Qua test `test_ma_trung_va_ma_sai` |
| 4. Bộ đếm và trạng thái | TX1001 Sẵn sàng, TX1001 Sẵn sàng, TX1002 Sẵn sàng, TX1002 Đang chở khách | Bộ đếm cuối là `1` | Qua test `test_trang_thai_va_bo_dem` |
| 4. Lệnh bị từ chối | `set_status("TX1001","Bay")` | `"Trạng thái không hợp lệ: Bay"`; bộ đếm không đổi | Qua test `test_trang_thai_va_bo_dem` |
| 5. Dữ liệu lớn | Đăng ký 100.000 tài xế; đặt trạng thái tài xế lẻ là Sẵn sàng; gọi `count_available()` 100.000 lần | `count_available() == 50000`, tổng 100.000 lần gọi `== 50000 × 100000`; tra cứu TX54321 đúng | Qua test `test_100000_tai_xe` trong giới hạn 3 giây |

Bảng trên ít nhất 6 dòng và phủ đủ 5 bẫy; nhiều mã sai khác (`""`, `"TX"`, `"TX123"`, `"AB1234"`) cũng được test trong test case công khai.

## 7. Độ phức tạp

Quy ước `n` là số tài xế, `m` là số ô của bảng băm, `L` là độ dài mã (nhỏ và giới hạn ở 6 ký tự cho mã hợp lệ), `k` là số phần tử trong bucket.

| Hàm / phương thức | Thời gian trung bình | Trường hợp xấu nếu va chạm | Bộ nhớ phụ |
|---|---|---|---|
| `normalize(code)` | O(L) do cắt khoảng trắng và đổi hoa | O(L) | O(L) cho chuỗi chuẩn hóa |
| `is_valid_code(code)` | O(L) do kiểm tra tiền tố và chữ số | O(L) | O(1) |
| `HashTable._index(key)` | O(L) | O(L) | O(1) |
| `HashTable.get(key)` | O(L + k), trung bình O(1) vì bảng băm tự resize | O(n) nếu toàn bộ khóa va chạm vào một bucket | O(1) |
| `HashTable.put(key, value)` | O(L + k) và amortized O(1) cho một phần tử, có resize định kỳ | Có thể O(n) cho lần resize hoặc trường hợp bucket lớn | Resize cần O(m) ô tạm/thời điểm; mức lưu trữ bảng là O(n+m) |
| `register(code, name)` | O(L) trung bình cho chuẩn hóa, kiểm tra tồn tại và thêm | O(n) nếu va chạm nghiêm trọng hoặc resize; một lần resize có thể O(n) | O(L) chuỗi tạm; mỗi tài xế lưu O(1) dữ liệu |
| `set_status(code, status)` | O(L) trung bình | O(n) trong trường hợp tra khóa bị va chạm nặng | O(L) cho chuỗi chuẩn hóa |
| `lookup(code)` | O(L) trung bình | O(n) trong trường hợp va chạm nặng | O(L) cho chuỗi chuẩn hóa |
| `count_available()` | O(1) | O(1) | O(1) |

Bộ nhớ của sổ:

- `HashTable`: O(n + m).
- `DriverRegistry`: thêm `_available_count` O(1); giá trị mỗi tài xế `[tên, trạng thái]` tổng cộng O(n) ngoài tên thực tế.

Chi phí 100.000 đăng ký và thay trạng thái trong test thực tế được kiểm tra trong giới hạn 3 giây. `count_available()` không duyệt bảng nên chi phí O(1) độc lập với n.
