# GitHub Profile Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Áp dụng bản GitHub profile và nội dung portfolio được người dùng duyệt bằng “Proceed”.

**Architecture:** Giữ website HTML/CSS/JavaScript hiện có. Profile README dùng Markdown thuần ở repository trùng username; metadata dùng GitHub API có xác thực. Pinned repositories dùng giao diện GitHub nếu API không hỗ trợ.

**Tech Stack:** HTML, CSS, JavaScript, Markdown, Git, GitHub REST API, công cụ browser đang có; không cài dependency.

**Spec:** [github-profile-proposal.md](../../github-profile-proposal.md), approved 2026-12-12.

## Global Constraints

- Giữ bố cục và hoạt động website, dữ liệu liên hệ và nội dung ngoài phạm vi.
- Giao diện tiếng Việt, giữ hai bản VI/EN và English identifiers.
- Không cài công cụ hoặc dependency; không giả số đo, thành tích hoặc kết quả.
- Source giữ tại checkout hiện có; branch `codex/polish-github-profile`, không reset/stage thay đổi ngoài phạm vi.
- Triển khai nội dung đã duyệt và xác minh công khai; không yêu cầu người dùng duyệt lại cùng nội dung.

## Review Focus

- Fallback HTML phải khớp bản VI khi JavaScript chưa chạy — kiểm tra static và browser.
- Đổi VI/EN và theme sau chỉnh copy phải giữ hành vi — kiểm tra browser.
- Text và đường dẫn trên mobile phải đọc được, không tràn ngang — kiểm tra browser.
- Profile README phải ở đúng repository/default branch và có vai trò dự án nhóm — kiểm tra API và trang profile.
- Phải phân biệt nội dung local, push, deployment và các mục chưa cập nhật — kiểm tra public API/Pages rồi ghi STATE.

## Task 1: Nội dung portfolio và Profile README

**Files:** Modify `content.js`, `index.html`, `README.md`; create `docs/github-profile/README.md` từ khối Markdown đã duyệt.

**Interfaces:** Consumes approved copy; produces website files và README để xuất bản. Không đổi hàm hay schema.

- [x] Thay bốn nhóm copy trong hai dictionary và fallback VI theo spec.
- [x] Chuyển chỉ số README sang mục tiêu chưa đo; sửa liên kết local cũ.
- [x] Tách khối Profile README đã duyệt thành artifact xuất bản.
- [x] Chạy JavaScript syntax, kiểm tra đủ translation keys/fallback/link local và `git diff --check`; expected: pass.
- [x] Xem website local trên desktop/mobile, đổi VI/EN/theme và kiểm tra link/contact; expected: copy đúng, không tràn ngang.

## Task 2: Review và cập nhật GitHub

**Files:** Nội dung đã duyệt từ Task 1; update `STATE.md`, proposal status và registry theo kết quả thật.

**Interfaces:** Consumes files đã kiểm tra; produces commit/remote/profile/Pages evidence.

- [ ] Một reviewer độc lập đọc toàn bộ diff và kiểm tra theo Ponytail; xử lý phát hiện có ảnh hưởng thực tế, không chạy review vòng lặp.
- [ ] Commit đúng file thuộc nhiệm vụ trên nhánh Codex; dùng Conventional Commits.
- [ ] Cập nhật name, bio, location, website; tạo/cập nhật repository Profile README bằng công cụ đã có. Kiểm tra identity trước mutation; expected: đúng tài khoản và nội dung.
- [ ] Push nhánh portfolio; hoàn tất publication trong phạm vi “Proceed” đã duyệt bằng workflow repository, bảo toàn remote changes; không force push.
- [ ] Sắp pinned repositories qua UI đã đăng nhập nếu khả dụng; nếu cần đăng nhập thủ công, hoàn thành phần độc lập trước khi handoff.
- [ ] Đối chiếu public profile/API và Pages, cập nhật STATE/registry và báo chính xác các phần chưa kiểm tra.

## Execution notes

- Native execution trong phiên này; một review cuối, không review trùng.
- Source changes chỉ là copy/documentation, không thêm behavior. Không thêm tests mô phỏng câu chữ; dùng syntax/static checks và kiểm tra UI thực tế.
- Scratch, auth helper không chứa secret, preview server và ledger đặt trong session temporary directory theo workspace instructions.
- Không tạo worktree thứ hai vì project instructions giữ checkout hiện có; nhánh Codex cách ly công việc và giữ nguyên file đã chuẩn bị.
