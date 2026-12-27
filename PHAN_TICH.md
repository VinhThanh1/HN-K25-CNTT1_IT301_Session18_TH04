# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các bưu cục | "1" (str) | Số thứ tự, tên và số bưu phẩm của từng bưu cục | Bưu cục rỗng hiển thị 0 bưu phẩm |
| 2. Nhận bưu phẩm | Số bưu cục, mã, giờ nhận (str) | Đã nhận VP1009 tại bưu cục Hà Đông | Báo lỗi đầu tiên theo thứ tự bên dưới, giữ nguyên dữ liệu |
| 3. Xem bảng kê chung | "3" (str) | Từng dòng gồm số thứ tự, giờ và mã, cuối bảng in Tổng 8 bưu phẩm, 11 phép so sánh với dữ liệu mẫu | Không có bưu cục hoặc tất cả đều rỗng thì in Tổng 0 bưu phẩm, 0 phép so sánh |
| 4. Xem theo khung giờ | Giờ bắt đầu và kết thúc (str) | In các dòng trong khoảng, tính cả hai đầu | Không có bưu phẩm trong khung giờ này hoặc báo lỗi giờ bên dưới |
| 5. Thoát | "5" (str) | Tạm biệt! | Kết thúc vòng lặp |
| Menu sai | Chuỗi ngoài 1–5 | In lại menu sau khi báo lỗi | Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

Chức năng 2 kiểm tra lần lượt và dừng ở lỗi đầu tiên

1. Lỗi: Bưu cục phải từ 1 đến `<k>`
2. Lỗi: Mã bưu phẩm phải có dạng VP và 4 chữ số
3. Lỗi: Mã bưu phẩm đã có: `<mã>`
4. Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00
5. Lỗi: Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục `(<giờ>)`

Chức năng 4 kiểm tra định dạng từng giờ như bước 4, sau đó nếu giờ bắt đầu lớn hơn giờ kết thúc thì in `Lỗi: Giờ bắt đầu không được muộn hơn giờ kết thúc`

## 2. Luồng chương trình

1. Gọi `make_offices()` một lần để giữ dữ liệu qua các lượt chọn
2. In menu và đọc lựa chọn
3. Chọn 1 để duyệt các bưu cục và đếm bằng `len`
4. Chọn 2 để đọc đủ ba trường, gọi `add_parcel` kiểm tra và thêm vào cuối danh sách nếu hợp lệ, cho phép giờ bằng giờ cuối
5. Chọn 3 để gọi `merge_all`, in bảng kê và tổng số phép so sánh
6. Chọn 4 để gọi `in_window`, lọc theo điều kiện `start <= time <= end` rồi in kết quả hoặc thông báo rỗng
7. Chọn 5 để chào và thoát, lựa chọn khác thì báo sai
8. Nếu gặp `ValueError`, in `Lỗi: <thông báo>` rồi quay lại menu như sau mỗi thao tác chưa thoát

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

### Giải thuật

1. Khởi tạo bảng kê rỗng và tổng số phép so sánh bằng 0
2. Duyệt từng bưu cục theo thứ tự ban đầu, đặt bảng kê bên trái và danh sách mới bên phải
3. Khi cả hai bên còn phần tử, so sánh hai giờ đầu chưa lấy, tăng bộ đếm một lần, chép phần tử có giờ sớm hơn vào danh sách mới và tiến chỉ số bên đã chọn
4. Khi một bên hết, chép phần còn lại của bên kia mà không tăng bộ đếm
5. Thay bảng kê bằng kết quả mới, cộng số phép so sánh của lượt này rồi tiếp tục đến hết bưu cục

Mỗi lượt tạo danh sách mới nên dữ liệu gốc không đổi, kể cả khi chỉ có một bưu cục

### Lưu đồ

```mermaid
flowchart TD
    A["Bảng kê rỗng, tổng bằng 0"] --> B{"Còn bưu cục?"}
    B -->|Có| C["Lấy danh sách của bưu cục tiếp theo"]
    C --> D["Gọi merge_two với bảng kê bên trái"]
    D --> E["Cập nhật bảng kê và cộng số phép so sánh"]
    E --> B
    B -->|Không| F["Trả bảng kê và tổng số phép so sánh"]
```

### Chạy tay trên dữ liệu mẫu

| Bưu cục vừa trộn | Thứ tự mã sau khi trộn | So sánh lượt này | Tổng cộng |
|---|---|---:|---:|
| Cầu Giấy | VP1001, VP1004, VP1007 | 0 | 0 |
| Hà Đông | VP1001, VP1002, VP1004, VP1005, VP1007 | 4 | 4 |
| Long Biên | VP1003, VP1001, VP1002, VP1004, VP1006, VP1005, VP1007, VP1008 | 7 | 11 |

Lượt đầu bên trái rỗng nên chỉ chép dữ liệu, lượt hai còn VP1007 và lượt ba còn VP1008 được chép cuối mà không cần so sánh thêm

## 4. Quy định cùng giờ

Điều kiện `left[i][0] <= right[j][0]` chọn bên trái khi hai giờ bằng nhau, bảng kê bên trái luôn chứa các bưu cục đã duyệt trước

Vì vậy lúc 07:10, VP1001 đứng trước VP1002 và lúc 08:40, VP1004 đứng trước VP1006

Trong cùng một bưu cục, chỉ số luôn tiến từ đầu đến cuối nên các bưu phẩm cùng giờ giữ nguyên thứ tự nhận

## 5. Chi phí khi có k bưu cục

Mỗi bưu cục có m bưu phẩm, lượt thứ i ghi i × m phần tử vào bảng kê mới

Tổng số phần tử ghi vào các bảng kê là m + 2m + … + km = m × k × (k + 1) / 2, xấp xỉ k² × m / 2 khi k lớn

Thời gian O(k² × m), bộ nhớ phụ tối đa O(k × m) vì chỉ cần giữ bảng kê đang dùng và kết quả trộn mới cùng phần đuôi tạm thời

Với 20 bưu cục, mỗi nơi 2.000 bưu phẩm, chương trình ghi 420.000 phần tử qua các lượt để tạo bảng kê cuối gồm 40.000 bưu phẩm

Có thể trộn từng cặp bưu cục liền kề theo vòng, giữ nhóm đứng trước bên trái và chuyển nhóm lẻ sang vòng sau, mỗi vòng xử lý tối đa k × m phần tử trong khoảng log₂k vòng nên thời gian là O(k × m × log k) với k ≥ 2
