Phân tích và thiết kế: ước lượng thời gian chạy báo cáo đêm

1. Input và Output của từng hàm
Hàm normalize(complexity): đầu vào là chuỗi complexity (str). Nếu hợp lệ trả về một trong 5 chuỗi chuẩn trong SUPPORTED. Trong bẫy 1 (thừa khoảng trắng, chữ hoa thường lẫn, ký tự mũ 2) vẫn trả về đúng dạng chuẩn. Trong bẫy 2 (O(n^3), O(2^n)) trả về None.
Hàm estimate_steps(complexity, n): đầu vào là chuỗi complexity (str) và số nguyên n (int). Hợp lệ trả về số bước ước lượng (int lớn hơn hoặc bằng 1). Bẫy 2 trả về None, bẫy 3 (n = 1) trả về 1, bẫy 4 (n <= 0) trả về None, bẫy 5 (n rất lớn) trả về số nguyên lớn chính xác.
Hàm growth_ratio(complexity, n1, n2): đầu vào là chuỗi complexity (str) và hai số nguyên n1, n2 (int). Hợp lệ trả về tỉ lệ tăng kiểu float làm tròn 1 chữ số thập phân. Bẫy 2 hoặc bẫy 4 (một trong hai lần ước lượng ra None) trả về None.
Hàm fits_window(complexity, n, steps_per_second, seconds): đầu vào là complexity (str) và ba số nguyên (int). Hợp lệ trả về câu thông báo Kịp hoặc Không kịp kèm số bước. Bẫy 2 trả về "Không hỗ trợ độ phức tạp ..." (bỏ khoảng trắng hai đầu), bẫy 4 trả về "Số lượng dữ liệu phải lớn hơn 0.".

2. Các bước chuẩn hóa trong normalize
Bước 1: xóa hết khoảng trắng trong chuỗi bằng strip() và replace(" ", "").
Bước 2: đổi ký tự mũ 2 thành ^2.
Bước 3: đổi toàn bộ sang chữ thường.
Bước 4: nếu chuỗi bắt đầu bằng o( thì đổi thành O(.
Bước 5: đối chiếu với 5 dạng chuẩn trong SUPPORTED, không khớp thì trả về None.
Ví dụ từng cách viết ở bẫy 1:
Chuỗi " o(log N) ": bước 1 thành o(logN), bước 2 vẫn là o(logN), bước 3 và 4 thành O(logn), kết quả là O(log n).
Chuỗi "O( n log n )": bước 1 thành O(nlogn), bước 2 vẫn là O(nlogn), bước 3 và 4 thành O(nlogn), kết quả là O(n log n).
Chuỗi O(n mũ 2): bước 1 giữ nguyên không cách, bước 2 đổi ký tự mũ 2 thành O(n^2), bước 3 và 4 giữ nguyên O(n^2), kết quả là O(n^2).

3. Mã giả của estimate_steps và lý do dùng halvings
hàm estimate_steps(complexity, n):
    std = normalize(complexity)
    nếu std là None hoặc n <= 0:
        trả về None
    nếu std == "O(1)": steps = 1
    ngược lại nếu std == "O(log n)": steps = halvings(n)
    ngược lại nếu std == "O(n)": steps = n
    ngược lại nếu std == "O(n log n)": steps = n nhân halvings(n)
    ngược lại: steps = n nhân n
    nếu steps < 1: steps = 1
    trả về steps
Phải dùng lại halvings thay vì tự tính math.log vì halvings dùng phép chia nguyên // 2, tránh sai số số thực và đúng với định nghĩa số lần chia đôi n cho đến khi còn 1 ở bài học.

4. growth_ratio của O(n) và O(log n)
Với O(n), số bước ước lượng bằng đúng n nên tỉ lệ tăng luôn bằng n2 / n1 (ví dụ n tăng 10 lần từ 1.000 lên 10.000 thì số bước tăng đúng 10.0 lần).
Với O(log n), khi n tăng 10 lần từ 1.000 lên 10.000, số lần chia đôi chỉ tăng từ 9 lên 13 nên tỉ lệ là 13 / 9 = 1.4, rất gần 1 vì log tăng rất chậm.

5. Độ phức tạp
Hàm halvings: thời gian O(log n) vì mỗi lượt lặp n giảm đi một nửa cho đến khi còn 1.
Hàm estimate_steps: thời gian xấu nhất là O(log n) khi gặp O(log n) hoặc O(n log n) vì phải gọi halvings(n), còn các trường hợp O(1), O(n), O(n^2) chỉ tốn O(1).
Công cụ ước lượng O(n^2) với n = 2.000.000 vẫn chạy tức thì vì hàm chỉ thực hiện đúng 1 phép nhân n nhân n (mất O(1)), chứ không chạy vòng lặp lồng nhau n nhân n lần như báo cáo thật.
