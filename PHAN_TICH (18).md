# Phân tích lỗi: đếm và tìm bài hát trong danh sách phát

## 1. Chạy tay count() trên danh sách bốn bài

Trên danh sách gồm bốn bài ZM001 -> ZM002 -> ZM003 -> ZM004 -> None, ban đầu total = 0 và current trỏ tới ZM001:

| Vòng lặp | current trước vòng | total sau vòng | current sau vòng |
| --- | --- | --- | --- |
| 1 | ZM001 | 1 | ZM002 |
| 2 | ZM002 | 2 | ZM003 |
| 3 | ZM003 | 3 | ZM004 |

Vòng lặp dừng khi current ở node cuối cùng là ZM004 (vì lúc này current.next là None, điều kiện current.next is not None sai). Node ZM004 chưa được đếm nên hàm chỉ trả về 3 thay vì 4.

## 2. Điều kiện đúng của vòng while trong count

Điều kiện đúng cần kiểm tra chính node hiện tại thay vì node kế tiếp:

```
while current is not None:
```

Khi đó vòng lặp sẽ chạy thêm một lần tại ZM004 để tăng total lên 4, rồi mới dừng khi current trở thành None.

## 3. Vì sao empty.count() báo AttributeError? Sau khi sửa còn lỗi không?

* Nguyên nhân báo lỗi: Với danh sách mới tạo empty = Playlist(), self.head là None nên current = None. Khi kiểm tra điều kiện current.next is not None, chương trình truy cập thuộc tính .next trên đối tượng None và gây ra AttributeError: 'NoneType' object has no attribute 'next'.
* Sau khi sửa: Không còn lỗi. Với điều kiện while current is not None:, khi current là None thì biểu thức trả về False ngay lập tức mà không truy cập .next, vòng lặp bỏ qua và hàm trả về 0.

## 4. Trong find, biến nào bị dời đi? Sau find("ZM003"), head trỏ tới node nào?

* Trong phương thức find, thuộc tính self.head bị dời trực tiếp bằng lệnh self.head = self.head.next thay vì dùng biến tạm.
* Sau khi gọi playlist.find("ZM003"), vòng lặp dừng lại ngay khi gặp "ZM003", nên self.head trỏ tới node ZM003 (danh sách bị cắt mất hai bài đầu và chỉ còn ZM003 -> ZM004 -> None).

## 5. Các node ZM001, ZM002 còn trong bộ nhớ không? Còn đi tới được không?

* Không còn đi tới được: Vì self.head đã bị dời sang ZM003 và danh sách liên kết đơn chỉ có liên kết một chiều từ trước ra sau, không còn bất kỳ con trỏ nào giữ tham chiếu tới ZM001 hay ZM002 nên không thể truy cập lại chúng từ playlist.
* Trong bộ nhớ: Ngay khi không còn biến hay node nào tham chiếu tới ZM001 và ZM002, cơ chế dọn rác (Garbage Collector) của Python sẽ tự động giải phóng hai node này khỏi bộ nhớ.

## 6. Vì sao find("ZM999") trả về 2? Khi không tìm thấy phải trả về gì?

* Vì sao trả về 2: Do lần gọi find("ZM003") trước đó đã làm self.head trỏ tới ZM003, danh sách lúc này chỉ còn lại 2 node (ZM003 và ZM004). Khi find("ZM999") duyệt hết 2 node này, position tăng từ 0 lên 1 rồi lên 2 trước khi self.head thành None và thoát vòng lặp. Ở cuối hàm, code viết return position nên trả về giá trị 2.
* Giá trị đúng khi không tìm thấy: Khi duyệt hết danh sách mà không khớp mã bài hát nào, hàm phải trả về None (return None).

## 7. Vòng lặp của find viết lại với biến current

```
def find(self, code):
    # Trả về vị trí (tính từ 0) của bài có mã code, không có thì trả None
    current = self.head
    position = 0
    while current is not None:
        if current.value == code:
            return position
        current = current.next
        position += 1
    return None
```

Cách viết này giữ nguyên self.head ban đầu của danh sách phát và trả về None nếu không tìm thấy.

## 8. Big-O thời gian của count và find, kèm lý do

* count() có độ phức tạp thời gian là $O(n)$ (với $n$ là số bài hát trong danh sách), vì phương thức phải duyệt tuần tự qua toàn bộ $n$ node từ head đến cuối danh sách để đếm.
* find(code) có độ phức tạp thời gian là $O(n)$ trong trường hợp xấu nhất (bài hát nằm ở cuối danh sách hoặc không tồn tại trong danh sách) và $O(1)$ trong trường hợp tốt nhất (bài hát nằm ngay tại head), vì danh sách liên kết đơn không hỗ trợ truy cập ngẫu nhiên theo chỉ số mà phải dò lần lượt từng node từ đầu đến cuối.
