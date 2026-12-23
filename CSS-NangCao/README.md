# Lab 07 - Advanced CSS: Layout

Tài liệu thực hành môn **Phát triển ứng dụng TMĐT** - xây dựng portfolio điều hướng các bài tập Advanced CSS về bố cục và hiệu ứng.

## 👤 Thông tin sinh viên

| Thông tin | Nội dung |
|---|---|
| Họ và tên | Nguyễn Thị Kim Nguyên |
| MSSV | 89252020056 |
| Lớp học phần | Phát triển ứng dụng TMĐT - 26C3INF50902701 |
| GitHub Repository | [https://github.com/username/my-repository](https://github.com/username/my-repository) |
| GitHub Pages | [https://username.github.io/my-repository/](https://username.github.io/my-repository/) |

> Thay `username` và `my-repository` bằng tên tài khoản cùng repository thực tế. Nếu Pages được cấu hình để sử dụng thư mục gốc, URL trang chủ có dạng `https://username.github.io/my-repository/`.

## 🎯 Mục tiêu thực hiện Lab 07

- Hiểu và vận dụng document flow, positioning, z-index trong thiết kế giao diện.
- Thực hành float, clear và xử lý các phần tử trôi trong layout.
- Xây dựng bố cục đa cột, responsive bằng Media Queries và viewport.
- Sử dụng transforms, transitions, filters và animations để tạo tương tác trực quan.
- Làm quen với Bootstrap Grid System và các thành phần giao diện.
- Tạo trang portfolio responsive, dễ điều hướng và có thể public bằng GitHub Pages.

## 📁 Cấu trúc thư mục

Repository được tổ chức theo cấu trúc sau:

```text
my-repository/
├── index.html                  # Trang chủ portfolio (điểm vào GitHub Pages)
├── CSS-NangCao/
│   ├── style.css               # CSS của trang portfolio
│   ├── README.md               # Tài liệu Lab 07
│   ├── Lab07/
│   │   ├── lab07-exercise01.html
│   │   ├── lab07-exercise02.html
│   │   ├── ...
│   │   └── lab07-exercise19.html
│   ├── bootstrap/
│   │   └── (các file/thư viện hoặc tài nguyên Bootstrap)
│   └── images/
│       └── Profile.png         # Ảnh đại diện
└── Lab07/                      # Exercise được liên kết từ trang chủ (nếu đặt tại thư mục gốc)
    └── lab07-exercise*.html
```

Khi trang chủ nằm ở thư mục gốc, GitHub Pages chủ yếu truy cập trang portfolio qua URL gốc `/`; các đường dẫn tài nguyên và bài tập cần thống nhất với nơi lưu thực tế của thư mục `CSS-NangCao` và `Lab07`.

## 📚 Nội dung các nhóm Exercise

| Exercise | Nhóm | Nội dung / mục tiêu |
|---|---|---|
| 7.1 | Flow & positioning | Thực hành thay đổi document flow và layout cơ bản |
| 7.2 | Flow & positioning | Định vị phần tử với các giá trị position |
| 7.3 | Flow & positioning | Ứng dụng positioning trong bố cục |
| 7.4 | Z-index | Xếp lớp phần tử và kiểm soát thứ tự hiển thị |
| 7.5 | Float & clear | Thực hành float cơ bản |
| 7.6 | Float & clear | Sử dụng clear để xử lý phần tử trôi |
| 7.7 | Float & layout | Kết hợp float trong bố cục |
| 7.8 | Positioning | Bài tập định vị nâng cao |
| 7.9 | Positioning | Ứng dụng positioning trong giao diện |
| 7.10 | Multi-column | Bố cục nhiều cột |
| 7.11 | Responsive | Responsive design với Media Queries |
| 7.12 | Viewport | Điều chỉnh layout theo viewport |
| 7.13 | Viewport/Responsive | **Làm chung trên bộ file của Exercise 7.12**, không có file exercise riêng |
| 7.14 | CSS effects | Transforms |
| 7.15 | CSS effects | Transitions |
| 7.16 | CSS effects | Filters |
| 7.17 | CSS effects | Animations |
| 7.18 | CSS effects | Kết hợp các hiệu ứng chuyển động và tương tác |
| 7.19 | Bootstrap | Bootstrap Grid System |

> Ghi chú: Exercise **7.13 thực hiện chung trên bộ file của 7.12** (`lab07-exercise12.html` và các tài nguyên liên quan), thay vì tạo một bộ file 7.13 riêng.

## 🌐 Hướng dẫn truy cập trên GitHub Pages

1. Push toàn bộ repository lên GitHub.
2. Mở repository trên GitHub, vào **Settings → Pages**.
3. Chọn source phát hành (thường là nhánh `main` và thư mục `/root`).
4. Chờ GitHub Pages tạo URL, sau đó truy cập trang chủ.

Ví dụ:

```text
https://username.github.io/my-repository/
https://username.github.io/my-repository/CSS-NangCao/
https://username.github.io/my-repository/CSS-NangCao/Lab07/lab07-exercise01.html
https://username.github.io/my-repository/Lab07/lab07-exercise01.html
```

Trong đó:

- `username` là tên tài khoản GitHub.
- `my-repository` là tên repository.
- Nếu phiên bản Lab được triển khai trong thư mục `CSS-NangCao` kèm file `index.html`, URL tương ứng có dạng `https://username.github.io/my-repository/CSS-NangCao/`.
- URL `/Lab07/` hoặc `/CSS-NangCao/Lab07/` tùy vị trí thư mục bài tập thực tế trong repository.

Khi thay tên tài khoản, tên repository hoặc vị trí thư mục Exercise, cần cập nhật các liên kết tương đối trong `index.html` để tránh lỗi 404.
