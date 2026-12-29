PHÂN TÍCH BÀI TẬP MERGE SORT VÀ CHEAPEST
1. Phân tích lỗi
1.1. Cây chia Merge Sort

Dữ liệu ban đầu:

FT101: 05:30, giá 250
FT108: 06:30, giá 290
FT102: 07:00, giá 310
FT103: 09:15, giá 250
FT110: 10:00, giá 275
FT105: 13:00, giá 290

Cây chia:

text
                    [FT101, FT108, FT102, FT103, FT110, FT105]
                              /                    \
                  [FT101, FT108, FT102]       [FT103, FT110, FT105]
                     /          \                /          \
              [FT101, FT108]  [FT102]      [FT103, FT110]  [FT105]
                 /     \                       /      \
             [FT101] [FT108]               [FT103]  [FT110]

1.2. Các lần trộn của mã hiện tại

Mã cũ sử dụng điều kiện:

python
if key(left[i]) < key(right[j]):


Các lần trộn:

Lần 1: FT101 (250) và FT108 (290) → FT101, FT108.
Lần 2: FT103 (250) và FT110 (275) → FT103, FT110.
Lần 3: Trộn FT101, FT108 với FT102 → FT101, FT108, FT102.
Lần 4: Trộn FT103, FT110 với FT105 → FT103, FT110, FT105.
Lần 5: Trộn hai nửa cuối cùng.

Kết quả lần trộn cuối của mã cũ:

text
FT103, FT101, FT110, FT105, FT108, FT102

1.3. Nguyên nhân FT103 đứng trước FT101

FT103 bị đưa lên trước FT101 ở lần trộn cuối cùng.

Phép so sánh:

python
250 < 250


Kết quả là False nên chương trình lấy phần tử bên phải là FT103 trước.

1.4. Vì sao dấu < làm mất tính ổn định?

Thuật toán sắp xếp ổn định là thuật toán giữ nguyên thứ tự tương đối ban đầu của các phần tử có khóa bằng nhau.

Trong bài này, danh sách ban đầu đã được sắp xếp theo giờ khởi hành.

Khi hai chuyến có cùng giá, chuyến khởi hành sớm phải đứng trước.

Điều kiện < khiến chương trình lấy phần tử bên phải khi hai giá bằng nhau, làm mất tính ổn định.

Cách sửa:

python
if key(left[i]) <= key(right[j]):


Dấu <= giúp ưu tiên phần tử bên trái khi hai khóa bằng nhau.

1.5. Vì sao lỗi không xuất hiện khi mọi chuyến khác giá nhau?

Khi tất cả chuyến có giá khác nhau, không có trường hợp hai khóa bằng nhau.

Do đó, phép so sánh < vẫn xác định đúng phần tử có giá thấp hơn. Lỗi mất tính ổn định không ảnh hưởng đến kết quả.

1.6. Lỗi khi k âm

Trong Python:

python
a = [1, 2, 3, 4, 5]

print(a[:-1])


Kết quả:

text
[1, 2, 3, 4]


Với k = -1, chương trình lấy tất cả phần tử trừ phần tử cuối.

Với k = 0:

python
a[:0]


Kết quả là:

text
[]


Cách sửa là kiểm tra k trước khi sắp xếp:

python
if k <= 0:
    return []

1.7. Nếu sử dụng sorted()

Nếu thay bằng:

python
ranked = sorted(trips, key=lambda t: t[1])


Kết quả vẫn đúng quy định cùng giá thì chuyến sớm trước.

Vì sorted() trong Python là thuật toán sắp xếp ổn định, giữ nguyên thứ tự ban đầu của các phần tử có khóa bằng nhau.

Tuy nhiên, bài tập yêu cầu tự cài đặt Merge Sort nên không sử dụng sorted().

1.8. Độ phức tạp

Gọi n là số chuyến xe.

Merge Sort có độ phức tạp thời gian O(n log n).
Lấy k phần tử đầu có độ phức tạp O(k).
Tổng thời gian: O(n log n).
Bộ nhớ phụ: O(n).

Khi k rất nhỏ và n lớn, có thể sử dụng Max-Heap kích thước k để duy trì các chuyến có giá thấp nhất.

Độ phức tạp dự kiến O(n log k).

2. Bốn bộ dữ liệu kiểm thử
Trường hợp 1: k = 0

Dữ liệu:

python
cheapest([("05:30", 250, "FT101")], 0)


Kết quả mong đợi:

text
[]

Trường hợp 2: k lớn hơn số chuyến

Dữ liệu:

python
cheapest([
    ("05:30", 250, "FT101"),
    ("06:30", 200, "FT102")
], 5)


Kết quả mong đợi:

text
['FT102', 'FT101']

Trường hợp 3: Danh sách rỗng

Dữ liệu:

python
cheapest([], 3)


Kết quả mong đợi:

text
[]

Trường hợp 4: Ba chuyến cùng giá

Dữ liệu:

python
cheapest([
    ("05:30", 250, "FT101"),
    ("06:30", 250, "FT102"),
    ("07:00", 250, "FT103")
], 3)


Kết quả mong đợi:

text
['FT101', 'FT102', 'FT103']

3. Kết quả chạy chương trình

Lệnh:

bash
python chuyen_re_nhat.py


Kết quả mong đợi:

text
Ba chuyến rẻ nhất: ['FT101', 'FT103', 'FT110']
Hai chuyến rẻ nhất: ['FT101', 'FT103']
Khách nhập -1: []
Khách nhập 10: 6 chuyến

4. Kết luận

Chương trình ban đầu có hai lỗi:

Sử dụng dấu < thay vì <= trong vòng trộn Merge Sort, khiến thuật toán mất tính ổn định.
Không kiểm tra k nhỏ hơn hoặc bằng 0 trước khi cắt danh sách, khiến trường hợp k âm trả về kết quả sai.

Sau khi sửa hai lỗi trên, chương trình đáp ứng đặc tả: sắp xếp ổn định theo giá, giữ thứ tự giờ khởi hành khi cùng giá, không thay đổi danh sách ban đầu và xử lý đúng các giá trị k.

Kết quả kiểm thử thực tế: Cần chạy chương trình và pytest trên máy để ghi nhận kết quả thực tế, không thay thế bằng kết quả dự kiến.