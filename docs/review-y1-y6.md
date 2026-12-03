# Bảng rà soát Y1–Y6 (Giai đoạn 1)

| Yêu cầu | Tiêu chí con | Trạng thái | Bằng chứng (file:dòng hoặc output lệnh) | Việc đã sửa / Ghi chú |
|---|---|---|---|---|
| **Y1** | Dự án NUnit .NET + Selenium WebDriver, `dotnet build` & `dotnet test` chạy được | ĐẠT | `src/SauceDemo.Tests/SauceDemo.Tests.csproj:1-22` (`net8.0`, `NUnit 3.14.0`, `Selenium.WebDriver 4.52.0`); `dotnet build` (0 Error), `dotnet test` (16/16 Passed) | Không cần sửa |
| **Y1** | ≥1 test mở saucedemo kiểm tra tiêu đề XANH | ĐẠT | `src/SauceDemo.Tests/Tests/SmokeTests.cs:10-16` (`Test_TrangChu_TieuDeChinhXac` kiểm tra `"Swag Labs"`) | Không cần sửa |
| **Y1** | Git khởi tạo từ đầu, commit Conventional Commits | THIẾU (1 commit cũ) | `git log --oneline`: hầu hết đúng chuẩn (`chore:`, `feat:`, `ci:`, `refactor:`), riêng `f5065a6 BAO CAO ASM1` commit thẳng lên `main` không đúng Conventional Commits | Không viết lại lịch sử đã push; ghi nhận trong tài liệu và tuân thủ nhánh + Conventional Commits từ đây trở đi |
| **Y2** | Luồng đăng nhập đúng + xác nhận trang sản phẩm | ĐẠT | `src/SauceDemo.Tests/Tests/LoginFlowTests.cs:11-24` (`Test_DangNhapThanhCong_ChuyenDenTrangInventory`) | Không cần sửa |
| **Y2** | Luồng thứ 2: thêm sản phẩm vào giỏ + mở giỏ hàng | ĐẠT | `src/SauceDemo.Tests/Tests/LoginFlowTests.cs:27-47` (`Test_DangNhap_ThemSanPhamVaoGio_MoGioHang_XacNhanSanPham`) | Không cần sửa |
| **Y2** | Locator ổn định (`id` / `data-test`), không XPath dài | ĐẠT | Grep `XPath` trong `src/` ra rỗng; toàn bộ locator dùng `By.Id` hoặc `By.CssSelector("[data-test='...']")` | Không cần sửa |
| **Y3** | Không còn `Thread.Sleep` toàn dự án | ĐẠT | Grep `Thread\.Sleep` trong `src/**/*.cs` trả về rỗng | Không cần sửa |
| **Y3** | Có `WebDriverWait` + ≥1 tình huống thực tế, không trộn `ImplicitWait` | ĐẠT | `BasePage.cs:17-31` dùng `WebDriverWait`; `ExplicitWaitTests.cs:11-54` test `performance_glitch_user` & lỗi trễ; grep `ImplicitWait` rỗng | Không cần sửa |
| **Y3** | Chạy 3 lần liên tiếp đều xanh (có log bằng chứng) | THIẾU -> ĐÃ BỔ SUNG | `docs/evidence/run1.txt` (58s), `run2.txt` (54s), `run3.txt` (53s) — cả 3 lần đều `Passed: 16, Failed: 0` | Đã chạy thật 3 lần liên tiếp và lưu output |
| **Y4** | `BasePage` có hàm tìm phần tử kèm chờ + các Page riêng | ĐẠT | `BasePage.cs:17-61`, `LoginPage.cs`, `InventoryPage.cs`, `CartPage.cs`, `CheckoutPage.cs` | Không cần sửa |
| **Y4** | Locator là `private`, trong `Tests/` không dùng `By.`/`FindElement` | ĐẠT | Tất cả Page dùng `private readonly By`; grep `By\.|FindElement` trong `Tests/*.cs` rỗng | Không cần sửa |
| **Y4** | Mô tả đổi locator chỉ sửa ở 1 chỗ | THIẾU -> ĐÃ BỔ SUNG | `docs/pom-locator-change.md` (thử nghiệm thật trên `LoginPage.cs:10`, chạy `LoginFlowTests` 2/2 Passed, rồi hoàn tác) | Đã bổ sung tài liệu chứng minh thực tế |
| **Y5** | `appsettings.json` + lớp đọc cấu hình + `BaseTest` SetUp/TearDown | ĐẠT | `appsettings.json:1-8`, `ConfigReader.cs:1-34`, `TestSettings.cs:1-10`, `BaseTest.cs:17-73` | Không cần sửa |
| **Y5** | Dữ liệu JSON + `[TestCaseSource]` ≥6 ca (thường/biên/lỗi) + `CopyToOutputDirectory` | ĐẠT | `login-data.json` (9 ca: 2 thường, 2 biên, 5 lỗi), `LoginTests.cs:12-30`, `SauceDemo.Tests.csproj:25-30` (`PreserveNewest`) | Không cần sửa |
| **Y6** | Song song theo class (`ParallelScope.Fixtures`), không `static` driver | ĐẠT | `AssemblyInfo.cs:3-4` (`ParallelScope.Fixtures`, `LevelOfParallelism(4)`), `BaseTest.cs:13` (`protected IWebDriver Driver`) | Không cần sửa |
| **Y6** | Log tiến trình, xuất `.trx`, tự chụp ảnh khi rớt | ĐẠT | `BaseTest.cs:20,45,47-55`, `ScreenshotHelper.cs:7-45` | Không cần sửa |
| **Y6** | So sánh thời gian tuần tự vs song song | THIẾU -> ĐÃ BỔ SUNG | `docs/benchmark-parallel.md` (Tuần tự TB 71.22s vs Song song TB 60.29s, nhanh hơn 15.35%) | Đã chạy lại benchmark thực tế 3 lần/chế độ và lưu tài liệu |
