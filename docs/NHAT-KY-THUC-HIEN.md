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

