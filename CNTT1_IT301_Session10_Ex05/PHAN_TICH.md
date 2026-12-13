# Phân tích lỗi: chồng phiếu xuất kho cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần push; head sau lần pop đầu

Mỗi `push` tạo nút mới có `next` trỏ tới nút đỉnh cũ rồi cho `head` trỏ vào nút mới. Sau ba lần push PX01, PX02, PX03:

```text
head
 |
 v
[PX03 | next] --> [PX02 | next] --> [PX01 | None]        _size = 3
```

Mã gốc của `pop` chỉ đọc `self.head.value` rồi trả về; nó không đổi `head` và không giảm `_size`. Vì vậy sau lần `pop` đầu tiên `head` vẫn trỏ tới nút **PX03**, `_size` vẫn là 3. Lần `pop` tiếp theo lại bắt đầu từ cùng một `head`, đọc cùng một nút, nên lại ra PX03; chồng không bao giờ rỗng, `size()` luôn báo 3 và `peek()` luôn thấy PX03. PX02, PX01 vẫn còn trong chuỗi nhưng không có đường nào để tới được chúng.

## 2. Sửa pop; thứ tự các dòng

```python
def pop(self):
    if self.head is None:
        raise IndexError("ngăn xếp rỗng")
    value = self.head.value      # 1. đọc giá trị ở đỉnh
    self.head = self.head.next   # 2. chuyển head sang nút thứ hai
    self._size -= 1              # 3. giảm số phiếu
    return value                 # 4. trả về mã phiếu
```

Thêm hai dòng: `self.head = self.head.next` và `self._size -= 1`. Thứ tự bắt buộc là **đọc giá trị trước, chuyển head sau**. Nếu chuyển head trước rồi mới đọc `self.head.value` thì ta đọc nhầm giá trị của nút thứ hai (trả về PX02 thay vì PX03), và khi chồng chỉ có một phiếu thì `head` đã là `None` nên `self.head.value` ném `AttributeError`. Muốn đổi thứ tự thì phải giữ nút cũ trong biến tạm (`node = self.head; self.head = node.next; return node.value`). Dòng giảm `_size` có thể đứng trước hoặc sau dòng chuyển head, miễn là nằm trước `return`.

## 3. Nút PX03 cũ sau khi sửa

Sau khi `head` chuyển sang PX02, không còn biến nào trỏ tới nút PX03: `head` không, nút PX02 không (nút trỏ ngược lại không tồn tại vì đây là chuỗi đơn), và biến `value` chỉ giữ chuỗi `"PX03"` chứ không giữ nút. Bộ đếm tham chiếu của nút PX03 về 0 nên Python tự động giải phóng nó ngay (thu hồi bộ nhớ bằng đếm tham chiếu), người lập trình không cần xóa tay. Chuỗi `"PX03"` được trả về vẫn sống vì biến `value` và nơi gọi hàm đang giữ nó.

## 4. peek trả None

Đặc tả quy định chồng rỗng thì `peek()` phải báo `IndexError("ngăn xếp rỗng")`. Trả `None` làm "chồng rỗng" và "có một phiếu" khó phân biệt, lỗi bị che đi thay vì báo ngay. Tình huống ở màn hình quầy: mã hiển thị `"Phiếu đang xử lý: " + slips.peek()` sẽ ném `TypeError` (không nối được `None` vào chuỗi) hoặc, nếu dùng f-string, in ra dòng "Phiếu đang xử lý: None" khiến nhân viên tưởng có phiếu tên "None". Còn nếu `peek()` báo `IndexError` rõ ràng thì phần giao diện bắt lỗi và hiện "Không còn phiếu".

## 5. Big-O; vì sao cần _size

| Thao tác | Big-O | Lý do |
|---|---|---|
| `push` | O(1) | tạo một nút, đổi `head` |
| `pop` | O(1) | đọc đỉnh, đổi `head` |
| `peek` | O(1) | chỉ đọc `head.value` |
| `size` | O(1) | trả về `_size` |

Nếu không có `_size`, muốn biết số phiếu phải duyệt từ `head` đến `None`, tốn O(n). Màn hình quầy hiện số phiếu còn lại sau mỗi lần xử lý, nên chồng lớn sẽ bị chậm dần; giữ `_size` tăng ở `push`, giảm ở `pop` thì mỗi lần hỏi chỉ O(1). Hệ quả: `_size` phải được cập nhật đúng ở mọi nơi, và thiếu `_size -= 1` trong `pop` chính là lý do màn hình luôn báo còn 3 phiếu.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chồng 1 phiếu: push "A"; `pop()`; `size()`; `is_empty()` | `pop()` ra "A", `size()` = 0, `is_empty()` = True | Đạt |
| `pop()` trên chồng rỗng (và `peek()` trên chồng rỗng) | Cả hai báo `IndexError("ngăn xếp rỗng")` | Đạt |
| Push sau khi pop hết: push A, B; `pop()`; push X; `pop()`, `pop()` | Ra X rồi A, `size()` = 0 | Đạt |
| `peek()` hai lần liên tiếp trên chồng A, B | Cả hai lần ra "B", `size()` vẫn 2 (peek không lấy phiếu) | Đạt |

Chạy kịch bản của đề in đúng ba dòng kết quả mẫu, và `pytest -q` báo `4 passed`.

## 7. So sánh với ArrayStack (list, đỉnh ở cuối)

| Tiêu chí | `SlipStack` (chuỗi nút, đỉnh ở head) | `ArrayStack` (list, đỉnh ở cuối) |
|---|---|---|
| `push` | O(1) | O(1) khấu hao (`append`; thỉnh thoảng phải cấp phát lại mảng nên có lần O(n)) |
| `pop` | O(1) | O(1) (`pop()` ở cuối) |
| `peek`, `size` | O(1) | O(1) |
| Bộ nhớ thêm mỗi phần tử | 136 byte mỗi nút (đo bằng `sys.getsizeof` trên Python 3.12.3: nút + `__dict__`) | 8 byte mỗi ô (một con trỏ), cộng phần ô dự phòng chưa dùng do list cấp thừa |
| Cấp phát | từng nút rời rạc, không bao giờ phải sao chép cả cấu trúc | một mảng liên tục, tận dụng bộ nhớ đệm CPU tốt hơn |

Với 40.000 phiếu, `SlipStack` tốn thêm khoảng (136 - 8) × 40.000 ≈ 5.000 KiB so với `ArrayStack`. Về Big-O hai cách ngang nhau; `ArrayStack` tiết kiệm bộ nhớ hơn và thường nhanh hơn trong thực tế, còn `SlipStack` có ưu điểm mỗi `push` luôn O(1) thật sự (không có lần sao chép đột ngột) và không lãng phí ô dự phòng. Lưu ý quan trọng: ArrayStack phải đặt đỉnh ở **cuối** list; nếu đặt đỉnh ở đầu thì `pop(0)`/`insert(0, ...)` là O(n).
