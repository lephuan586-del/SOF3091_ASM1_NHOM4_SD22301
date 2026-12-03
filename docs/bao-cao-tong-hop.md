# BÁO CÁO TỔNG HỢP ASSIGNMENT
**Môn học**: SOF3091 – Kiểm thử nâng cao cùng AI (.NET)  
**Nhóm thực hiện**: Nhóm 4 – Lớp SD22301 – Cao đẳng FPT Polytechnic  
**Repository GitHub**: `https://github.com/lephuan586-del/SOF3091_ASM1_NHOM4_SD22301`  
**Hệ thống kiểm thử**: `https://www.saucedemo.com/`

---

## Y1 – Khởi tạo dự án NUnit .NET + Selenium WebDriver & Git chuẩn
- **Mục tiêu**: Xây dựng dự án kiểm thử NUnit .NET 8 + Selenium WebDriver, biên dịch và chạy test mở trang SauceDemo kiểm tra tiêu đề thành công; khởi tạo Git theo Conventional Commits.
- **Cách làm**:
  - Khởi tạo `SauceDemo.sln` và `src/SauceDemo.Tests/SauceDemo.Tests.csproj` (`net8.0`, `NUnit 3.14.0`, `Selenium.WebDriver 4.52.0`, `Selenium.Support 4.52.0`).
  - Viết `SmokeTests.Test_TrangChu_TieuDeChinhXac` mở `Settings.BaseUrl` và kiểm tra `Driver.Title == "Swag Labs"`.
  - Ghi nhận trong rà soát (`docs/review-y1-y6.md`): các commit ban đầu tuân thủ Conventional Commits (`chore:`, `feat:`, `ci:`, `refactor:`), riêng commit cũ `f5065a6 BAO CAO ASM1` trước đó commit thẳng vào `main` đã được ghi nhận không sửa lịch sử, từ giai đoạn rà soát trở đi tuân thủ nhánh + PR + Conventional Commits.
- **Bằng chứng**: `src/SauceDemo.Tests/SauceDemo.Tests.csproj`, `src/SauceDemo.Tests/Tests/SmokeTests.cs`, `docs/review-y1-y6.md`.
- **Kết quả thật**: `dotnet build` đạt 0 Warning / 0 Error; `Test_TrangChu_TieuDeChinhXac` Passed.

---

## Y2 – Kiểm thử luồng đăng nhập & giỏ hàng với Locator ổn định
- **Mục tiêu**: Tự động hóa luồng đăng nhập (`standard_user`) và luồng thứ 2 (thêm sản phẩm vào giỏ + mở giỏ hàng), sử dụng locator `id` / `data-test`, tránh XPath dài.
- **Cách làm**:
  - Triển khai `Test_DangNhapThanhCong_ChuyenDenTrangInventory` và `Test_DangNhap_ThemSanPhamVaoGio_MoGioHang_XacNhanSanPham` trong `LoginFlowTests.cs`.
  - Toàn bộ locator sử dụng `By.Id(...)` và `By.CssSelector("[data-test='...']")`; grep `XPath` toàn bộ `src/` trả về rỗng.
- **Bằng chứng**: `src/SauceDemo.Tests/Tests/LoginFlowTests.cs`, `src/SauceDemo.Tests/Pages/LoginPage.cs`, `src/SauceDemo.Tests/Pages/InventoryPage.cs`.
- **Kết quả thật**: 2/2 test trong `LoginFlowTests` Passed.

---

## Y3 – Explicit Wait (`WebDriverWait`) & Loại bỏ hoàn toàn `Thread.Sleep`
- **Mục tiêu**: Không dùng `Thread.Sleep` ở bất kỳ file `.cs` nào; xử lý tình huống tải chậm/lỗi trễ bằng `WebDriverWait`; chạy 3 lần liên tiếp đều XANH.
- **Cách làm**:
  - Xây dựng `BasePage.WaitVisible(By)` dùng `WebDriverWait`, bỏ qua `NoSuchElementException`, `StaleElementReferenceException`; không trộn `ImplicitWait`.
  - Kiểm thử `performance_glitch_user`, `locked_out_user`, sai mật khẩu trong `ExplicitWaitTests.cs`.
  - Chạy thực tế 3 lần liên tiếp với `TestSettings__Headless=true` và lưu log.
