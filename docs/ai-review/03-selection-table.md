# Bảng chọn lọc Test Case AI sinh ra: GIỮ / BỎ / SỬA (Y7)

> Mọi nhận định đều được đối chiếu trực tiếp với hành vi và DOM thật của `https://www.saucedemo.com/`.

| ID | Tên ca | Quyết định | Lý do | Cách sửa |
|---|---|---|---|---|
| **TC_CART_01** | Thêm sản phẩm vào giỏ hàng từ trang Inventory | **GIỮ** | Đúng hành vi thật trên SauceDemo (nút đổi thành `Remove`, badge hiện `1`). | Dùng `Sauce Labs Backpack` làm sản phẩm chuẩn, gộp vào luồng kiểm thử giỏ hàng. |
| **TC_CART_02** | Thêm nhiều sản phẩm vào giỏ hàng | **SỬA** | Ý tưởng đúng nhưng chưa chỉ rõ tên sản phẩm cụ thể để assert. | Chỉ định rõ 2 sản phẩm cụ thể (`Sauce Labs Backpack` + `Sauce Labs Bike Light`) và kiểm tra badge `2`. |
| **TC_CART_03** | Xóa sản phẩm khỏi giỏ hàng từ trang Inventory | **GIỮ** | Đúng nghiệp vụ thật, kiểm tra được nút quay lại `Add to cart` và badge biến mất. | Giữ nguyên, thêm kiểm tra badge không còn hiển thị khi giỏ trống. |
| **TC_CART_04** | Xem danh sách sản phẩm trong trang Giỏ hàng | **GIỮ** | Đã có phần cơ bản trong `LoginFlowTests`, cần giữ cho bộ regression. | Xác nhận đúng tên sản phẩm `Sauce Labs Backpack` tại `/cart.html`. |
| **TC_CART_05** | Xóa sản phẩm trực tiếp từ trang Giỏ hàng | **GIỮ** | Luồng quan trọng trên `/cart.html` với nút `[data-test='remove-sauce-labs-backpack']`. | Tự động hóa trực tiếp trên `CartPage`. |
| **TC_CART_06** | Quay lại mua sắm tiếp (Continue Shopping) từ giỏ hàng | **GIỮ** | Kiểm tra điều hướng `[data-test='continue-shopping']` về `/inventory.html`. | Giữ nguyên và kiểm tra badge vẫn giữ số lượng. |
| **TC_CHECKOUT_01** | Tiến hành thanh toán thành công (Happy Path) | **GIỮ** | Đã triển khai trong `CartCheckoutTests.Test_MuaHang_HoanTatDonHang`. | Giữ nguyên. |
| **TC_CHECKOUT_02** | Hủy thanh toán tại bước nhập thông tin | **SỬA** | Đúng luồng nhưng thiếu locator `[data-test='cancel']`. | Bổ sung bước kiểm tra URL quay về `/cart.html`. |
| **TC_CHECKOUT_03** | Bỏ trống toàn bộ thông tin giao hàng | **GIỮ** | Đúng hành vi thật: SauceDemo trả về `"Error: First Name is required"`. | Assert chính xác chuỗi `"Error: First Name is required"`. |
| **TC_CHECKOUT_04** | Bỏ trống First Name | **BỎ** | **Trùng lặp** hoàn toàn với `TC_CHECKOUT_03` trên SauceDemo (cùng thông báo lỗi `"Error: First Name is required"` vì validate tuần tự từ First Name). | Bỏ ca này, giữ `TC_CHECKOUT_03` đại diện cho lỗi thiếu First Name. |
| **TC_CHECKOUT_05** | Bỏ trống Last Name | **SỬA** | AI viết chung chung "yêu cầu nhập Last Name", thiếu chuỗi lỗi chính xác. | Sửa kết quả mong đợi thành `"Error: Last Name is required"`. |
| **TC_CHECKOUT_06** | Bỏ trống Postal Code (Mã bưu điện) | **SỬA** | AI viết chung chung, thiếu chuỗi lỗi chính xác. | Sửa kết quả mong đợi thành `"Error: Postal Code is required"`. |
| **TC_CHECKOUT_07** | Nhập ký tự đặc biệt hoặc khoảng trắng ở các trường thông tin | **BỎ** | **Kết quả mong đợi mơ hồ / sai thực tế**: AI ghi "Tùy thuộc vào validation...". Trên SauceDemo, không có validation định dạng ký tự đặc biệt/khoảng trắng — nhập `"   "` vẫn cho qua bước 2. | Bỏ khỏi bộ automation vì không có spec kiểm soát XSS/SQLi phía client trên trang demo này. |
| **TC_CHECKOUT_08** | Kiểm tra tính toán tổng tiền đơn hàng (Item total, Tax, Total) | **SỬA** | AI chưa nêu rõ công thức thuế thật của SauceDemo (8%). | Sửa kết quả mong đợi cụ thể với `Sauce Labs Backpack`: `Item total: $29.99`, `Tax: $2.40` (8%), `Total: $32.39`. |
| **TC_CHECKOUT_09** | Hủy thanh toán tại bước xem lại đơn hàng (Overview) | **GIỮ** | Đúng hành vi thật: bấm `Cancel` ở `/checkout-step-two.html` quay về `/inventory.html`. | Giữ nguyên. |
| **TC_CHECKOUT_10** | Kiểm tra hiển thị thông tin thanh toán và vận chuyển ở trang Overview | **BỎ** | **Giá trị kiểm thử thấp / dữ liệu tĩnh giả lập**: Chỉ là text tĩnh (`SauceCard #31337`, `Free Pony Express Delivery!`), không ảnh hưởng luồng nghiệp vụ chính và dễ gây thừa test. | Bỏ khỏi bộ test tự động. |
| **TC_CHECKOUT_11** | Hoàn tất đơn hàng và quay về trang chủ (Back Home) | **GIỮ** | Đúng hành vi thật với nút `[data-test='back-to-products']`, quay về `/inventory.html` và xóa badge giỏ hàng. | Giữ nguyên. |
| **TC_CHECKOUT_12** | Cố gắng truy cập trực tiếp URL thanh toán khi giỏ hàng trống | **BỎ** | **Sai nghiệp vụ so với hành vi thật trên SauceDemo**: AI suy đoán hệ thống sẽ "ngăn chặn truy cập trái phép và điều hướng về Giỏ hàng/Inventory kèm cảnh báo". Thực tế trên `saucedemo.com`, nếu đã đăng nhập và giỏ trống, truy cập `/checkout-step-one.html` vẫn mở được bình thường (không chuyển hướng, không báo lỗi). | Bỏ vì Assert theo mô tả của AI sẽ fail sai sự thật. |

## Tổng kết chọn lọc
- **Tổng số ca AI sinh**: 18
- **GIỮ**: 9 ca | **SỬA**: 5 ca | **BỎ**: 4 ca (`TC_CHECKOUT_04`, `TC_CHECKOUT_07`, `TC_CHECKOUT_10`, `TC_CHECKOUT_12` — đạt yêu cầu ≥ 3 ca BỎ).
