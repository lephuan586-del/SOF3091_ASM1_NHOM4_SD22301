# Ghi nhận lỗi thực tế từ AI (Bắt buộc - Y7)

Tài liệu này ghi lại **2 lỗi thật** xuất hiện trực tiếp trong đầu ra thô của AI ở phiên làm việc này (không chỉnh sửa, không bịa đặt).

---

## Trường hợp 1: AI dùng thư viện không tồn tại (`SeleniumExtras.WaitHelpers`) & bỏ qua bước tiền điều kiện (Lỗi biên dịch + Runtime)

### 1. Prompt đã dùng
> *"Bạn là lập trình viên C# Selenium WebDriver + NUnit. Hãy viết một Page Object `CheckoutPage` và 2 test method cho trang https://www.saucedemo.com/ thực hiện các yêu cầu sau: (1) Mở trang thanh toán bước 1 (`/checkout-step-one.html`), kiểm tra thông báo lỗi chính xác từng ký tự khi để trống First Name, Last Name, hoặc Postal Code. (2) Điền thông tin hợp lệ và chuyển sang bước 2 (`/checkout-step-two.html`), kiểm tra tổng tiền hàng, tiền thuế và tổng thanh toán cho Sauce Labs Backpack. (3) Nhấn Finish và xác nhận thông báo hoàn tất đơn hàng."* (Không cung cấp DOM và mã nguồn repo).

### 2. Đầu ra sai nguyên văn (trích từ `04-ai-raw-pageobject.md`)
```csharp
using SeleniumExtras.WaitHelpers;
// ...
_wait.Until(ExpectedConditions.ElementIsVisible(FirstNameInput)).SendKeys(firstName);
// ...
[SetUp]
public void SetUp()
{
    // _driver = new ChromeDriver();
}
// ...
_checkoutPage = new CheckoutPage(_driver);
_checkoutPage.NavigateToStepOne();
```

### 3. Vì sao sai?
1. **Lỗi biên dịch (CS0246)**: `SeleniumExtras.WaitHelpers` là gói cũ (đã ngừng bảo trì từ Selenium 3/4), không có trong `SauceDemo.Tests.csproj` (dự án dùng `Selenium.WebDriver 4.52.0` + `Selenium.Support 4.52.0`).
2. **Lỗi Runtime (`NullReferenceException`)**: Trong `SetUp()`, AI comment dòng khởi tạo `_driver = new ChromeDriver();`, khiến `_driver` bị `null` khi test chạy.
3. **Sai luồng nghiệp vụ**: Test nhảy thẳng vào `/checkout-step-one.html` mà chưa đăng nhập (`standard_user`) và chưa thêm `Sauce Labs Backpack` vào giỏ hàng — thực tế SauceDemo sẽ chặn về trang Login với lỗi `Epic sadface: You can only access '/checkout-step-one.html' when you are logged in.`

### 4. Cách phát hiện
- Đối chiếu với `src/SauceDemo.Tests/SauceDemo.Tests.csproj`: không có `<PackageReference Include="DotNetSeleniumExtras.WaitHelpers" />`.
- Đối chiếu chuẩn framework (`BasePage.cs`, `BaseTest.cs`): dự án dùng `WebDriverWait` thuần qua `BasePage.WaitVisible(By)` và khởi tạo driver trong `BaseTest.SetUp()`.

### 5. Bản sửa đúng
- Xem bản đã sửa chuẩn hóa theo framework tại `src/SauceDemo.Tests/Pages/CheckoutPage.cs` và `src/SauceDemo.Tests/Tests/CheckoutExtendedTests.cs` (kế thừa `BasePage` và `BaseTest`, đăng nhập qua `LoginPage`, thêm sản phẩm qua `InventoryPage`, mở giỏ qua `CartPage` rồi mới vào `CheckoutPage`).

---

## Trường hợp 2: AI suy đoán sai nghiệp vụ SauceDemo khi giỏ hàng trống (`TC_CHECKOUT_12`)

### 1. Prompt đã dùng
Prompt sinh 18 test case Giỏ hàng & Thanh toán tại `01-prompt-testcases.md`.

### 2. Đầu ra sai nguyên văn (trích từ `02-ai-raw-testcases.md`, dòng `TC_CHECKOUT_12`)
> `| TC_CHECKOUT_12 | Cố gắng truy cập trực tiếp URL thanh toán khi giỏ hàng trống | Lỗi | Đã đăng nhập nhưng giỏ hàng trống (/cart.html trống) | 1. Nhập trực tiếp URL /checkout-step-one.html hoặc /checkout-step-two.html trên thanh địa chỉ. | - Hệ thống ngăn chặn truy cập trái phép, điều hướng về trang Giỏ hàng hoặc trang Inventory kèm cảnh báo. |`

### 3. Vì sao sai?
- AI suy đoán theo hành vi phổ biến của các website TMĐT thực tế rằng hệ thống sẽ chặn thanh toán khi giỏ hàng trống.
- **Hành vi thật của `https://www.saucedemo.com/`**: Khi đã đăng nhập (`standard_user`) và giỏ hàng trống, người dùng bấm Checkout hoặc truy cập trực tiếp `/checkout-step-one.html` vẫn mở được trang nhập thông tin bình thường, thậm chí điền thông tin để sang `/checkout-step-two.html` (hiển thị `Item total: $0`, `Tax: $0.00`, `Total: $0.00`) mà **không hề** chuyển hướng về Giỏ hàng hay hiển thị cảnh báo.

### 4. Cách phát hiện
- Mở trình duyệt thật trên `https://www.saucedemo.com/` để kiểm chứng luồng thực tế.
- Loại bỏ `TC_CHECKOUT_12` trong bảng chọn lọc `03-selection-table.md` để tránh viết test case Assert sai sự thật.
