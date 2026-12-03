# TỔNG KẾT & DANH SÁCH VIỆC TÔI CẦN LÀM

## 1. BẢNG TRẠNG THÁI Y1–Y10

| Yêu cầu | Trạng thái | Lý do / Bằng chứng |
|---|---|---|
| **Y1** | **ĐÃ XONG** | Dự án `net8.0` + NUnit `3.14.0` + Selenium `4.52.0` build/test xanh; có `SmokeTests`; Git dùng nhánh + Conventional Commits (đã ghi chú 1 commit cũ `f5065a6` trong `docs/review-y1-y6.md`). |
| **Y2** | **ĐÃ XONG** | Có đủ 2 luồng (đăng nhập + thêm giỏ/mở giỏ) trong `LoginFlowTests.cs`; 100% locator `id` / `data-test`, không XPath dài. |
| **Y3** | **ĐÃ XONG (CHỜ CHỤP ẢNH)** | 0 `Thread.Sleep`, dùng `WebDriverWait`, đã chạy 3 lần liên tiếp xanh (`docs/evidence/run1..3.txt`). Còn thiếu ảnh `screenshots/test-3-lan-xanh.png`. |
| **Y4** | **ĐÃ XONG** | `BasePage` + `LoginPage`, `InventoryPage`, `CartPage`, `CheckoutPage`; locator `private`; không gọi `By.`/`FindElement` trong `Tests/`; có `docs/pom-locator-change.md`. |
| **Y5** | **ĐÃ XONG** | `appsettings.json` + `ConfigReader` + `BaseTest`; `login-data.json` (9 ca: thường, biên, lỗi) chạy qua `[TestCaseSource]`. |
| **Y6** | **ĐÃ XONG (CHỜ CHỤP ẢNH)** | `ParallelScope.Fixtures` (4 workers), log từng test, xuất `.trx`, tự chụp ảnh khi rớt, có `docs/benchmark-parallel.md` (71.22s vs 60.29s, nhanh hơn 15.35%). Còn thiếu ảnh `screenshots/bao-cao.png`. |
| **Y7** | **ĐÃ XONG** | Đủ bộ `docs/ai-review/01..06*.md` (prompt 4 thành phần, 18 ca thô, bảng chọn lọc loại 4 ca, checklist 6 điểm, 2 lỗi AI thật) + `CheckoutPage.cs` mở rộng + `CheckoutExtendedTests.cs` (4/4 Passed). |
| **Y8** | **ĐÃ XONG (CHỜ CHỤP ẢNH)** | Có nhiều nhánh + PR thật đã merge (#8–#13) + mô phỏng & giải quyết conflict thật (`docs/git-conflict.md`). Còn thiếu ảnh `screenshots/pull-request.png`. |
| **Y9** | **ĐÃ XONG (CHỜ CHỤP ẢNH)** | `.github/workflows/tests.yml` chạy XANH trên `main` + đã demo CI ĐỎ (`47064262274`, `docs/evidence/ci-red-log.txt`) rồi sửa XANH (`47064746866`, `docs/ci-red-green.md`). Còn thiếu ảnh `screenshots/ci-do.png` và `screenshots/ci-xanh.png`. |
| **Y10** | **CẦN TÔI LÀM THỦ CÔNG** | Đã tạo `README.md` (có badge CI), kiểm chứng clone sạch chạy 20/20 Passed, rà soát không lộ secret, cập nhật description & topics qua `gh repo edit`. Còn bạn tự chỉnh **avatar, bio, ghim repo** trên web GitHub và chụp `screenshots/profile.png`. |

---

## 2. DANH SÁCH VIỆC TÔI PHẢI TỰ LÀM (THEO THỨ TỰ)

1. **Chỉnh sửa GitHub Profile (thuộc Y10)**
   - **Các bước**:
     1. Truy cập `https://github.com/lephuan586-del` → bấm **Edit profile**.
     2. Cập nhật **Avatar** rõ nét (nếu chưa có).
     3. Dán **Bio** gợi ý:  
        `Sinh viên CNTT FPT Polytechnic | QA Automation (.NET, NUnit, Selenium WebDriver, CI/CD)`
     4. Ở phần **Popular repositories**, bấm **Customize your pins** → tích chọn ghim repo **`SOF3091_ASM1_NHOM4_SD22301`** lên đầu trang.
   - **Kết quả mong đợi**: Trang cá nhân hiển thị avatar, bio chuyên nghiệp và repo `SOF3091_ASM1_NHOM4_SD22301` được ghim.

2. **Chụp đủ 6 ảnh minh họa vào thư mục `screenshots/` (thuộc Y3, Y6, Y8, Y9, Y10)**
   - Lưu đúng 6 tên file sau vào `screenshots/`:
     1. `screenshots/test-3-lan-xanh.png` (Y3): Chụp terminal chạy `dotnet test` 3 lần liên tiếp Passed (hoặc chạy `powershell -ExecutionPolicy Bypass -File scripts/run-3-times.ps1`).
     2. `screenshots/bao-cao.png` (Y6): Chạy `dotnet test --logger "trx;LogFileName=test-results.trx" --results-directory ./TestResults`, mở `TestResults/test-results.trx` bằng Visual Studio hoặc VS Code TRX Viewer và chụp lại.
     3. `screenshots/pull-request.png` (Y8): Mở `https://github.com/lephuan586-del/SOF3091_ASM1_NHOM4_SD22301/pulls?q=is%3Apr+is%3Amerged` và chụp danh sách PR đã merge.
     4. `screenshots/ci-do.png` (Y9): Mở `https://github.com/lephuan586-del/SOF3091_ASM1_NHOM4_SD22301/actions/runs/47064262274` và chụp trang CI báo đỏ (`Failed Test_TrangChu_TieuDeChinhXac`).
     5. `screenshots/ci-xanh.png` (Y9): Mở tab Actions (`https://github.com/lephuan586-del/SOF3091_ASM1_NHOM4_SD22301/actions`) và chụp lần chạy mới nhất trên `main` màu xanh.
     6. `screenshots/profile.png` (Y10): Chụp trang `https://github.com/lephuan586-del` sau khi đã hoàn thành Bước 1.

3. **Push 6 ảnh vừa chụp lên GitHub (qua nhánh + PR)**
   - **Lệnh copy-paste**:
     ```powershell
     git checkout main
     git pull origin main
     git checkout -b docs/add-screenshots
     git add screenshots/
     git commit -m "docs: bo sung 6 anh minh hoa vao thu muc screenshots"
     git push -u origin docs/add-screenshots
     gh pr create --base main --head docs/add-screenshots --title "docs: bổ sung ảnh minh họa nộp bài" --body "Thêm đủ 6 ảnh minh họa cho Y3, Y6, Y8, Y9, Y10."
     gh pr merge --merge --delete-branch
     ```

4. **Xuất báo cáo tổng hợp sang Word/PDF và chèn ảnh (Sản phẩm nộp)**
   - **Các bước**:
     1. Mở `docs/bao-cao-tong-hop.md` (hoặc copy nội dung vào `BÁO CÁO_ASM1_SOF3091_NHÓM 4.docx`).
     2. Thay 6 vị trí `[CHÈN ẢNH: ...]` bằng 6 ảnh thật trong `screenshots/`.
     3. Xuất ra file `.pdf` (hoặc `.docx`) theo quy định giảng viên.

5. **Nộp bài**
   - Nộp link repo public: `https://github.com/lephuan586-del/SOF3091_ASM1_NHOM4_SD22301` kèm file báo cáo Word/PDF.

---

## 3. DANH SÁCH BẰNG CHỨNG CÒN THIẾU
- Chỉ còn **6 file ảnh chụp màn hình** trong `screenshots/` (`test-3-lan-xanh.png`, `bao-cao.png`, `pull-request.png`, `ci-do.png`, `ci-xanh.png`, `profile.png`) do yêu cầu chụp giao diện GitHub/IDE cá nhân.
- Toàn bộ bằng chứng code, log (`run1..3.txt`, `ci-red-log.txt`), benchmark, conflict Git và thẩm định AI (`docs/ai-review/01..06*.md`) đã đầy đủ và kiểm chứng thật.

---

## 4. RỦI RO BỊ TRỪ ĐIỂM CÒN LẠI (ĐÃ KIỂM TRA)
- **Dùng `Thread.Sleep` trong `.cs`**: **AN TOÀN** (grep `Thread.Sleep` trong `src/**/*.cs` trả về 0 kết quả).
- **Thiếu POM / test chạm trực tiếp locator**: **AN TOÀN** (grep `By\.|FindElement` trong `Tests/*.cs` trả về 0 kết quả).
- **Repo clone mới không chạy được**: **AN TOÀN** (đã clone sạch vào thư mục tạm và chạy `dotnet restore` / `dotnet build` / `dotnet test` đạt 20/20 Passed).
- **Lộ mật khẩu/token/secret**: **AN TOÀN** (đã rà soát mã nguồn và git history, không có token/secret; chỉ có mật khẩu demo công khai `secret_sauce`).
- **CI đỏ trên `main`**: **AN TOÀN** (đã sửa ổn định Chrome headless và kiểm chứng CI XANH trên `main`).
- **Ảnh minh họa chưa có trong `screenshots/`**: **CẦN LÀM** (thực hiện Bước 2 và Bước 3 ở mục trên để link ảnh trong `README.md` hiển thị đầy đủ).
