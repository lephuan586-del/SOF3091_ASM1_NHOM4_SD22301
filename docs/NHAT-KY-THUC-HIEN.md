# Nhật ký thực hiện Assignment (Y1–Y10)

## Giai đoạn 0: Khảo sát ban đầu
- **Thời gian**: 2026-12-03
- **Môi trường**:
  - OS: Windows
  - .NET SDK: `10.0.402` (TargetFramework dự án: `net8.0`)
  - Google Chrome: `158.0.8127.107`
  - GitHub CLI (`gh`): `2.104.0` (đã đăng nhập tài khoản `lephuan586-del`)
  - Remote: `origin https://github.com/lephuan586-del/SOF3091_ASM1_NHOM4_SD22301.git`
- **Cấu trúc hiện có**:
  - `SauceDemo.sln`, `src/SauceDemo.Tests/SauceDemo.Tests.csproj` (NUnit 3.14.0, Selenium.WebDriver 4.52.0, Selenium.Support 4.52.0, Microsoft.Extensions.Configuration.Json 8.0.1, EnvironmentVariables 8.0.0)
  - `Base/BaseTest.cs`, `Config/ConfigReader.cs`, `Config/TestSettings.cs`, `Utils/ScreenshotHelper.cs`, `AssemblyInfo.cs`
  - `Pages/`: `BasePage.cs`, `LoginPage.cs`, `InventoryPage.cs`, `CartPage.cs`, `CheckoutPage.cs`
  - `TestData/`: `login-data.json` (9 test cases), `LoginTestCase.cs`
  - `Tests/`: `SmokeTests.cs`, `LoginTests.cs`, `LoginFlowTests.cs`, `ExplicitWaitTests.cs`, `CartCheckoutTests.cs`
  - `.github/workflows/tests.yml` (đã có từ PR #1)
  - `docs/`: `y4-pom-loi-ich.md`, `y6-bao-cao-kiem-thu.md`, `y6-so-sanh-thoi-gian.md`
  - `screenshots/README.md` (chưa có ảnh)
  - Chưa có `README.md` ở root.
- **Lệnh kiểm tra ban đầu**:
  - `dotnet build`: Thành công (0 Warning, 0 Error).
  - `dotnet test --no-build`: `Passed! - Failed: 0, Passed: 16, Skipped: 0, Total: 16, Duration: 1 m 4 s`.
  - Grep `Thread.Sleep` trong `src/`: Không tìm thấy.
  - Grep `ImplicitWait` trong `src/`: Không tìm thấy.
  - Grep `By.` / `FindElement` trong `src/SauceDemo.Tests/Tests/`: Không tìm thấy.

## Giai đoạn 1: Rà soát và vá Y1–Y6 (nhánh `fix/y1-y6-review`)
- **Rà soát Y1–Y6**: Lập bảng chi tiết tại `docs/review-y1-y6.md`.
- **Bằng chứng Y3 (chạy 3 lần liên tiếp)**:
  - Chạy với `TestSettings__Headless=true` + `--logger "trx"`:
    - Lần 1 (`docs/evidence/run1.txt`): `Passed: 16, Failed: 0, Duration: 58 s`
    - Lần 2 (`docs/evidence/run2.txt`): `Passed: 16, Failed: 0, Duration: 54 s`
    - Lần 3 (`docs/evidence/run3.txt`): `Passed: 16, Failed: 0, Duration: 53 s`
- **Bằng chứng Y4 (đổi locator 1 chỗ)**:
  - Sửa thử `_loginButton` trong `LoginPage.cs` sang `By.CssSelector("[data-test='login-button']")`, chạy `dotnet test --filter "FullyQualifiedName~LoginFlowTests"` -> `Passed: 2, Failed: 0, Duration: 7 s`, sau đó hoàn tác. Lưu tại `docs/pom-locator-change.md`.
- **Bằng chứng Y6 (benchmark tuần tự vs song song)**:
  - Tuần tự (`NumberOfTestWorkers=1`): 78.81s, 67.49s, 67.35s (TB: **71.22s**)
  - Song song (`NumberOfTestWorkers=4`): 61.02s, 58.94s, 60.90s (TB: **60.29s**)
  - Cải thiện: **15.35%**. Lưu tại `docs/benchmark-parallel.md`.

## Giai đoạn 2: Y7 – Khai thác AI có kiểm soát (nhánh `feature/ai-review-checkout`)
- **Tạo bộ tài liệu `docs/ai-review/`**:
  - `01-prompt-testcases.md`: Prompt 4 thành phần cho luồng Giỏ hàng & Thanh toán.
  - `02-ai-raw-testcases.md`: Lưu nguyên văn 18 test case do AI sinh ra.
  - `03-selection-table.md`: Bảng chọn lọc GIỮ (9) / SỬA (5) / BỎ (4 ca: `TC_CHECKOUT_04`, `TC_CHECKOUT_07`, `TC_CHECKOUT_10`, `TC_CHECKOUT_12`) đối chiếu DOM thật.
  - `04-ai-raw-pageobject.md`: Đầu ra thô `CheckoutPage` và `CheckoutExtendedTests` từ AI.
  - `05-checklist-6-diem.md`: Thẩm định 6 điểm phát hiện lỗi biên dịch (`SeleniumExtras.WaitHelpers`), thiếu kế thừa `BasePage`/`BaseTest`, hard-code URL.
  - `06-ai-wrong-answer.md`: Ghi nhận 2 lỗi thật của AI (dùng `SeleniumExtras.WaitHelpers` + comment `_driver`; và `TC_CHECKOUT_12` suy đoán sai hành vi SauceDemo khi giỏ hàng trống).
- **Áp dụng vào `src/`**:
  - Mở rộng `src/SauceDemo.Tests/Pages/CheckoutPage.cs` với các locator `data-test` thật (`error`, `subtotal-label`, `tax-label`, `total-label`, `cancel`, `back-to-products`).
  - Cải tiến `BasePage.Type` dùng `Ctrl+A` + `Backspace` để xử lý đúng input React khi truyền chuỗi rỗng.
  - Thêm `src/SauceDemo.Tests/Tests/CheckoutExtendedTests.cs` (4 test cases: 3 ca thiếu thông tin + 1 ca kiểm tra Item total `$29.99`, Tax `$2.40`, Total `$32.39` và Back Home).
  - `dotnet test --filter "FullyQualifiedName~CheckoutExtendedTests"`: `Passed: 4, Failed: 0, Duration: 18 s`.
  - `dotnet test --no-build` toàn bộ: `Passed: 20, Failed: 0, Duration: 1 m 7 s`. Đã merge qua PR #9.

## Giai đoạn 3: Y8 – Git nhánh, Pull Request và mô phỏng Conflict (nhánh `feature/y8-git-conflict`)
- Tạo 2 nhánh `demo/conflict-a` và `demo/conflict-b` cùng sửa dòng 2 của `screenshots/README.md`.
- Merge vào `feature/y8-git-conflict` gây xung đột thật (`CONFLICT (content): Merge conflict in screenshots/README.md`).
- Giải quyết xung đột thủ công, ghi đầy đủ marker và lệnh xử lý tại `docs/git-conflict.md`. Đã merge qua PR #10.

## Giai đoạn 4: Y9 – CI/CD GitHub Actions (`feature/ci-workflow` & `fix/ci-demo-fail`)
- Sửa lỗi CI trên Linux (`ubuntu-latest`): thêm tùy chọn Chrome headless (`--disable-gpu`, `--incognito`, `--disable-features=PasswordLeakDetection`, tắt password manager), `scrollIntoView` + chờ `Enabled` trong `BasePage.Click`, chuẩn hóa tên file screenshot bằng Regex trong `ScreenshotHelper.cs`, đặt `TestSettings__TimeoutSeconds: "15"` trong `.github/workflows/tests.yml`.
- PR #11 merge vào `main` -> CI run `47063358485` **XANH** (`1m19s`).
- Demo CI đỏ -> xanh trên nhánh `fix/ci-demo-fail`:
  - Cố tình làm sai `SmokeTests.cs` -> CI run `47064262274` **ĐỎ** (`Failed: 1, Passed: 19`), lưu log tại `docs/evidence/ci-red-log.txt`.
  - Sửa lại `SmokeTests.cs` đúng `"Swag Labs"`, ghi báo cáo `docs/ci-red-green.md`. Đã merge qua PR #12.

## Giai đoạn 5 & 6: Y10 – README, Kiểm chứng, Báo cáo tổng hợp (nhánh `docs/y10-readme-and-report`)
- Cập nhật mô tả và topics repo bằng `gh repo edit`.
- Viết `README.md` (kèm badge CI ở đầu trang) và `screenshots/README.md`.
- Kiểm chứng hướng dẫn README bằng cách `git clone` sạch vào thư mục tạm trống: `dotnet restore` (1.65s), `dotnet build --no-restore` (0 Warning, 0 Error, 6.49s), `dotnet test --no-build` (`Passed: 20, Failed: 0, Duration: 1 m 2 s`).
- Rà soát bí mật (`ghp_`, `Bearer `, `api_key`, `AIza`) trong code và git history: sạch, không lộ secret.
- Soạn báo cáo tổng hợp `docs/bao-cao-tong-hop.md` và danh sách việc cần làm `docs/VIEC-TOI-CAN-LAM.md`.





