# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lộ trình | `choice = "1"` (`str`) | Chuỗi dạng `1. A -> 2. B -> ...` | Không có |
| 2. Chèn điểm dừng | `choice = "2"`, vị trí (`int`), tên điểm (`str`) | `Đã chèn vào vị trí <i> (dịch <k> điểm).` | Vị trí không phải số nguyên: `Lỗi: Vị trí phải là số nguyên`<br>Vị trí ngoài `1..len+1`: `Lỗi: Vị trí phải từ 1 đến <len+1>`<br>Tên rỗng/quá 40 ký tự: `Lỗi: Tên điểm dừng phải có từ 1 đến 40 ký tự` |
| 3. Xóa điểm dừng | `choice = "3"`, vị trí (`int`) | `Đã xóa <tên> (dịch <k> điểm).` | Vị trí không phải số nguyên: `Lỗi: Vị trí phải là số nguyên`<br>Lộ trình rỗng hoặc vị trí ngoài `1..len`: `Lỗi: Vị trí phải từ 1 đến <len>` |
| 4. Sắp lại lộ trình | `choice = "4"`, lựa chọn phụ (`"1"` hoặc `"2"`), điểm `k` (`int` khi chọn `"2"`) | Chọn `1`: `Đã đảo ngược (<m> lần đổi chỗ).`<br>Chọn `2`: `Đã xoay (<m> lần đổi chỗ).` | Menu phụ sai: `Lựa chọn không hợp lệ.`<br>`k` không phải số nguyên: `Lỗi: Vị trí phải là số nguyên`<br>`k` ngoài `1..len`: `Lỗi: Vị trí phải từ 1 đến <len>` |
| 5. Thoát | `choice = "5"` (`str`) | `Chúc tài xế giao hàng thuận lợi!` và thoát vòng lặp | Lựa chọn menu chính khác `1..5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```text
1. Khởi tạo lộ trình mẫu route = make_route() gồm 5 điểm dừng.
2. Vòng lặp chính (while True):
   2.1. Gọi show_menu() và đọc lựa chọn choice.
   2.2. Nếu choice == "1": in các điểm dừng theo định dạng 1. ... -> 2. ...
   2.3. Nếu choice == "2":
        - Đọc pos qua read_pos(), đọc tên điểm dừng.
        - Gọi insert_stop(route, pos, name) và in số điểm đã dịch.
        - Bắt ValueError -> in "Lỗi: <thông báo>".
   2.4. Nếu choice == "3":
        - Đọc pos qua read_pos().
        - Gọi remove_stop(route, pos) và in tên điểm xóa cùng số điểm đã dịch.
        - Bắt ValueError -> in "Lỗi: <thông báo>".
   2.5. Nếu choice == "4":
        - Hỏi lựa chọn phụ (1: đảo ngược, 2: xoay bắt đầu từ điểm k).
        - Nếu "1": gọi reverse_route(route) và in số lần đổi chỗ.
        - Nếu "2": đọc k qua read_pos(), gọi rotate_route(route, k) và in số lần đổi chỗ.
        - Khác "1" và "2": in "Lựa chọn không hợp lệ.".
   2.6. Nếu choice == "5":
        - In "Chúc tài xế giao hàng thuận lợi!" và break.
   2.7. Trường hợp khác:
        - In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.".