# Bài N3: Commit đúng phạm vi

## Bảng quyết định từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
| --- | --- | --- | --- |
| `src/tasks.js` | Giữ | Đổi tên trường `due` thành `dueDate` trong danh sách việc, đúng yêu cầu được giao. | `git add src/tasks.js` và `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/filters.js` | Giữ | Cập nhật `t.due` thành `t.dueDate` trong hàm `overdue` để đồng bộ với `src/tasks.js`, đúng yêu cầu được giao. | `git add src/filters.js` và `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `package.json` | Bỏ | Agent tự ý thêm `"version": "1.0.1"`, nằm ngoài phạm vi yêu cầu. | `git restore package.json` |
| `src/app.js` | Bỏ | Agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');`, nằm ngoài phạm vi yêu cầu. | `git restore src/app.js` |
| `src/tasks.backup.js` | Bỏ | Tệp sao lưu thừa do agent tự tạo (chưa theo dõi trong git), không thuộc yêu cầu. | `rm src/tasks.backup.js` (hoặc `Remove-Item src/tasks.backup.js`) |
| `data/tasks.json` | Giữ nguyên (ngoài git) | Dữ liệu thật của nhóm nằm trong thư mục `data/` đã được `.gitignore` bỏ qua; không thêm vào git và không xóa. | Kiểm tra bằng `git status --short --ignored` (hiển thị `!! data/`) |

## Kiểm chứng kết quả cuối

- `git show --stat HEAD`: chỉ gồm `src/filters.js` và `src/tasks.js`, thông điệp `Đổi tên trường ngày hạn thành dueDate`.
- `git status --short --ignored`: chỉ in `!! data/`.
- `npm test`: `# tests 4`, `# pass 4`, `# fail 0`.
