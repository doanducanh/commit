---
name: commit
description: Soạn commit message cho các thay đổi hiện tại để người dùng duyệt, chỉ commit và push sau khi người dùng nói OK. Luôn lấy commit mới nhất của master trước khi tạo branch mới và trước khi commit, để tránh conflict. Dùng khi người dùng nói "commit", "/commit", yêu cầu commit các thay đổi, hoặc yêu cầu tạo branch mới để sửa lỗi hay thêm tính năng.
---

# Commit

Quy trình có 2 bước. **Không bao giờ commit hoặc push trước khi người dùng duyệt.**

Trong skill này, "master" là branch mặc định của repo (`master` hoặc `main`). Lấy tên bằng `git symbolic-ref --short refs/remotes/origin/HEAD` (bỏ `origin/` ở đầu).

## Tạo branch mới (khi sửa lỗi hoặc thêm tính năng)

Trước khi tạo branch mới, luôn lấy tất cả commit mới nhất của master:

1. `git fetch origin`
2. Cập nhật master ở máy: `git switch master && git pull --ff-only`.
   - Nếu đang có thay đổi chưa commit làm `git switch` thất bại, hoặc `git pull --ff-only` thất bại (master ở máy có commit chưa push), thì dừng lại và báo cho người dùng. Không tự stash, reset hay xoá commit.
3. Tạo branch từ master vừa cập nhật: `git switch -c <tên branch>`.
4. Báo cho người dùng: tên branch, và commit mới nhất của master mà branch bắt đầu từ đó (`git log --oneline -1`).

## Bước 1: Soạn commit message (khi người dùng nói "commit")

1. Kiểm tra master có commit mới không:
   - `git fetch origin`
   - Đếm số commit mới của master mà branch hiện tại chưa có: `git rev-list --count HEAD..origin/master`.
   - Nếu có commit mới:
     - Liệt kê chúng: `git log --oneline HEAD..origin/master`.
     - So sánh file mà master đã sửa (`git diff --name-only HEAD...origin/master`) với file mình sẽ commit. Ghi rõ các file trùng nhau, vì đó là chỗ có thể bị conflict.
     - Đưa việc cập nhật master vào bản nháp ở mục 5 (xem bước 2, mục 4).
   - Nếu đang ở chính branch master thì làm tương tự: commit mới trên `origin/master` sẽ được lấy về ở bước 2 trước khi push.
2. Xem các thay đổi:
   - `git status --short`
   - `git diff` và `git diff --staged`
   - `git log --oneline -10` để theo đúng phong cách commit của repo
   - `git branch --show-current`
3. Chọn các file sẽ commit:
   - Chỉ lấy các file liên quan đến công việc vừa làm.
   - Không lấy `review.md`, `giao-viec.md`, `review-giao-viec.md`, `plan.md`, file nháp, file tạm.
   - Không lấy file có thể chứa secret (`.env`, `credentials.json`, `.claude/settings.local.json`...). Nếu người dùng muốn commit những file này thì cảnh báo trước.
4. Soạn commit message:
   - Viết bằng tiếng Anh, theo phong cách của repo. Nếu repo dùng Conventional Commits thì dùng `fix:`, `feat:`, `refactor:`, `chore:`...
   - Dòng tiêu đề ngắn gọn, khoảng 72 ký tự, ở thì hiện tại, nói thay đổi làm gì.
   - Nếu cần thì thêm phần thân, cách tiêu đề một dòng trống, giải thích *vì sao* thay đổi, không kể lại diff.
   - Thêm dòng attribution ở cuối nếu hệ thống yêu cầu.
5. Trình bày cho người dùng (viết bằng tiếng Việt):
   - Branch hiện tại.
   - Master có commit mới không. Nếu có: số commit, danh sách commit, các file trùng với file sẽ commit, và cách sẽ cập nhật (rebase hoặc merge, xem bước 2, mục 4).
   - Danh sách file sẽ commit, và các file sẽ bỏ qua kèm lý do.
   - Commit message đặt trong code block.
6. **Dừng lại và chờ người dùng duyệt.** Không chạy `git add`, `git commit` hay `git push`.

Nếu người dùng muốn sửa message hoặc đổi danh sách file, sửa rồi trình bày lại và tiếp tục chờ.

## Bước 2: Commit và push (khi người dùng nói "OK")

Chỉ làm bước này khi người dùng đồng ý rõ ràng với bản nháp vừa trình bày, ví dụ "OK", "được", "duyệt", "commit đi".

1. Chạy lại `git status --short`. Nếu các thay đổi khác so với lúc soạn (có file mới, file bị sửa thêm), quay lại bước 1 và trình bày bản nháp mới thay vì commit.
2. Stage đúng các file đã duyệt: `git add <file>...`. Không dùng `git add -A` hoặc `git add .`.
3. Commit đúng message đã duyệt. Dùng heredoc để giữ nguyên định dạng:
   ```bash
   git commit -F - <<'EOF'
   <message đã duyệt>
   EOF
   ```
4. Cập nhật master trước khi push (chỉ khi mục 1 của bước 1 thấy master có commit mới). Chạy lại `git fetch origin` để lấy cả commit vừa có thêm, rồi:
   - Branch chưa từng push (chưa có upstream): `git rebase origin/master`.
   - Branch đã push: `git merge origin/master`. Không rebase, vì sẽ phải `push --force`.
   - Đang ở master: `git pull --rebase`.
   - Nếu bị conflict: dừng lại, liệt kê các file bị conflict cho người dùng, và hỏi nên sửa conflict hay huỷ (`git rebase --abort` / `git merge --abort`). Không tự chọn bên nào thắng, không push.
   - Nếu có thể chạy test của repo một cách nhanh chóng thì chạy lại sau khi cập nhật, và báo kết quả.
5. Push:
   - Nếu branch đã có upstream: `git push`.
   - Nếu chưa có upstream: `git push -u origin <branch>`.
   - Nếu đang ở branch mặc định (`master`/`main`) thì hỏi lại người dùng trước khi push.
6. Báo lại cho người dùng: hash của commit, branch, đã cập nhật master chưa (bao nhiêu commit, rebase hay merge), và kết quả push.

## Không được làm

- **Không bao giờ commit file `review.md`, `giao-viec.md`, `review-giao-viec.md`, `plan.md`**, ở bất kỳ thư mục nào. Không stage các file này, không đưa vào danh sách file sẽ commit, và không dùng lệnh nào có thể kéo nó vào commit. Nếu một trong các file này đã nằm trong staging (`git diff --staged --name-only`), chạy `git restore --staged <tên file>` trước khi commit, rồi báo cho người dùng.
- Không dùng `--no-verify`, `--amend` hay `push --force`, trừ khi người dùng yêu cầu rõ ràng.
- Nếu pre-commit hook hoặc push bị lỗi: báo lỗi cho người dùng, sửa nguyên nhân, rồi tạo commit mới. Không amend commit cũ.
- Một lần "OK" chỉ áp dụng cho đúng bản nháp vừa duyệt. Lần commit sau phải soạn và duyệt lại từ đầu.
