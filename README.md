# Interactive-Chart-DSA

Bộ khung cho ứng dụng trực quan hóa cấu trúc dữ liệu và thuật toán (DSA), giúp quan sát từng bước thực thi bằng biểu đồ và hoạt ảnh tương tác.

## Trạng thái

Repository hiện có cấu trúc thư mục ban đầu và tài liệu tổ chức mã nguồn. Chưa có thuật toán, giao diện hay cấu hình chạy ứng dụng; framework và công cụ build sẽ được chọn khi bắt đầu triển khai.

## Cấu trúc thư mục

```text
Interactive-Chart-DSA/
├── public/
│   └── assets/                 # Tài nguyên tĩnh: hình ảnh, biểu tượng
├── src/
│   ├── algorithms/
│   │   ├── sorting/            # Thuật toán sắp xếp
│   │   ├── searching/          # Thuật toán tìm kiếm
│   │   ├── graphs/             # Thuật toán trên đồ thị
│   │   └── trees/              # Thuật toán trên cây
│   ├── data-structures/        # Mảng, danh sách, stack, queue, cây, đồ thị
│   ├── visualization/
│   │   ├── renderers/          # Vẽ trạng thái cấu trúc dữ liệu
│   │   └── animation/          # Điều phối phát, dừng, tốc độ và từng bước
│   ├── components/
│   │   ├── controls/           # Chọn thuật toán, nhập dữ liệu, nút điều khiển
│   │   └── layout/             # Bố cục trang và vùng hiển thị
│   ├── styles/                 # Kiểu dáng dùng chung
│   └── utils/                  # Tiện ích nhỏ dùng lại ở nhiều nơi
├── tests/
│   ├── algorithms/             # Kiểm thử kết quả và các bước thuật toán
│   ├── data-structures/        # Kiểm thử thao tác trên cấu trúc dữ liệu
│   └── visualization/          # Kiểm thử hiển thị và điều khiển hoạt ảnh
├── docs/
│   └── architecture.md         # Trách nhiệm và quan hệ giữa các phần
├── .gitignore
└── README.md
```

Các thư mục chưa có mã nguồn chứa `.gitkeep` để Git lưu được cấu trúc thư mục. Có thể xóa file này khi thêm nội dung thật vào thư mục tương ứng.

## Nguyên tắc phát triển

- Đặt logic thuật toán trong `src/algorithms/`, độc lập với giao diện và thư viện vẽ.
- Đặt các cấu trúc dữ liệu có thể tái sử dụng trong `src/data-structures/`.
- Để thuật toán mô tả từng bước xử lý; phần `visualization/` chịu trách nhiệm hiển thị và điều phối hoạt ảnh.
- Đặt thành phần giao diện trong `src/components/`, tách phần điều khiển khỏi bố cục.
- Tổ chức kiểm thử tương ứng với các phần mã nguồn trong `tests/`.

Xem [tài liệu kiến trúc](docs/architecture.md) để biết chi tiết.
