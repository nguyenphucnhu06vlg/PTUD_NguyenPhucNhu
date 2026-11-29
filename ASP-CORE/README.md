Website Thương Mại Điện Tử - Quản Lý & Bán Phim (ASP.NET Core MVC)

Thông tin sinh viên thực hiện:

Họ và Tên: Nguyễn Phúc Như

MSSV: 31241023813

Môn học: Phát triển ứng dụng Thương mại điện tử

Giảng viên hướng dẫn: TS. Nguyễn Mạnh Tuấn

1. Mục tiêu Website

Dự án được xây dựng nhằm áp dụng kiến thức phát triển ứng dụng Web hiện đại với ASP.NET Core MVC (.NET 10) để tạo ra một hệ thống thương mại điện tử hoàn chỉnh (mô hình cửa hàng bán phim trực tuyến). Website đáp ứng các tiêu chí:

Quản lý danh mục sản phẩm (Phim) và phân loại (Thể loại) một cách trực quan, có ràng buộc dữ liệu chặt chẽ.

Cung cấp trải nghiệm mua sắm trực tuyến mượt mà cho khách hàng từ khâu xem sản phẩm, thêm vào giỏ hàng bằng Session cho đến đặt hàng (Checkout) và nhận email xác nhận tự động.

Triển khai thực tế ứng dụng và cơ sở dữ liệu lên môi trường hosting (Somee.com).

2. Công nghệ sử dụng

Framework: ASP.NET Core MVC (.NET 10.0 LTS)

Ngôn ngữ lập trình: C#, HTML5, CSS3, JavaScript

Giao diện (Frontend): Bootstrap 5, Razor Views

ORM & Cơ sở dữ liệu: Entity Framework Core 10.0, Microsoft SQL Server (triển khai trên Somee.com)

Xác thực & Phân quyền: ASP.NET Core Identity

Tiện ích mở rộng:

Newtonsoft.Json (Xử lý tuần tự hóa dữ liệu Session cho Giỏ hàng)

System.Net.Mail (Gửi email xác nhận đơn hàng qua Gmail SMTP với App Password)

