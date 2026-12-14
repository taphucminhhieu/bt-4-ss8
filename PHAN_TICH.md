
# Phân tích lỗi: lịch sử nghe nhạc

## 1. Sau bốn lệnh add_last, prev của ZM004 và của ZM002 là gì?

Trong code cũ, prev của node ZM004 là None và prev của node ZM002 cũng là None. Lý do là add_last chỉ nối next của node cuối cũ đến node mới, chưa gán prev cho node mới.

## 2. Vì sao duyệt xuôi đủ bốn bài, duyệt ngược chỉ được một bài?

Duyệt xuôi bắt đầu từ head và đi theo next. Code cũ đã nối next lần lượt từ ZM001 đến ZM004 nên duyệt xuôi vẫn thấy đủ bốn bài. Duyệt ngược bắt đầu từ tail là ZM004 và đi theo prev. Vì prev của ZM004 đang là None nên vòng lặp dừng ngay, chỉ in được ZM004.

## 3. Dòng lệnh cần thêm trong add_last: ở nhánh nào, trước hay sau self.tail = node, vì sao?

Cần thêm dòng node.prev = self.tail ở nhánh else, sau self.tail.next = node và trước self.tail = node. Khi đó node.prev nhận node cuối cũ. Phải gán trước khi cập nhật tail, vì sau self.tail = node thì self.tail đã là node mới, nếu gán prev lúc đó thì node.prev sẽ trỏ vào chính nó.

## 4. Sau khi sửa add_last, dòng "Bài đứng trước bài cũ nhất" in ra gì? Vì sao?

Nếu chỉ sửa add_last mà chưa sửa remove_first, dòng này sẽ in ra một đối tượng Node (địa chỉ hiển thị dạng <__main__.Node object at ...>), không phải None. Vì sau khi bỏ ZM001, head chuyển sang ZM002 nhưng prev của ZM002 vẫn trỏ về ZM001. remove_first chưa xóa liên kết ngược này.

## 5. Lệnh cần thêm trong remove_first để head mới không còn liên kết về node đã bỏ

Sau khi cập nhật self.head = self.head.next, nếu head mới không phải None thì cần gán self.head.prev = None. Việc này xóa liên kết ngược từ head mới về node cũ đã bị bỏ.

## 6. Lịch sử một bài: sau remove_first thì head, tail là gì? Sửa thế nào?

Với danh sách chỉ có một bài, code cũ cập nhật head thành None nhưng tail vẫn trỏ đến node cũ. Cần kiểm tra sau khi cập nhật head: nếu head là None thì gán tail = None. Như vậy khi xóa node duy nhất, cả head và tail đều là None.

## 7. remove_first trên lịch sử trống: vì sao AttributeError? Kiểm tra gì, báo lỗi nào?

Khi lịch sử trống thì self.head là None. Code cũ truy cập self.head.value nên Python báo AttributeError vì None không có thuộc tính value. Cần kiểm tra nếu self.head is None thì raise IndexError("lịch sử nghe đang trống").

## 8. Vì sao không báo lỗi mà kết quả vẫn sai? Phát hiện loại lỗi này bằng cách nào?

Chương trình không báo lỗi vì các lệnh vẫn hợp lệ về cú pháp và không truy cập thuộc tính không tồn tại trong kịch bản đó, nhưng liên kết giữa các node bị thiết lập sai hoặc chưa đầy đủ. Đây là lỗi logic. Cần phát hiện bằng cách kiểm tra kết quả thực tế với kết quả mong đợi, kiểm tra liên kết prev và next ở từng node, đồng thời viết và chạy các unit test cho trường hợp nhiều node, xóa node đầu, xóa node duy nhất và xóa khi danh sách trống.
