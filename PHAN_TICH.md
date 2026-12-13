# Phân tích lỗi: nút Quay lại, Tiến tới

## 1. Chạy tay kịch bản (mã hiện tại)

Quy ước: Phần tử bên phải cùng là đỉnh Stack.

| Thao tác | Trang đang xem | Ngăn quay lại | Ngăn tiến tới |
|---|---|---|---|
| Khởi tạo | Trang chủ | [] | [] |
| Mở Điện thoại | Điện thoại | [Trang chủ] | [] |
| Mở iPhone 15 | iPhone 15 | [Trang chủ, Điện thoại] | [] |
| Mở Ốp lưng | Ốp lưng | [Trang chủ, Điện thoại, iPhone 15] | [] |
| Quay lại lần 1 | iPhone 15 | [Trang chủ, Điện thoại] | [Ốp lưng] |
| Quay lại lần 2 | Điện thoại | [Trang chủ] | [Ốp lưng, iPhone 15] |
| Tiến tới | iPhone 15 | [Trang chủ] | [Ốp lưng] |
| Quay lại | Trang chủ | [] | [Ốp lưng] |
| Mở Sạc dự phòng | Sạc dự phòng | [Trang chủ] | [Ốp lưng] |
| Tiến tới | Ốp lưng | [Trang chủ] | [] |
| Quay lại | Trang chủ | [] | [Ốp lưng] |
| Quay lại | IndexError | [] | [Ốp lưng] |

**Nguyên nhân sai:**
- forward() không lưu trang hiện tại vào ngăn quay lại.
- visit() không xóa ngăn tiến tới khi mở trang mới.
- back() không kiểm tra ngăn quay lại rỗng trước khi gọi pop().

## 2. Sửa forward; chạy tay lại

Sửa forward() bằng cách lưu trang hiện tại vào ngăn quay lại trước khi lấy trang tiếp theo.

```python
def forward(self):
    if self._forward:
        self._back.append(self._current)
        self._current = self._forward.pop()
    return self._current
```

Chạy lại đoạn điều hướng:

| Thao tác | Trang đang xem | Ngăn quay lại | Ngăn tiến tới |
|---|---|---|---|
| Quay lại lần 1 | iPhone 15 | [Trang chủ, Điện thoại] | [Ốp lưng] |
| Quay lại lần 2 | Điện thoại | [Trang chủ] | [Ốp lưng, iPhone 15] |
| Tiến tới | iPhone 15 | [Trang chủ, Điện thoại] | [Ốp lưng] |
| Quay lại | Điện thoại | [Trang chủ] | [Ốp lưng, iPhone 15] |

Kết quả đúng vì forward() đã lưu trang đang xem vào ngăn quay lại.

## 3. Sửa visit

Khi người dùng mở trang mới, lịch sử tiến tới cũ phải bị xóa.

Sửa code:

```python
def visit(self, page):
    self._back.append(self._current)
    self._current = page
    self._forward.clear()
```

Nguyên nhân: Nếu không xóa _forward, người dùng vẫn có thể tiến tới những trang thuộc lịch sử cũ dù đã mở trang mới.

## 4. Sửa back

Cần kiểm tra ngăn quay lại trước khi sử dụng pop().

Sửa code:

```python
def back(self):
    if self._back:
        self._forward.append(self._current)
        self._current = self._back.pop()
    return self._current
```

Nguyên nhân: Khi _back rỗng, pop() gây lỗi IndexError. Kiểm tra if self._back giúp giữ nguyên trang hiện tại nếu không còn trang để quay lại.

## 5. So sánh với hoàn tác, làm lại

| ProductBrowser | DescriptionEditor |
|---|---|
| visit() | Thực hiện chỉnh sửa mới |
| back() | Undo (Hoàn tác) |
| forward() | Redo (Làm lại) |
| _back | Ngăn lưu lịch sử để hoàn tác |
| _forward | Ngăn lưu lịch sử để làm lại |
| Xóa _forward khi visit() | Xóa lịch sử Redo khi chỉnh sửa mới |

Điểm giống nhau: Cả hai đều sử dụng hai Stack để lưu trạng thái và chuyển đổi giữa các trạng thái. Khi có thao tác mới, lịch sử làm lại cũ phải được xóa.

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Khởi tạo Home, Back | Vẫn là Home, không lỗi | Đạt |
| Khởi tạo Home, Visit A, Forward | Vẫn là A | Đạt |
| Home → A → B, Back 2 lần, Forward 2 lần, Back 2 lần | Home → A → B → A → Home | Đạt |
| Home → A → B, Back, Visit C, Forward | Vẫn là C vì lịch sử tiến tới đã bị xóa | Đạt |

## 7. Độ phức tạp Big-O

| Phương thức | Big-O | Giải thích |
|---|---|---|
| visit() | O(n) | append() O(1) trung bình, clear() O(n) |
| back() | O(1) | Kiểm tra, append() và pop() ở cuối list |
| forward() | O(1) | Kiểm tra, append() và pop() ở cuối list |

Trong đó n là số phần tử trong ngăn tiến tới khi gọi visit().

