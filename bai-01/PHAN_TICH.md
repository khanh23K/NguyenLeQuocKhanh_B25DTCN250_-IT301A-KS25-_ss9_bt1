# Phân tích và thiết kế: hàng chờ Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
|1 | ko có| in ra bảng đang chờ: n khách|ko có |
| 2| String| Đã cấp số VPxxx. Phía trước có <k> khách.|Sau khi gọi hết khách: vẫn cấp số kế tiếp |
|3 | String| Mời khách số VPxxx đến quầy.|  Hàng trống `Không còn khách trong hàng chờ.`|
| 4| String| VP003 đang ở vị trí 2, còn 1 khách phía trước. | Mã số không hợp lệ. |
|5 | String| In ra VPXX đang ở vị trí n | `Không còn khách trong hàng chờ.` |
| 6| String| In ra menu tổng của chương trình | Nhập quá phạm vi của menu hoặc nhập sai kí tự. |

## 2. Luồng chương trình
Khởi tạo hàng chờ mẫu make_line().
Lặp in menu 1–6 và nhận lựa chọn từ người dùng.
Rẽ nhánh theo lựa chọn:
1: In danh sách (to_text) và số khách đang chờ.
2: Cấp số mới ở tail (enqueue()), in số và số khách phía trước.
3: Gọi khách ở head (remove_first()); nếu rỗng bắt IndexError và báo hết khách.
4: Chuẩn hóa mã (vp003 → VP003), kiểm tra hợp lệ rồi tìm vị trí (find_position()).
5: Chuẩn hóa mã, kiểm tra hợp lệ rồi xóa khỏi hàng (remove()), có lùi tail nếu xóa node cuối.
6: In Tạm biệt. và thoát vòng lặp.
Khác 1–6: Báo lựa chọn không hợp lệ rồi quay lại menu.
## 3. Sơ đồ head, tail sau từng thao tác

## 4. Trường hợp biên

| Phương thức | Trường hợp | Trước | Sau / kết quả |
|---|---|---|---|
|remove_first | Rỗng|head=None, tail=None, size=0 |IndexError("danh sách rỗng, không có phần tử để lấy") |
|remove | ko có |head=None, tail=None, size=0 | Trả về False, head=None, tail=None, size=0|
## 5. Big-O

| Phương thức | Big-O | Lý do |
|---|---|---|
|enqueue | O(1)| Gắn node mới trực tiếp sau tail và cập nhật tail, không cần duyệt hàng|
|remove_first | O(1)| Lấy giá trị tại head, dời head = head.next, không cần dời các phần tử còn lại như list.pop(0)|
|find_position |O(N) | Phải duyệt tuần tự từ head đến tối đa $n$ node để tìm mã số tương ứng|
| to_text| O(N)|Duyệt qua toàn bộ $n$ node từ head đến None để ghép chuỗi hiển thị |