- **Bằng chứng**: `src/SauceDemo.Tests/Pages/BasePage.cs`, `src/SauceDemo.Tests/Tests/ExplicitWaitTests.cs`, `docs/evidence/run1.txt`, `docs/evidence/run2.txt`, `docs/evidence/run3.txt`.  
  `[CHÈN ẢNH: screenshots/test-3-lan-xanh.png]`
- **Kết quả thật**:
  - Grep `Thread.Sleep` trong `src/**/*.cs`: **0 kết quả**.
  - Lần 1: `Passed: 16, Failed: 0 (58 s)` | Lần 2: `Passed: 16, Failed: 0 (54 s)` | Lần 3: `Passed: 16, Failed: 0 (53 s)`.

---

## Y4 – Page Object Model (POM)
- **Mục tiêu**: Tổ chức `BasePage` + các Page riêng (`LoginPage`, `InventoryPage`, `CartPage`, `CheckoutPage`); toàn bộ locator là `private`; file test không gọi `By.` hay `FindElement` trực tiếp; chứng minh đổi locator chỉ sửa ở 1 chỗ.
- **Cách làm**:
  - Toàn bộ locator khai báo `private readonly By` trong các Page class.
  - Thử nghiệm thực tế sửa `_loginButton` trong `LoginPage.cs:10` từ `By.Id("login-button")` sang `By.CssSelector("[data-test='login-button']")`, chạy `LoginFlowTests` Passed 2/2, rồi hoàn tác.
- **Bằng chứng**: `src/SauceDemo.Tests/Pages/*.cs`, `docs/pom-locator-change.md`.
- **Kết quả thật**: Grep `By\.|FindElement` trong `src/SauceDemo.Tests/Tests/*.cs` trả về rỗng; sửa locator 1 dòng duy nhất tại `LoginPage.cs`, 2/2 test trong `LoginFlowTests` Passed trong 7s.

---

## Y5 – Cấu hình `appsettings.json` & Data-Driven Testing (`[TestCaseSource]`)
- **Mục tiêu**: Tách cấu hình (`BaseUrl`, `Browser`, `TimeoutSeconds`, `Headless`) ra `appsettings.json` + `ConfigReader`; `BaseTest` lo SetUp/TearDown; dữ liệu kiểm thử tách ra JSON chạy qua `[TestCaseSource]` phủ ≥6 ca (thường, biên, lỗi).
- **Cách làm**:
  - `ConfigReader.cs` đọc `appsettings.json` và cho phép ghi đè qua biến môi trường (`TestSettings__Headless`, `TestSettings__TimeoutSeconds`).
  - `SauceDemo.Tests.csproj` cấu hình `PreserveNewest` cho `appsettings.json` và `TestData\**\*.json`.
  - `login-data.json` gồm **9 ca** (2 ca thường, 2 ca biên: viết hoa/khoảng trắng, 5 ca lỗi: locked_out, sai mật khẩu, bỏ trống username/password/cả hai).
- **Bằng chứng**: `src/SauceDemo.Tests/appsettings.json`, `src/SauceDemo.Tests/Config/ConfigReader.cs`, `src/SauceDemo.Tests/TestData/login-data.json`, `src/SauceDemo.Tests/Tests/LoginTests.cs`.
- **Kết quả thật**: 9/9 test cases Data-Driven Passed.

---

## Y6 – Chạy song song, Báo cáo `.trx`, Screenshot lỗi & Benchmark
- **Mục tiêu**: Chạy song song theo fixture (`ParallelScope.Fixtures`), mỗi fixture dùng driver riêng; ghi log tiến trình; xuất báo cáo `.trx`; tự chụp ảnh màn hình khi test rớt; đo so sánh thời gian tuần tự vs song song.
- **Cách làm**:
  - Cấu hình `[assembly: Parallelizable(ParallelScope.Fixtures)]` và `[assembly: LevelOfParallelism(4)]` trong `AssemblyInfo.cs`.
  - `BaseTest.TearDown()` kiểm tra `TestStatus.Failed`, gọi `ScreenshotHelper.CaptureScreenshot` (đã chuẩn hóa tên file bằng Regex để tương thích artifact Linux/Windows) và đính kèm qua `TestContext.AddTestAttachment`.
  - Chạy thực nghiệm 3 lần tuần tự (`NumberOfTestWorkers=1`) và 3 lần song song (`NumberOfTestWorkers=4`) ở chế độ headless.
