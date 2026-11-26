# CP Key Server (Cao Phong)

Server quản lý Key khóa Module Android trực tiếp trên GitHub.

## Cấu trúc chuẩn `data.json`
Giữ đúng định dạng xuống dòng (multi-line, indent 2 spaces) và thứ tự 3 trường `"username"` → `"serial"` → `"price"` để tương thích 100% với bộ lọc `awk`:

```json
[
  {
    "username": "CaoPhong_Admin",
    "serial": "6fe4063c",
    "price": 50
  }
]
```

## Lệnh cấp quyền nhanh trên điện thoại (Termux `cpkey`)
- Mở Menu tương tác: `cpkey`
- Xem danh sách khách: `cpkey list`
- Thêm khách mới (tự động push GitHub): `cpkey add <Tên_Khách> <Serial> [Giá]`
- Xoá / Thu hồi quyền: `cpkey del <Tên_Hoặc_Serial>`
- Cấp quyền tự động cho máy đang cắm ADB: `cpkey adb <Tên_Khách> [Giá]`
- Tự động chèn khóa GitHub vào đầu module `.sh`: `cpkey lock <file_module.sh> [Giá]`
- Kiểm tra nhanh Serial: `cpkey check <Serial> [Giá]`
