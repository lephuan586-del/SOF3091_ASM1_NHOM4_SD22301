# Minh chứng CI/CD GitHub Actions: Đỏ -> Xanh (Y9)

## 1. Xác nhận CI xanh ban đầu trên `main`
- Run ID: `47063358485` (sau khi merge PR #11 tối ưu Chrome headless và chuẩn hóa tên file screenshot)
- Kết quả: **Success** (`test in 1m19s`, 20/20 Passed).

## 2. Cố tình làm 1 test SAI để CI ĐỎ
- Nhánh thực hiện: `fix/ci-demo-fail`
- Commit lỗi (`d048b15`): sửa `SmokeTests.cs:15` từ `"Swag Labs"` thành `"Swag Labs - Demo Fail"`.
- Run ID thất bại: `47064262274`
- Log lỗi trích từ `docs/evidence/ci-red-log.txt`:
```text
  Failed Test_TrangChu_TieuDeChinhXac [1 s]
  Error Message:
     Expected string length 21 but was 9. Strings differ at index 9.
  Expected: "Swag Labs - Demo Fail"
  But was:  "Swag Labs"
  --------------------^
...
Failed!  - Failed:     1, Passed:    19, Skipped:     0, Total:    20, Duration: 39 s - SauceDemo.Tests.dll (net8.0)
##[error]Process completed with exit code 1.
```
- **Nguyên nhân**: Giá trị kỳ vọng (`Expected`) bị sửa sai thành `"Swag Labs - Demo Fail"` trong khi tiêu đề thực tế của `https://www.saucedemo.com/` là `"Swag Labs"`.

## 3. Sửa lại cho XANH và merge về `main`
- **Cách sửa**: Khôi phục `Assert.That(Driver.Title, Is.EqualTo("Swag Labs"));` trong `src/SauceDemo.Tests/Tests/SmokeTests.cs:15`.
- Push lên nhánh `fix/ci-demo-fail`, mở PR và merge vào `main` -> workflow `Run Selenium Tests` trên `main` chạy lại **XANH** (20/20 Passed).
