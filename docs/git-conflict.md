# Mô phỏng và giải quyết xung đột Git (Conflict - Y8)

## 1. Kịch bản mô phỏng
Tạo 2 nhánh `demo/conflict-a` và `demo/conflict-b` từ `main`, cùng sửa **dòng 2** của file `screenshots/README.md`:
- `demo/conflict-a` (`d8f00ee`): `Thu muc nay luu anh minh hoa tu dong hoa (nhanh A: test-3-lan-xanh, bao-cao).`
- `demo/conflict-b` (`fa19936`): `Thu muc nay luu anh minh hoa CI/CD va Git (nhanh B: ci-xanh, ci-do, pull-request, profile).`

## 2. Lệnh đã chạy và xung đột thật
```powershell
git checkout -b feature/y8-git-conflict main
git merge --no-ff demo/conflict-a -m "chore: merge demo/conflict-a vao feature/y8-git-conflict"
git merge demo/conflict-b
```
Kết quả Git báo xung đột:
```text
Auto-merging screenshots/README.md
CONFLICT (content): Merge conflict in screenshots/README.md
Automatic merge failed; fix conflicts and then commit the result.
```

Nội dung đánh dấu xung đột thực tế trong `screenshots/README.md`:
```text
# Thu muc luu screenshots
<<<<<<< HEAD
Thu muc nay luu anh minh hoa tu dong hoa (nhanh A: test-3-lan-xanh, bao-cao).
=======
Thu muc nay luu anh minh hoa CI/CD va Git (nhanh B: ci-xanh, ci-do, pull-request, profile).
>>>>>>> demo/conflict-b
```

## 3. Cách giải quyết
1. Mở `screenshots/README.md`, xóa các dòng marker `<<<<<<< HEAD`, `=======`, `>>>>>>> demo/conflict-b`.
2. Gộp nội dung cả hai nhánh thành một mô tả đầy đủ:
   `Thu muc nay luu anh minh hoa cho toan bo Assignment (test-3-lan-xanh, bao-cao, ci-xanh, ci-do, pull-request, profile).`
3. Đánh dấu đã giải quyết và hoàn tất commit merge:
```powershell
git add screenshots/README.md
git commit -m "fix: giai quyet xung dot merge tren screenshots/README.md"
```
4. Dọn nhánh tạm `demo/conflict-a`, `demo/conflict-b` và mở Pull Request hợp nhất `feature/y8-git-conflict` vào `main`.
