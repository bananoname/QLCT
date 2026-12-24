# QLCT: quản lý quỹ và thu chi

Ứng dụng web quản lý quỹ, thu chi, công nợ và tạm ứng. Viết bằng ASP.NET MVC 5, Entity Framework 6 (Database First) và SQL Server.

## Chức năng

| Chức năng | Controller |
|---|---|
| Quỹ | `Quy` |
| Thu chi | `ThuChi` |
| Công nợ và thanh toán | `CongNo`, `ThanhToan` |
| Tạm ứng và chi tiết tạm ứng | `TamUng`, `CTTamUng` |
| Tài khoản, đổi mật khẩu, đăng nhập (vai trò ADMIN và USER) | `TaiKhoan`, `Login` |

## Yêu cầu

- Visual Studio có workload *ASP.NET and web development*, .NET Framework 4.8
- SQL Server

## Cài đặt

1. Tạo database `QLTC`: restore `WebsiteMVC/Database/QLTC.bak`, hoặc dùng `WebsiteMVC/Script/script.sql`.
2. Trong `WebsiteMVC/WebsiteMVC/Web.config`, đổi `data source` của `QLTCEntities` thành tên SQL Server của bạn. Mặc định kết nối bằng Windows Authentication.
3. Mở `WebsiteMVC/WebsiteMVC.sln`, restore NuGet packages rồi nhấn F5.

`script.sql` ở thư mục gốc chỉ là câu lệnh sửa số dư một quỹ, **không phải** script cài đặt.
