# So sánh hiệu năng chạy tuần tự vs song song (Y6)

## 1. Cấu hình đo thực tế
- **Lệnh chạy tuần tự**: `dotnet test --no-build -- NUnit.NumberOfTestWorkers=1`
- **Lệnh chạy song song**: `dotnet test --no-build -- NUnit.NumberOfTestWorkers=4` (khớp `[assembly: Parallelizable(ParallelScope.Fixtures)]` và `[assembly: LevelOfParallelism(4)]` trong `src/SauceDemo.Tests/AssemblyInfo.cs`)
- **Chế độ trình duyệt**: `TestSettings__Headless=true` (Chrome `158.0.8127.107`)
- **Số lượng test case**: 16 test cases thuộc 5 fixtures (`SmokeTests`, `LoginTests`, `LoginFlowTests`, `ExplicitWaitTests`, `CartCheckoutTests`)

## 2. Bảng kết quả đo thực tế (3 lần mỗi chế độ)

| Chế độ thực thi | Lần 1 (s) | Lần 2 (s) | Lần 3 (s) | Trung bình (s) | Trạng thái |
|---|---:|---:|---:|---:|---|
| **Tuần tự (`NumberOfTestWorkers=1`)** | 78.81 | 67.49 | 67.35 | **71.22** | 16/16 Passed |
| **Song song (`NumberOfTestWorkers=4`)** | 61.02 | 58.94 | 60.90 | **60.29** | 16/16 Passed |

## 3. Nhận xét
- Chạy song song theo fixture (`ParallelScope.Fixtures`, 4 workers) giúp giảm thời gian trung bình từ **71.22 giây** xuống **60.29 giây** (nhanh hơn **15.35%** ở chế độ headless).
- Ghi chú: `LoginTests` chiếm 9/16 test cases trong cùng 1 fixture nên thời gian song song bị giới hạn bởi fixture dài nhất (`LoginTests`). Mỗi fixture khởi tạo `IWebDriver` riêng trong `BaseTest.SetUp()` (không dùng `static`), đảm bảo chạy song song an toàn không xung đột phiên trình duyệt.
