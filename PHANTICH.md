# PHÂN TÍCH BÀI 1 – ZING MP3

## 1. Lỗi trong phương thức count()

Danh sách ban đầu:

`ZM001 -> ZM002 -> ZM003 -> ZM004 -> None`

Điều kiện cũ là `current.next is not None`, khiến vòng lặp dừng khi current ở node cuối.

| Lần lặp | current trước khi chạy | total sau khi chạy | current tiếp theo |
|---|---|---:|---|
| 1 | ZM001 | 1 | ZM002 |
| 2 | ZM002 | 2 | ZM003 |
| 3 | ZM003 | 3 | ZM004 |

Khi current ở ZM004, `current.next` bằng None nên vòng lặp dừng. Node ZM004 chưa được đếm.

Cần đổi điều kiện thành:

`while current is not None:`

Với điều kiện mới, node cuối vẫn được xử lý và danh sách rỗng cũng không gây lỗi.

## 2. Lỗi trong phương thức find()

Phương thức cũ di chuyển trực tiếp `self.head` thay vì dùng biến duyệt riêng.

Sau khi gọi `find("ZM003")`, head đã bị dời đến node ZM003. Hai node ZM001 và ZM002 vẫn nằm trong bộ nhớ nhưng không còn đường đi từ head để truy cập chúng.

Khi tìm ZM999, hàm duyệt đến hết danh sách rồi trả về position, nên kết quả là 2. Tuy nhiên, khi không tìm thấy bài hát, hàm phải trả về `None`.

Cách sửa là dùng biến `current` bắt đầu từ `self.head`:

```python
position = 0
current = self.head

while current is not None:
    if current.value == code:
        return position
    current = current.next
    position += 1

return None
```

Cách này không làm thay đổi head và vẫn duyệt được toàn bộ danh sách.

## 3. Độ phức tạp

- `count()`: O(n), vì phải duyệt qua n node để đếm.
- `find()`: O(n), vì trường hợp xấu nhất phải duyệt hết n node mới tìm thấy hoặc kết luận không có.

Cả hai phương thức đều sử dụng O(1) bộ nhớ phụ vì chỉ cần một số biến đếm và biến current.
