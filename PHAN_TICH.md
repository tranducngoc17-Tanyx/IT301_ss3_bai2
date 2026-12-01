# Phân tích và thiết kế quản lý kho sách Fahasa

## 1. Dữ liệu
Kho là list hai chiều, mỗi sách gồm mã, tên, số lượng tồn và giá bán. Mã được chuẩn hóa bằng strip và upper. Dữ liệu chỉ lưu trong bộ nhớ.

## 2. Input/Output và xử lý lỗi

| Chức năng | Input | Output |
|---|---|---|
| Xem kho | Danh sách sách | Danh sách đánh số, tổng đầu sách, tổng cuốn, tổng trị giá; kho rỗng báo Kho sách đang trống. |
| Nhập sách | Mã; số lượng nếu đã có; tên, giá, số lượng nếu mới | Tồn mới hoặc sách mới ở cuối kho |
| Bán sách | Mã, số lượng | Tên sách và số cuốn còn lại |
| Top 3 | Danh sách kho | Tối đa 3 sách theo tồn giảm dần; kho rỗng báo trống |
| Thoát | Lựa chọn 5 | Đã đóng sổ kho. Hẹn gặp lại! |

- Số lượng hoặc giá bằng 0, âm, số thực, chữ hoặc rỗng: báo lỗi tương ứng phải là số nguyên dương.
- Bán mã không tồn tại: báo mã sách không có trong kho. Bán quá tồn: báo số cuốn còn lại. Bán đúng tồn: cập nhật về 0.
- Thêm sách: kiểm tra mã rỗng, mã trùng, tên rỗng, giá và số lượng trước khi append.
- Mọi lỗi nghiệp vụ không thay đổi kho; CLI bắt ValueError và in tiền tố Lỗi:.
- Menu sai: in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. rồi lặp lại.

## 3. Luồng chương trình
1. Tạo bản sao kho mẫu.
2. In menu và đọc lựa chọn.
3. Gọi chức năng tương ứng; kiểm tra dữ liệu trước khi cập nhật.
4. In kết quả hoặc lỗi rồi quay lại menu.
5. Nếu chọn 5, in lời chào và kết thúc.

## 4. Top 3 và độ phức tạp
Dùng sorted với khóa số lượng và reverse=True. Python sắp xếp ổn định nên các sách cùng tồn giữ thứ tự ban đầu. sorted tạo danh sách mới, không thay đổi thứ tự kho như sort tại chỗ. Bộ nhớ phụ O(n) cho danh sách sắp xếp và vùng làm việc; kết quả tối đa 3 phần tử.

| Chức năng | Thời gian xấu nhất | Bộ nhớ phụ |
|---|---|---|
| Xem kho | O(n) | O(1) |
| Nhập sách | O(n) | O(1) |
| Bán sách | O(n) | O(1) |
| Top 3 | O(n log n) | O(n) |

n là số đầu sách; append có chi phí trung bình phân bổ O(1). Không tính bộ nhớ lưu dữ liệu kho và giả sử độ dài chuỗi cố định.