- **Bằng chứng**: `src/SauceDemo.Tests/AssemblyInfo.cs`, `src/SauceDemo.Tests/Utils/ScreenshotHelper.cs`, `docs/benchmark-parallel.md`.  
  `[CHÈN ẢNH: screenshots/bao-cao.png]`
- **Kết quả thật**:
  - Tuần tự (1 worker): 78.81s, 67.49s, 67.35s → Trung bình **71.22s**.
  - Song song (4 workers): 61.02s, 58.94s, 60.90s → Trung bình **60.29s** (nhanh hơn **15.35%**).

---

## Y7 – Khai thác AI có kiểm soát (Trọng tâm)
- **Mục tiêu**: Dùng AI sinh bộ test case cho Giỏ hàng & Thanh toán; chọn lọc GIỮ/BỎ/SỬA (loại ≥3 ca); dùng AI sinh Page Object + test method và thẩm định theo checklist 6 điểm; ghi lại ≥1 lần AI trả lời SAI thật.
- **Cách làm**:
  1. **Prompt 4 thành phần** (`docs/ai-review/01-prompt-testcases.md`): Xác định rõ Vai trò, Bối cảnh, Nhiệm vụ (18 test case Giỏ hàng & Thanh toán), Định dạng đầu ra & Ràng buộc.
  2. **Đầu ra thô từ AI** (`docs/ai-review/02-ai-raw-testcases.md`): Lưu nguyên văn 18 test case AI sinh ra.
  3. **Bảng chọn lọc GIỮ/BỎ/SỬA** (`docs/ai-review/03-selection-table.md`): Đối chiếu từng ca với DOM thật của SauceDemo → **GIỮ 9 ca**, **SỬA 5 ca**, **BỎ 4 ca**:
     - `TC_CHECKOUT_04`: Trùng lặp với `TC_CHECKOUT_03` (cùng trả về `Error: First Name is required`).
     - `TC_CHECKOUT_07`: Kết quả mong đợi mơ hồ, sai thực tế vì SauceDemo không chặn ký tự đặc biệt/khoảng trắng.
     - `TC_CHECKOUT_10`: Dữ liệu tĩnh giả lập (`SauceCard #31337`), giá trị kiểm thử thấp.
     - `TC_CHECKOUT_12`: Sai nghiệp vụ thật (AI đoán hệ thống chặn truy cập `/checkout-step-one.html` khi giỏ trống, thực tế SauceDemo vẫn mở bình thường).
  4. **Thẩm định Page Object & Test theo Checklist 6 điểm** (`docs/ai-review/04-ai-raw-pageobject.md` & `05-checklist-6-diem.md`): Phát hiện bản thô dùng `SeleniumExtras.WaitHelpers` (không có trong `.csproj`), comment dòng tạo `ChromeDriver`, hard-code URL và chưa kế thừa `BasePage`/`BaseTest`. Sau khi chuẩn hóa theo framework, mở rộng `CheckoutPage.cs`, cải tiến `BasePage.Type` dùng `Ctrl+A` + `Backspace` cho input React, và thêm `CheckoutExtendedTests.cs` (4 test cases).
  5. **Ghi nhận lỗi AI thật** (`docs/ai-review/06-ai-wrong-answer.md`): Ghi lại chi tiết 2 lỗi thật: (1) dùng `SeleniumExtras.WaitHelpers` + comment `_driver` + bỏ qua bước đăng nhập/thêm giỏ; (2) `TC_CHECKOUT_12` suy đoán sai hành vi SauceDemo khi giỏ hàng trống.
- **Bằng chứng**: Toàn bộ thư mục `docs/ai-review/01..06*.md`, `src/SauceDemo.Tests/Pages/CheckoutPage.cs`, `src/SauceDemo.Tests/Tests/CheckoutExtendedTests.cs`.
- **Kết quả thật**: `CheckoutExtendedTests` chạy XANH **4/4** (`18 s`), toàn bộ suite đạt **20/20 Passed**.

---

