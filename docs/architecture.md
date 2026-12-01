# Tổ chức mã nguồn

Tài liệu này mô tả cách tổ chức dự kiến cho Interactive-Chart-DSA. Các thư mục hiện là bộ khung, chưa có phần triển khai.

## Thuật toán và cấu trúc dữ liệu

`src/algorithms/` chứa thuật toán theo nhóm: sắp xếp, tìm kiếm, đồ thị và cây. Mỗi thuật toán nên nhận dữ liệu đầu vào rõ ràng, trả kết quả và mô tả các bước xử lý cần trực quan hóa. Không thao tác trực tiếp với DOM hay gọi thư viện vẽ từ phần này.

`src/data-structures/` chứa các cấu trúc dữ liệu cùng thao tác liên quan, độc lập với cách chúng được hiển thị. Thuật toán có thể sử dụng các cấu trúc này khi cần.

## Trực quan hóa

`src/visualization/renderers/` chuyển trạng thái dữ liệu thành hình ảnh trên vùng hiển thị. Công nghệ vẽ sẽ được chọn khi triển khai.

`src/visualization/animation/` quản lý tiến trình phát lại các bước: phát, tạm dừng, thay đổi tốc độ, đi từng bước và đặt lại. Phần này điều phối việc hiển thị, không triển khai lại logic thuật toán.

## Giao diện

`src/components/controls/` chứa các điều khiển chọn thuật toán, nhập dữ liệu và điều khiển phát lại. `src/components/layout/` tổ chức bố cục trang và vị trí các vùng nội dung.

`src/styles/` chứa kiểu dáng dùng chung. `public/assets/` chứa tài nguyên tĩnh phục vụ giao diện. `src/utils/` chỉ dành cho tiện ích nhỏ được dùng ở nhiều phần; logic thuộc thuật toán hoặc hiển thị nên nằm trong phần tương ứng.

## Luồng xử lý dự kiến

1. Người dùng chọn thuật toán và nhập dữ liệu qua giao diện.
2. Thuật toán xử lý dữ liệu và mô tả các bước thực thi.
3. Bộ điều phối hoạt ảnh quản lý bước hiện tại theo thao tác người dùng.
4. Renderer hiển thị trạng thái của bước hiện tại.

## Kiểm thử

`tests/algorithms/` kiểm tra kết quả, trường hợp biên và các bước xử lý. `tests/data-structures/` kiểm tra thao tác và tính đúng đắn của cấu trúc dữ liệu. `tests/visualization/` kiểm tra cách hiển thị trạng thái và hành vi điều khiển phát lại.

Chưa có bộ kiểm thử hoặc lệnh chạy kiểm thử. Cấu hình sẽ được bổ sung cùng công cụ triển khai, tránh phụ thuộc sớm vào một framework cụ thể.
