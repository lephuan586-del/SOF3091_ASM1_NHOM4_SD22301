# Chứng minh thay đổi locator chỉ sửa ở 1 chỗ (POM - Y4)

## 1. Mục tiêu
Chứng minh tính bảo trì của Page Object Model (POM): khi locator của một phần tử thay đổi trên giao diện, chỉ cần sửa **duy nhất 1 dòng** trong lớp Page tương ứng, không phải sửa bất kỳ file nào trong `Tests/`.

## 2. Thử nghiệm thực tế
- **File chỉnh sửa duy nhất**: `src/SauceDemo.Tests/Pages/LoginPage.cs` (dòng 10)
- **Thay đổi**: Đổi `_loginButton` từ `By.Id("login-button")` sang `By.CssSelector("[data-test='login-button']")`.
- **Diff thực tế**:
```diff
--- a/src/SauceDemo.Tests/Pages/LoginPage.cs
+++ b/src/SauceDemo.Tests/Pages/LoginPage.cs
@@ -7,7 +7,7 @@ namespace SauceDemo.Tests.Pages
     {
         private readonly By _usernameInput = By.Id("user-name");
         private readonly By _passwordInput = By.Id("password");
-        private readonly By _loginButton = By.Id("login-button");
+        private readonly By _loginButton = By.CssSelector("[data-test='login-button']");
         private readonly By _errorMessage = By.CssSelector("[data-test='error']");
```
- **Lệnh kiểm chứng**:
```powershell
$env:TestSettings__Headless="true"
dotnet test --filter "FullyQualifiedName~LoginFlowTests"
```
- **Kết quả**: `Passed! - Failed: 0, Passed: 2, Skipped: 0, Total: 2, Duration: 7 s`
- **Hoàn tác**: Đã chạy `git checkout -- src/SauceDemo.Tests/Pages/LoginPage.cs` để giữ nguyên trạng thái gốc sau khi kiểm chứng.
