[![Run Selenium Tests](https://github.com/lephuan586-del/SOF3091_ASM1_NHOM4_SD22301/actions/workflows/tests.yml/badge.svg)](https://github.com/lephuan586-del/SOF3091_ASM1_NHOM4_SD22301/actions/workflows/tests.yml)

# SauceDemo Automation Testing Framework (.NET 8 + NUnit + Selenium)

Dự án Assignment môn **Kiểm thử nâng cao cùng AI (.NET)** (SOF3091 – Nhóm 4 – SD22301 – FPT Polytechnic), xây dựng framework kiểm thử tự động cho website thương mại điện tử mẫu [Swag Labs (SauceDemo)](https://www.saucedemo.com/).

---

## 1. Công nghệ sử dụng
- **Ngôn ngữ & Runtime**: C# / .NET 8 (`net8.0`)
- **Test Framework**: NUnit `3.14.0`, NUnit3TestAdapter `4.5.0`
- **Browser Automation**: Selenium WebDriver `4.52.0`, Selenium.Support `4.52.0` (Selenium Manager tự quản lý ChromeDriver)
- **Cấu hình**: `Microsoft.Extensions.Configuration.Json` `8.0.1` & `EnvironmentVariables` `8.0.0`
- **CI/CD**: GitHub Actions (`ubuntu-latest`, Chrome headless)

## 2. Tính năng nổi bật
- **Page Object Model (POM)**: Tách biệt `BasePage` (chờ tường minh `WebDriverWait`, không `Thread.Sleep`) và các Page riêng (`LoginPage`, `InventoryPage`, `CartPage`, `CheckoutPage`). Toàn bộ locator là `private`.
- **Data-Driven Testing**: Tách dữ liệu kiểm thử ra `TestData/login-data.json` (9 ca: thường, biên, lỗi) chạy qua `[TestCaseSource]`.
- **Chạy song song & Báo cáo**: `[Parallelizable(ParallelScope.Fixtures)]` với `LevelOfParallelism(4)`, log tiến trình từng test, xuất báo cáo `.trx` và tự động chụp ảnh màn hình khi test lỗi.
- **CI/CD GitHub Actions**: Tự động build & test trên mọi `push` và `pull_request` vào `main`, upload artifact `.trx` và ảnh lỗi.
- **Khai thác AI có kiểm soát (Y7)**: Lưu đầy đủ prompt, đầu ra thô, bảng chọn lọc GIỮ/BỎ/SỬA, checklist thẩm định 6 điểm và ghi nhận lỗi AI thật tại [`docs/ai-review/`](docs/ai-review/).

## 3. Cấu trúc thư mục
```text
SOF3091_ASM1_NHOM4_SD22301/
├── .github/
│   └── workflows/
│       └── tests.yml               # GitHub Actions CI/CD workflow
├── docs/
│   ├── ai-review/                  # Hồ sơ thẩm định AI (Y7)
│   ├── evidence/                   # Log chạy 3 lần (Y3) & log CI đỏ (Y9)
│   ├── NHAT-KY-THUC-HIEN.md        # Nhật ký thực hiện chi tiết
│   ├── review-y1-y6.md             # Bảng rà soát Y1–Y6
│   ├── pom-locator-change.md       # Chứng minh đổi locator 1 chỗ (Y4)
│   ├── benchmark-parallel.md       # So sánh tuần tự vs song song (Y6)
│   ├── git-conflict.md             # Mô phỏng & xử lý conflict (Y8)
│   ├── ci-red-green.md             # Minh chứng CI đỏ -> xanh (Y9)
│   └── bao-cao-tong-hop.md         # Báo cáo tổng hợp 10 yêu cầu
├── screenshots/                    # Ảnh minh họa nộp bài
├── scripts/                        # Script chạy 3 lần & benchmark
├── src/
│   └── SauceDemo.Tests/
│       ├── Base/BaseTest.cs        # Khởi tạo/đóng driver, chụp ảnh khi fail
│       ├── Config/                 # ConfigReader & TestSettings
│       ├── Pages/                  # BasePage, LoginPage, InventoryPage, CartPage, CheckoutPage
│       ├── TestData/               # login-data.json & LoginTestCase.cs
│       ├── Tests/                  # SmokeTests, LoginTests, LoginFlowTests, ExplicitWaitTests, CartCheckoutTests, CheckoutExtendedTests
│       ├── Utils/ScreenshotHelper.cs
│       ├── appsettings.json
│       ├── AssemblyInfo.cs
│       └── SauceDemo.Tests.csproj
├── SauceDemo.sln
└── README.md
```

## 4. Yêu cầu môi trường
- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) trở lên
- Google Chrome phiên bản mới nhất

## 5. Hướng dẫn cài đặt và chạy kiểm thử

### 5.1. Clone & Build
```bash
git clone https://github.com/lephuan586-del/SOF3091_ASM1_NHOM4_SD22301.git
cd SOF3091_ASM1_NHOM4_SD22301
dotnet restore SauceDemo.sln
dotnet build SauceDemo.sln --no-restore
```

### 5.2. Chạy toàn bộ test (20 test cases)
```bash
# Chạy mặc định (theo appsettings.json: Headless = false)
dotnet test SauceDemo.sln --no-build

# Chạy chế độ Headless trên PowerShell
$env:TestSettings__Headless="true"
dotnet test SauceDemo.sln --no-build
```

### 5.3. Chạy lọc theo lớp test & xuất báo cáo `.trx`
```powershell
# Chạy riêng bộ Checkout mở rộng
dotnet test SauceDemo.sln --no-build --filter "FullyQualifiedName~CheckoutExtendedTests"

# Chạy song song (4 workers) hoặc tuần tự (1 worker)
dotnet test SauceDemo.sln --no-build -- NUnit.NumberOfTestWorkers=4
dotnet test SauceDemo.sln --no-build -- NUnit.NumberOfTestWorkers=1

# Xuất báo cáo .trx vào thư mục TestResults/
dotnet test SauceDemo.sln --no-build --logger "trx;LogFileName=test-results.trx" --results-directory ./TestResults
```

## 6. Thẩm định AI có kiểm soát (Y7)
Toàn bộ quá trình dùng AI sinh test case và Page Object, đối chiếu DOM thật và bắt lỗi AI được lưu tại:
- [01-prompt-testcases.md](docs/ai-review/01-prompt-testcases.md)
- [02-ai-raw-testcases.md](docs/ai-review/02-ai-raw-testcases.md)
- [03-selection-table.md](docs/ai-review/03-selection-table.md)
- [04-ai-raw-pageobject.md](docs/ai-review/04-ai-raw-pageobject.md)
- [05-checklist-6-diem.md](docs/ai-review/05-checklist-6-diem.md)
- [06-ai-wrong-answer.md](docs/ai-review/06-ai-wrong-answer.md)

## 7. Ảnh minh họa
Các ảnh minh họa được lưu trong thư mục [`screenshots/`](screenshots/README.md):

| Hạng mục | Tệp ảnh |
|---|---|
| Chạy test 3 lần liên tiếp xanh (Y3) | ![Test 3 lần xanh](screenshots/test-3-lan-xanh.png) |
| Báo cáo kiểm thử `.trx` (Y6) | ![Báo cáo kiểm thử](screenshots/bao-cao.png) |
| Trang Pull Request đã merge (Y8) | ![Pull Request](screenshots/pull-request.png) |
| GitHub Actions CI Đỏ (Y9) | ![CI Đỏ](screenshots/ci-do.png) |
| GitHub Actions CI Xanh (Y9) | ![CI Xanh](screenshots/ci-xanh.png) |
| GitHub Profile (Y10) | ![GitHub Profile](screenshots/profile.png) |

## 8. Tác giả
- **Nhóm 4 – Lớp SD22301** — Cao đẳng FPT Polytechnic
- Môn học: **SOF3091 – Kiểm thử nâng cao cùng AI (.NET)**
