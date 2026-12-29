
# Phân tích lỗi: thứ tự gọi khách lên xe

## 1. Chạy tay mã hiện tại

Dữ liệu ban đầu:

- app: V512 (07:05), V430 (07:20), V601 (08:00)
- counter: V108 (07:05), V220 (07:40), V305 (09:10)

Mã cũ sử dụng `pop(0)` nên mỗi lần lấy vé, phần tử đầu tiên bị xóa khỏi list.

| Vòng | app còn lại | counter còn lại | Cặp được so sánh | result |
|---|---|---|---|---|
| Ban đầu | V512, V430, V601 | V108, V220, V305 | Chưa so sánh | [] |
| 1 | V512, V430, V601 | V220, V305 | V512 và V108 | [V108] |
| 2 | V430, V601 | V220, V305 | V512 và V220 | [V108, V512] |
| 3 | V601 | V220, V305 | V430 và V220 | [V108, V512, V430] |
| 4 | V601 | V305 | V601 và V220 | [V108, V512, V430, V220] |
| 5 | [] | V305 | V601 và V305 | [V108, V512, V430, V220, V601] |

Sau vòng while:

- Vòng for thứ nhất duyệt app: app đã rỗng nên không thêm vé.
- Vòng for thứ hai cũng duyệt app: app vẫn rỗng nên không thêm vé.

Vì vậy V305 bị bỏ sót.

## 2. Lỗi cùng giờ đặt

Điều kiện cũ:

    if app[0] <= counter[0]:

Python so sánh tuple theo thứ tự từ phần tử đầu tiên.

Ví dụ:

    ("07:05", "V512") <= ("07:05", "V108")

Hai giờ bằng nhau nên Python tiếp tục so sánh mã vé.

Vì "V512" lớn hơn "V108", điều kiện sai và V108 được chọn trước.

Cách sửa:

    if app[i][0] <= counter[j][0]:

Chỉ so sánh giờ đặt vé. Khi hai giờ bằng nhau, điều kiện đúng nên vé ứng dụng được chọn trước.

## 3. Lỗi bỏ sót khách

Hai vòng for cũ:

    for time, code in app:
        result.append(code)

    for time, code in app:
        result.append(code)

Vòng for thứ hai duyệt nhầm app thay vì counter.

Cách sửa:

    for time, code in app[i:]:
        result.append(code)

    for time, code in counter[j:]:
        result.append(code)

Khi ứng dụng hết vé trước, quầy vẫn còn vé thì vòng for thứ hai phải lấy phần còn lại của counter.

Nếu quầy hết vé trước ứng dụng, vòng for thứ nhất thêm các vé còn lại của app. Tuy nhiên vòng for thứ hai cũ lại duyệt app lần nữa nên có thể thêm trùng các vé ứng dụng còn lại.

## 4. Lỗi sửa list vào và cách dùng chỉ số

Mã cũ dùng:

    app.pop(0)
    counter.pop(0)

pop(0) xóa phần tử đầu tiên khỏi list.

Điều này làm thay đổi dữ liệu đầu vào, khiến số vé của từng nguồn sau khi gọi hàm không còn chính xác.

Với list dài n phần tử, pop(0) cần dịch chuyển tối đa n-1 phần tử còn lại sang trái, nên tốn O(n) bước.

Cách sửa dùng hai chỉ số:

    i = j = 0

- i: vị trí đang xét trong app.
- j: vị trí đang xét trong counter.
- Khi lấy vé ứng dụng, tăng i lên 1.
- Khi lấy vé quầy, tăng j lên 1.

Không xóa phần tử khỏi list nên dữ liệu đầu vào được giữ nguyên.

## 5. Lỗi ứng với bước nào

Các bước của thuật toán trộn:

- B1: Khởi tạo result và hai chỉ số i, j.
- B2: So sánh giờ đặt của hai vé hiện tại.
- B3: Thêm vé được chọn vào result và tăng chỉ số tương ứng.
- B4: Thêm toàn bộ vé còn lại của hai nguồn.
- B5: Trả về result.

Đối chiếu lỗi:

| Lỗi | Bước liên quan |
|---|---|
| So sánh cả tuple thay vì chỉ so giờ | B2 |
| Dùng pop(0), làm thay đổi dữ liệu | B3 |
| Vòng for thứ hai duyệt nhầm app | B4 |
| Không sử dụng hai chỉ số i, j | B1, B3, B4 |

## 6. Số phép so sánh và độ phức tạp

Với dữ liệu đề bài:

- Vòng while thực hiện 5 phép so sánh giờ đặt.
- Sau đó thêm vé còn lại V305 mà không cần so sánh giờ.

Vậy tổng cộng có 5 phép so sánh giờ đặt.

Gọi:
- m là số vé ứng dụng.
- n là số vé tại quầy.

Mỗi vòng while lấy ra một vé nên có tối đa m + n - 1 phép so sánh.

Độ phức tạp thời gian: O(m + n).

Bộ nhớ phụ: O(m + n) do tạo list result mới.

## 7. Nếu đổi quy định cùng giờ

Quy định mới: khách quầy lên trước nếu cùng giờ.

Chỉ cần đổi một ký tự trong điều kiện:

    if app[i][0] < counter[j][0]:

Đổi `<=` thành `<`.

Khi hai giờ bằng nhau, điều kiện sai nên chọn vé tại quầy trước.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| app = [], counter = [("06:00", "V2")] | [V2] | [V2] |
| app = [("06:00", "V9")], counter = [("06:00", "V1")] | [V9, V1] | [V9, V1] |
| app = [("05:00", "V1")], counter = [("06:00", "V2"), ("07:00", "V3")] | [V1, V2, V3] | [V1, V2, V3] |
| app = [("06:00", "V2"), ("07:00", "V3")], counter = [("05:00", "V1")] | [V1, V2, V3] | [V1, V2, V3] |

Kết luận:

Hàm mới sử dụng hai chỉ số để trộn hai list đã được sắp xếp theo giờ đặt. Hàm ưu tiên vé ứng dụng khi trùng giờ, không sửa list đầu vào và không bỏ sót vé.
