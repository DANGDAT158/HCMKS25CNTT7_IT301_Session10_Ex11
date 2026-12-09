# Phân tích và thiết kế: hàng chờ ưu tiên khách TikiNOW

## 1. Input / Output

| Hàm / phương thức | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add` | code: str, is_vip: bool (mặc định False) | True, thêm cuối hàng tương ứng | False nếu trùng mã ở bất kỳ hàng nào; không đổi vị trí. Mã đã phục vụ được thêm lại |
| `serve` | Không có tham số ngoài self | str: mã khách được phục vụ | Chỉ một loại: FIFO; sau 3 VIP chọn thường nếu có, kể cả đến muộn; phục vụ thường đặt bộ đếm về 0; rỗng trả None |
| `waiting` | Không có tham số ngoài self | tuple[int, int]: số VIP và thường | Rỗng trả (0, 0); thêm trùng không đổi số lượng |
| `serve_all` | desk: PriorityDesk | list[str]: thứ tự phục vụ đến hết | Rỗng trả []; một loại giữ FIFO; nhiều loại tuân thủ ưu tiên; xử lý 8.000 khách |

## 2. Thông tin lưu thêm; bảng điều kiện chọn hàng

- `vip_count`: số VIP đã phục vụ liên tiếp, ban đầu bằng 0. Tăng sau mỗi VIP kể cả khi không có khách thường. Chỉ đặt về 0 khi phục vụ khách thường; gọi serve trên hàng rỗng không thay đổi bộ đếm.
- `waiting_codes`: set chứa mã của cả hai hàng. Thêm mã khi add thành công, xóa mã khi serve thành công. Kiểm tra trùng trung bình O(1).
- `VIP_STREAK = 3`: giới hạn ưu tiên khi có khách thường chờ.

| VIP đang chờ | Thường đang chờ | Số VIP liên tiếp | Phục vụ |
|---|---|---|---|
| Không | Không | Bất kỳ | None |
| Có | Không | Bất kỳ | VIP, tăng đếm |
| Không | Có | Bất kỳ | Thường, đặt đếm = 0 |
| Có | Có | < VIP_STREAK | VIP, tăng đếm |
| Có | Có | >= VIP_STREAK | Thường, đặt đếm = 0 |

### Đổi quy tắc thành 5 VIP rồi 2 khách thường

Đổi VIP_STREAK thành 5 chưa đủ vì hiện tại chỉ phục vụ một khách thường trước khi đếm lại. Cần thêm NORMAL_STREAK = 2 và biến normal_remaining để lưu số lượt thường còn lại trong đợt ưu tiên. Khi đủ 5 VIP và có khách thường, bắt đầu đợt 2 lượt thường; giảm normal_remaining sau mỗi lượt, đặt vip_count về 0. Khi hết lượt hoặc hàng thường rỗng thì kết thúc đợt, tiếp tục ưu tiên VIP nếu có. Nếu không có VIP, cứ phục vụ thường. Với thiết kế tổng quát này, các lần đổi hạn mức tiếp theo chỉ cần sửa hai hằng số. Code hiện tại giữ đúng quy tắc 3:1 của đề.

## 3. Chạy tay ví dụ và bẫy 3

Trạng thái trong bảng là sau mỗi thao tác, đầu hàng ở bên trái.

### Ví dụ mục 2.4

| Lượt | Hàng VIP | Hàng thường | Số VIP liên tiếp | Phục vụ |
|---|---|---|---|---|
| 0 | V1,V2,V3,V4,V5 | T1,T2 | 0 | — |
| 1 | V2,V3,V4,V5 | T1,T2 | 1 | V1 |
| 2 | V3,V4,V5 | T1,T2 | 2 | V2 |
| 3 | V4,V5 | T1,T2 | 3 | V3 |
| 4 | V4,V5 | T2 | 0 | T1 |
| 5 | V5 | T2 | 1 | V4 |
| 6 | Rỗng | T2 | 2 | V5 |
| 7 | Rỗng | Rỗng | 0 | T2 |

### Bẫy 3: khách thường đến muộn

| Lượt | Hàng VIP | Hàng thường | Số VIP liên tiếp | Phục vụ |
|---|---|---|---|---|
| 0 | V1,V2,V3,V4 | Rỗng | 0 | — |
| 1 | V2,V3,V4 | Rỗng | 1 | V1 |
| 2 | V3,V4 | Rỗng | 2 | V2 |
| 3 | V4 | Rỗng | 3 | V3 |
| Thêm T1 | V4 | T1 | 3 | — |
| 4 | V4 | Rỗng | 0 | T1 |
| 5 | Rỗng | Rỗng | 1 | V4 |

## 4. Vì sao dùng deque

Deque hỗ trợ append ở cuối và popleft ở đầu trong O(1). List append có chi phí O(1) khấu hao nhưng pop(0) mất O(n) vì phải dịch các phần tử còn lại. Deque phù hợp FIFO và tránh chi phí dịch chuyển khi phục vụ nhiều khách.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Chỉ VIP V1,V2,V3,V4 (bẫy 1) | [V1,V2,V3,V4] | [V1,V2,V3,V4] |
| Chỉ thường T1,T2 (bẫy 1) | [T1,T2] | [T1,T2] |
| VIP V1..V5, thường T1,T2 | [V1,V2,V3,T1,V4,V5,T2] | [V1,V2,V3,T1,V4,V5,T2] |
| Phục vụ V1..V3, T1 đang chờ; thêm V4..V7 và T2 (bẫy 2) | Các lượt còn lại: [T1,V4,V5,V6,T2,V7] | [T1,V4,V5,V6,T2,V7] |
| VIP V1..V4; phục vụ 3 VIP rồi thêm T1 (bẫy 3) | Hai lượt tiếp: [T1,V4] | [T1,V4] |
| Có T1 thường, V1 VIP; thêm T1 thường, T1 VIP, V1 thường (bẫy 4) | False, False, False; (1,1) | False, False, False; (1,1) |
| Hàng rỗng; serve, waiting, serve_all; thêm T9, phục vụ, thêm lại T9, phục vụ (bẫy 5) | None, (0,0), []; True, T9, True, T9 | None, (0,0), []; True, T9, True, T9 |
| 6000 VIP V0..V5999 và 2000 thường T0..T1999 (bẫy 5) | 8000 mã; đầu V0,V1,V2,T0,V3; cuối T1999; dưới 1 giây | 8000 mã; đầu V0,V1,V2,T0,V3; cuối T1999; khoảng 0,0011 giây |

Kết quả pytest -q: 8 passed in 0.09s. Thời gian phụ thuộc máy chạy.

## 6. Độ phức tạp

Gọi v là số VIP, t là số khách thường đang chờ.

| Hàm | Big-O thời gian | Giải thích |
|---|---|---|
| add | O(1) trung bình, khấu hao | Kiểm tra và thêm set, append deque |
| serve | O(1) trung bình | Kiểm tra hàng, popleft, xóa set và cập nhật bộ đếm |
| waiting | O(1) | len của hai deque |
| serve_all | O(v+t) trung bình khi có khách; O(1) khi rỗng | Mỗi khách phục vụ một lần, thêm vào list kết quả |

Set dùng O(v+t) bộ nhớ bổ sung. List kết quả của serve_all dùng O(v+t). Các thao tác set có thể chậm hơn trong trường hợp xấu do va chạm băm; các mức trên là trung bình.
