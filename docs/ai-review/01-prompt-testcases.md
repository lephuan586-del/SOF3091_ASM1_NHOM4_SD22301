# Prompt sinh bộ Test Case cho tính năng Giỏ hàng & Thanh toán (Y7)

## Cấu trúc Prompt 4 thành phần

- **Vai trò (Role)**: Bạn là kỹ sư QA Automation senior chuyên kiểm thử web thương mại điện tử bằng Selenium WebDriver + NUnit (.NET 8).
- **Bối cảnh (Context)**: Hệ thống đang kiểm thử là website demo `https://www.saucedemo.com/` (tài khoản `standard_user` / `secret_sauce`). Người dùng đã đăng nhập, có thể thêm/xóa sản phẩm từ trang Inventory, vào trang Giỏ hàng (`/cart.html`), sau đó chuyển sang quy trình Thanh toán gồm Bước 1: Nhập thông tin giao hàng (`/checkout-step-one.html`), Bước 2: Xem lại đơn hàng (`/checkout-step-two.html`) và Hoàn tất (`/checkout-complete.html`).
- **Nhiệm vụ (Task)**: Hãy thiết kế bộ **18 test case** bao phủ đầy đủ các luồng Giỏ hàng và Thanh toán: luồng chuẩn (happy path), kiểm tra dữ liệu rỗng/biên trên form thanh toán, xóa sản phẩm khỏi giỏ, quay lại mua tiếp, hủy thanh toán, kiểm tra tính tổng tiền (Item total, Tax, Total), và các tình huống ngoại lệ thường gặp ở website bán hàng.
- **Định dạng đầu ra & Ràng buộc (Output Format & Constraints)**:
  - Trả về bảng Markdown gồm các cột: `ID | Tên ca | Phân loại (Thường/Biên/Lỗi) | Điều kiện tiên quyết | Các bước thực hiện | Kết quả mong đợi`.
  - Mỗi test case phải ngắn gọn, rõ ràng, có thể đánh giá khả năng tự động hóa.
  - Không bịa thông tin nhạy cảm; chỉ dùng tài khoản demo công khai của saucedemo.
