# Vikki Bank - Hướng dẫn Git / Git Guide

## Cách push commit lên một branch đã bị xóa trên origin nhưng vẫn còn trên local

### Tình huống (Scenario)
Bạn có một nhánh (branch) trên máy local của mình với các commit, nhưng nhánh này đã bị xóa trên remote repository (origin). Bạn muốn khôi phục nhánh đó trên origin với các commit từ local.

You have a branch on your local machine with commits, but this branch has been deleted on the remote repository (origin). You want to restore that branch on origin with commits from your local.

### Giải pháp (Solution)

#### Bước 1: Kiểm tra nhánh hiện tại (Check current branch)
```bash
# Kiểm tra nhánh hiện tại và các nhánh có sẵn
# Check current branch and available branches
git branch
```

#### Bước 2: Chuyển sang nhánh cần push (Switch to the branch you want to push)
```bash
# Chuyển sang nhánh local còn tồn tại
# Switch to the existing local branch
git checkout <tên-nhánh>
# Ví dụ / Example: git checkout feature-branch
```

#### Bước 3: Push nhánh lên origin (Push branch to origin)
```bash
# Push nhánh lên origin và thiết lập theo dõi
# Push the branch to origin and set up tracking
git push -u origin <tên-nhánh>

# Hoặc nếu đã ở đúng nhánh, chỉ cần:
# Or if you're already on the correct branch, simply use:
git push -u origin HEAD
```

### Giải thích chi tiết (Detailed Explanation)

#### Tùy chọn `-u` hoặc `--set-upstream`
Khi sử dụng `-u` (viết tắt của `--set-upstream`), Git sẽ:
- Tạo lại nhánh trên remote repository
- Thiết lập mối quan hệ theo dõi (tracking) giữa nhánh local và remote
- Cho phép bạn sử dụng `git push` và `git pull` đơn giản hơn trong tương lai

When using `-u` (short for `--set-upstream`), Git will:
- Recreate the branch on the remote repository
- Set up tracking relationship between local and remote branch
- Allow you to use simpler `git push` and `git pull` commands in the future

#### Kiểm tra kết quả (Verify the result)
```bash
# Kiểm tra các nhánh remote
# Check remote branches
git branch -r

# Kiểm tra trạng thái
# Check status
git status
```

### Các tình huống khác (Other Scenarios)

#### Nếu nhánh local không theo dõi nhánh remote nào (If local branch doesn't track any remote)
```bash
# Kiểm tra cấu hình tracking
# Check tracking configuration
git branch -vv

# Thiết lập tracking cho nhánh hiện tại
# Set up tracking for current branch
git branch --set-upstream-to=origin/<tên-nhánh>
```

#### Nếu có conflict về tên nhánh (If there's a naming conflict)
```bash
# Push với tên nhánh khác
# Push with a different branch name
git push -u origin <tên-nhánh-local>:<tên-nhánh-remote>
# Ví dụ / Example: git push -u origin feature:new-feature
```

#### Nếu muốn force push (cẩn thận!) (If you want to force push - be careful!)
```bash
# Chỉ sử dụng khi chắc chắn không ảnh hưởng đến người khác
# Only use when you're sure it won't affect others
git push -u origin <tên-nhánh> --force
```

### Lưu ý quan trọng (Important Notes)

⚠️ **Trước khi push:**
- Đảm bảo bạn có quyền push lên repository
- Kiểm tra kỹ các commit để tránh push nhầm
- Thông báo cho team members nếu đang làm việc nhóm

⚠️ **Before pushing:**
- Make sure you have push permissions to the repository
- Carefully review your commits to avoid pushing mistakes
- Notify team members if working in a team

✅ **Sau khi push thành công:**
- Nhánh sẽ xuất hiện trên remote repository
- Các thành viên khác có thể pull nhánh này về
- Có thể tạo Pull Request/Merge Request từ nhánh này

✅ **After successful push:**
- The branch will appear on the remote repository
- Other members can pull this branch
- You can create Pull Request/Merge Request from this branch

### Ví dụ thực tế (Practical Example)

```bash
# Giả sử nhánh "feature-login" bị xóa trên origin
# Suppose the "feature-login" branch was deleted on origin

# 1. Kiểm tra nhánh local
git branch
# Output: * feature-login
#         main

# 2. Đảm bảo đang ở nhánh feature-login
git checkout feature-login

# 3. Push nhánh lên origin
git push -u origin feature-login
# Output: 
# * [new branch]      feature-login -> feature-login
# Branch 'feature-login' set up to track remote branch 'feature-login' from 'origin'.

# 4. Kiểm tra lại
git branch -vv
# Output: * feature-login abc123 [origin/feature-login] Latest commit message
```

### Các lệnh hữu ích khác (Other Useful Commands)

```bash
# Xem danh sách các nhánh remote
# List all remote branches
git branch -r

# Xem tất cả các nhánh (local và remote)
# View all branches (local and remote)
git branch -a

# Xem thông tin chi tiết về remote
# View detailed information about remote
git remote show origin

# Làm mới thông tin từ remote (không merge)
# Refresh information from remote (without merging)
git fetch origin

# Xóa tham chiếu đến nhánh remote đã bị xóa
# Remove references to deleted remote branches
git fetch --prune
```

---

## About Vikki Bank

Vikki Bank is a digital banking platform providing modern financial services in Vietnam.

## License

All rights reserved © Vikki Bank
