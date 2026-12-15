# odoo_lab - Hồ Quốc Khương (MSSV: 091207007303)

Bài tập cá nhân môn **Công nghệ phần mềm**: Triển khai Odoo 19.0 Community trên Docker và quản lý mã nguồn bằng Git.

## Các thành phần quản lý trong Repo Git
- `compose.yaml`: Cấu hình khởi chạy dịch vụ `odoo:19.0` và `postgres:15`.
- `.env.example` & `config/odoo.conf.example`: File mẫu cấu hình môi trường (không đưa mật khẩu thật lên Git).
- `.gitignore`: Loại trừ file chứa secrets (`.env`, `odoo.conf`), thư mục backup và file tạm.
- `addons/`: Chứa mã nguồn các Custom Addons phát triển thêm (`lab_sale_extension`).