Công cụ phát triển: Visual Studio Code (C# Dev Kit), SQL Server Management Studio (SSMS), Git & GitHub.

3. Chức năng chính

Xác thực người dùng (Authentication): Đăng ký tài khoản, đăng nhập và quản lý phiên làm việc thông qua ASP.NET Core Identity.

Quản lý Thể loại (Genres CRUD): Thêm, xem, sửa, xóa các thể loại phim.

Quản lý Sản phẩm / Phim (Movies CRUD):

Thêm, xem chi tiết, cập nhật và xóa phim.

Kiểm tra tính hợp lệ dữ liệu (Custom Validation): Ngày phát hành phải lớn hơn ngày hiện tại, giá bán tối thiểu, xếp hạng từ 1-5 sao, kiểm tra sự tồn tại của thể loại.

Upload hình ảnh: Hỗ trợ tải ảnh lên lưu vào wwwroot/images với tên ngẫu nhiên (GUID), tự động dùng ảnh mặc định (no-image.jpg) nếu không tải ảnh lên và giữ nguyên ảnh cũ khi cập nhật thông tin khác.

Giỏ hàng (Shopping Cart):

Lưu trữ giỏ hàng tạm thời trên Session (không ghi rác vào CSDL trước khi thanh toán).

Thêm sản phẩm vào giỏ, tự động cộng dồn số lượng nếu sản phẩm đã tồn tại, xóa sản phẩm khỏi giỏ và tự động tính tổng tiền.

Hiển thị tóm tắt số lượng và tổng tiền giỏ hàng trên thanh điều hướng (Navbar).

Thanh toán (Checkout) & Gửi Email:

Nhập thông tin giao hàng (ShippingDetail) với đầy đủ kiểm tra định dạng (Email, Số điện thoại).

Lưu thông tin hóa đơn (HoaDon), chi tiết hóa đơn (ChiTietHoaDon) và thông tin giao hàng vào SQL Server.

Tự động gửi email hóa đơn chi tiết đến khách hàng thông qua SMTP của Gmail.

4. Cấu trúc thư mục

Cấu trúc tổ chức mã nguồn trong Repository và dự án:

Existing-Repository/
└── ASP-CORE/
    ├── README.md                           # Tài liệu hướng dẫn và mô tả dự án
    ├── Report/                             # Thư mục chứa báo cáo
    │   └── BaiTap_CaNhan_ASP_CORE_LMS.docx # Báo cáo kết quả thực hiện
    ├── images/                             # Ảnh chụp màn hình minh chứng
    └── SourceCode/                         # Mã nguồn dự án ASP.NET Core MVC (MSSV_HoVaTen)
        ├── Controllers/                    # Xử lý logic điều hướng (MoviesController, GenresController...)
        ├── Data/                           # ApplicationDbContext và các file Migrations
        ├── Extension/                      # Tiện ích mở rộng (SessionExtensions.cs, EmailServiceNew.cs)
        ├── Models/                         # Các lớp thực thể (Movie, Genre, HoaDon, ChiTietHoaDon, ShippingDetail)
        ├── Validation/                     # Các bộ kiểm tra dữ liệu tùy chỉnh (GenreAttribute, CheckDateGreaterThanTodayAttribute)
        ├── Views/                          # Giao diện người dùng (Razor Views cho Movies, Genres, Shared...)
        ├── wwwroot/                        # Tài nguyên tĩnh (CSS, JS, thư viện Bootstrap, thư mục images/)
        ├── appsettings.json                # Cấu hình hệ thống (Chuỗi kết nối CSDL, cấu hình Email - Đã ẩn thông tin nhạy cảm)
        ├── Program.cs                      # Điểm khởi chạy ứng dụng, đăng ký Services và Middleware
        └── MSSV_HoVaTen.csproj             # Khai báo các gói NuGet và cấu hình project (.NET 10, tắt Nullable)


5. Cách cấu hình Cơ sở dữ liệu & Email

Lưu ý bảo mật: Vì lý do bảo mật, thông tin mật khẩu SQL Server và Gmail App Password không được đưa lên GitHub. Vui lòng tạo hoặc cập nhật file appsettings.json trong thư mục SourceCode trước khi chạy.

Bước 1: Cấu hình file appsettings.json

Mở file appsettings.json (hoặc copy từ appsettings.example.json nếu có) và cấu hình theo mẫu sau:

{
  "ConnectionStrings": {
    "DefaultConnection": "workstation id=<TEN_DB>.mssql.somee.com;packet size=4096;user id=<USER_LOGIN>;pwd=<MAT_KHAU_DB>;data source=<TEN_DB>.mssql.somee.com;persist security info=False;initial catalog=<TEN_DB>;TrustServerCertificate=True"
  },
  "Email": {
    "Address": "your-email@gmail.com",
    "AppPassword": "your-16-char-app-password"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}


Lưu ý: Bắt buộc phải có ;TrustServerCertificate=True ở cuối chuỗi kết nối SQL Server để tránh lỗi chứng chỉ SSL. Đối với Email, cần bật Xác minh 2 bước trên tài khoản Google và tạo App Password (16 ký tự).

Bước 2: Khởi tạo các bảng trong Cơ sở dữ liệu

Mở Terminal tại thư mục chứa file .csproj và chạy lệnh cập nhật database từ các Migrations có sẵn:

dotnet ef database update


(Nếu chưa cài đặt công cụ EF Core CLI trên máy, hãy chạy: dotnet tool install --global dotnet-ef --version 10.0.*)

6. Cách chạy ứng dụng (Local)

Yêu cầu môi trường

.NET 10.0 SDK

Visual Studio Code (cài đặt extension C# Dev Kit) hoặc Visual Studio 2022/2026.

Các bước thực hiện

Clone repository về máy:

git clone <URL_REPOSITORY_CUA_BAN>
cd <TEN_REPO>/ASP-CORE/SourceCode


Khôi phục các gói thư viện (NuGet Packages):

dotnet restore


Tin cậy chứng chỉ HTTPS cho localhost (chỉ cần làm 1 lần):

dotnet dev-certs https --trust


Chạy ứng dụng:

dotnet run --launch-profile https


(Hoặc mở thư mục bằng VS Code và nhấn phím F5).

Truy cập Website:
Quan sát thông báo Now listening on: https://localhost:<PORT> trên Terminal và mở đường dẫn này trên trình duyệt (Trang chủ mặc định sẽ điều hướng thẳng đến danh sách phim /Movies).

7. Thông tin Triển khai (Deployment)

Nền tảng Hosting: Somee.com (Free .NET Hosting & MS SQL)

URL Website: http://<ten-subdomain-cua-ban>.somee.com (Cập nhật link thực tế của bạn tại đây)