## Y8 – Git nhánh, Pull Request & Giải quyết Conflict
- **Mục tiêu**: Phát triển trên nhánh tính năng, mở và merge Pull Request thật vào `main`; mô phỏng và giải quyết 1 xung đột Git thật.
- **Cách làm**:
  - Toàn bộ công việc Y7–Y10 được làm trên các nhánh riêng (`fix/y1-y6-review`, `feature/ai-review-checkout`, `feature/y8-git-conflict`, `feature/ci-workflow`, `fix/ci-demo-fail`, `docs/y10-readme-and-report`) và merge qua Pull Request #8, #9, #10, #11, #12...
  - Mô phỏng conflict thật: tạo 2 nhánh `demo/conflict-a` và `demo/conflict-b` cùng sửa dòng 2 của `screenshots/README.md`, merge vào `feature/y8-git-conflict` gây `CONFLICT (content)`, giải quyết thủ công, xóa marker `<<<<<<< ======= >>>>>>>`, commit và merge PR #10.
- **Bằng chứng**: `docs/git-conflict.md`, `git log --oneline --graph --all`, PR #8–#12 trên GitHub.  
  `[CHÈN ẢNH: screenshots/pull-request.png]`
- **Kết quả thật**: Lịch sử PR đã merge sạch sẽ, nhánh `main` luôn build và chạy test xanh.

---

## Y9 – CI/CD GitHub Actions (Đỏ → Xanh)
- **Mục tiêu**: Cấu hình `.github/workflows/tests.yml` tự chạy khi `push` và `pull_request` vào `main`; chạy Chrome headless trên `ubuntu-latest`; chứng minh CI ĐỎ khi test sai rồi sửa lại XANH.
- **Cách làm**:
  - Tối ưu Chrome headless cho Linux CI trong `BaseTest.cs` (`--headless=new`, `--no-sandbox`, `--disable-dev-shm-usage`, `--disable-gpu`, `--incognito`, `--disable-features=PasswordLeakDetection`, tắt password manager), `scrollIntoView` + chờ `Enabled` trong `BasePage.Click`, đặt `TestSettings__TimeoutSeconds: "15"` trong `tests.yml`.
  - Xác nhận CI xanh trên `main` (Run `47063358485`, `1m19s`).
  - Tạo nhánh `fix/ci-demo-fail`, cố tình sửa `SmokeTests.cs` thành `"Swag Labs - Demo Fail"` → CI Run `47064262274` **ĐỎ** (`Failed: 1, Passed: 19`), lưu log tại `docs/evidence/ci-red-log.txt`.
  - Khôi phục `"Swag Labs"`, push → CI Run `47064746866` **XANH** (`48s`), merge PR #12 vào `main`.
- **Bằng chứng**: `.github/workflows/tests.yml`, `docs/evidence/ci-red-log.txt`, `docs/ci-red-green.md`.  
  `[CHÈN ẢNH: screenshots/ci-do.png]`  
  `[CHÈN ẢNH: screenshots/ci-xanh.png]`
- **Kết quả thật**: CI trên `main` hoạt động ổn định, lần chạy gần nhất **XANH (20/20 Passed)**.

---

## Y10 – README chuyên nghiệp, Kiểm chứng & Bảo mật
- **Mục tiêu**: Viết `README.md` có badge CI ở đầu trang, mô tả, công nghệ, cấu trúc thư mục, hướng dẫn chạy đã kiểm chứng thật, mục thẩm định AI và ảnh minh họa; rà soát không lọt secret; cập nhật GitHub repo & profile.
- **Cách làm**:
  - Viết `README.md` và `screenshots/README.md`.
  - Kiểm chứng bằng cách clone sạch repo vào thư mục tạm trống, chạy `dotnet restore`, `dotnet build --no-restore`, `dotnet test --no-build` với `TestSettings__Headless=true` → **20/20 Passed** (`1 m 2 s`).
  - Rà soát secret (`ghp_`, `Bearer `, `api_key`, `AIza`) trong mã nguồn và lịch sử Git: không phát hiện bí mật bị lộ (chỉ dùng tài khoản demo công khai của SauceDemo).
  - Cập nhật mô tả và topics cho GitHub repo qua `gh repo edit`.
- **Bằng chứng**: `README.md`, `screenshots/README.md`, GitHub repository `lephuan586-del/SOF3091_ASM1_NHOM4_SD22301`.  
  `[CHÈN ẢNH: screenshots/profile.png]`
- **Kết quả thật**: Hướng dẫn trong `README.md` chạy thành công 20/20 trên bản clone sạch; không lộ secret.
