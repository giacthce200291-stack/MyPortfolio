# Project State — MyPortfolio

- Updated: 2026-12-12, Asia/Saigon.
- Current objective: Làm GitHub profile của `giacthce200291-stack` chỉn chu, dùng thông tin từ portfolio hiện có và đề xuất đồng bộ nội dung liên quan.
- Status: Người dùng đã duyệt bằng “Proceed”; nội dung local đã triển khai và kiểm tra, đang review trước khi xuất bản.
- Working branch: `codex/polish-github-profile`.
- Source checkout: `E:/AI-Workspace/03-PROJECTS/MyPortfolio` — repository Git độc lập đã tồn tại ở đây; không di chuyển source trong nhiệm vụ này.
- Remote: https://github.com/giacthce200291-stack/MyPortfolio
- Portfolio: https://giacthce200291-stack.github.io/MyPortfolio/
- Entry point: [README.md](README.md).
- Reviewable proposal: [docs/github-profile-proposal.md](docs/github-profile-proposal.md).
- Implementation plan: [2026-12-12-github-profile.md](docs/superpowers/plans/2026-12-12-github-profile.md).

## Verified outcomes

- Đã đọc workspace instructions, project registry, README, `content.js`, các phần liên quan của `index.html` và package-independent structure.
- Trước thay đổi tài liệu: working tree của MyPortfolio sạch, branch `main` theo dõi `origin/main`, HEAD `963bd04` (`fix: use relative image path for github pages compatibility`). Đây là trạng thái local, chưa fetch để so sánh lại với remote.
- GitHub public API lúc khảo sát ngày 2026-12-12: display name `GiacCoBu`; bio và location là null, blog trống. Danh sách repositories public từ API khi đó không có repository trùng username để chứa Profile README.
- Public contributor API liệt kê `giacthce200291-stack` trong cả `DungTLab/AureliaBooks_DDAGTech`, `DungTLab/AureliaBooks`, `DucKAnh006/CSD201_Assignment`. Điều này xác nhận tài khoản xuất hiện trong contributors, không chứng minh riêng từng tính năng hoặc số test do cá nhân viết.
- Portfolio public trả HTTP 200. Đã xem giao diện thực tế trong in-app browser ở desktop mặc định và mobile override 390×844. Ở mobile, document clientWidth và scrollWidth cùng 375 CSS px, ảnh hero đã tải; không thấy tràn ngang trong phép kiểm tra này. Đã reset viewport sau khi xem.
- Đã tạo đề xuất có bio, thông tin profile, toàn bộ bản nháp Profile README, pinned repositories và các chỉnh sửa nội dung portfolio dự kiến.
- Đã bổ sung AGENTS/STATE và con trỏ từ README, đăng ký project tại registry dùng chung.
- Sau khi được duyệt, đã áp dụng bốn nhóm copy trong `content.js` VI/EN và fallback `index.html`, sửa claims chất lượng/đường dẫn cũ trong README; tạo [Profile README](docs/github-profile/README.md) từ đúng khối đã duyệt. Không đổi CSS hoặc logic `script.js`.
- Chưa cập nhật GitHub công khai ở checkpoint này.

## Tool use and checks

- Superpowers: đã đọc `using-superpowers`, `brainstorming`, `writing-plans`, `executing-plans`, `using-git-worktrees`, TDD và verification-before-completion. Thực thi native theo bản đã duyệt; chỉ thay copy/docs nên dùng static/UI checks, không thêm test lặp nội dung.
- Impeccable: tham khảo skill 4.13.8, critique rubric và clarify tại clone `E:/AI-References/impeccable`; áp dụng chọn lọc cho thứ tự thông tin, tính rõ ràng và cách diễn đạt claims. Không chạy launcher có cơ chế tải engine; không cài tool/hooks.
- Ponytail: dùng làm góc nhìn correctness/complexity cho một lượt review độc lập toàn bộ diff trước publication.
- ECC chưa cần tra cho phần nội dung. Graphify chưa dùng vì source nhỏ, đọc/search trực tiếp đủ.
- Đã xác minh đúng tài khoản `giacthce200291-stack` và quyền cập nhật repository; dùng công cụ hiện có, không cài plugin/CLI.
- Static checks pass: `node --check content.js`, `node --check script.js`; kiểm tra đủ 61 i18n bindings cho VI/EN, key sets khớp, bốn fallback đồng bộ, README/profile content và links local; `git diff --check` pass. Bio 112/160 ký tự.
- UI local origin `http://127.0.0.1:4175`: đã xem VI/dark desktop (clientWidth = scrollWidth = 1265) và EN/light mobile override 390×844 (clientWidth = scrollWidth = 375). Ảnh tải; đổi VI/EN/theme hoạt động; reload giữ EN/light; copy email hiển thị `Copied`; CTA đến `#projects`; ba source links và email đúng đích. Đã trả VI/dark và reset viewport.
- Chưa đo Lighthouse, CLS/FCP/contrast hoặc audit WCAG, chưa kiểm thử tất cả browser/device. Copy button mới được xác nhận qua phản hồi UI, chưa kiểm tra nội dung OS clipboard hoặc nhánh fallback thất bại.

## Open issues and next action

- Hoàn tất một lượt review, commit đúng phạm vi trên nhánh Codex, cập nhật profile metadata và public repository trùng username, rồi publication portfolio bằng workflow repo với kiểm tra remote changes; không force push.
- Đã lưu và xác nhận sau reload thứ tự pinned repositories: AureliaBooks v2, MyPortfolio, AureliaBooks v1, Pikachu. Không thay đổi thiết lập contributions hoặc quyền tài khoản.
- Đối chiếu kết quả công khai/API/Pages trước khi ghi hoàn thành; thông tin đã lưu local chưa phải đã xuất bản.
- Giá trị GPA, chứng chỉ, lịch học và số test trong nội dung cũ vẫn là thông tin người dùng cung cấp cho đến khi có bằng chứng phù hợp.

## Coordination

Root đang sở hữu file thuộc nhiệm vụ profile/portfolio. Reviewer nếu được gọi chỉ đọc diff, không sửa checkout. Giữ nguyên công việc hiện có ở workspace cha. STATE.md này là nơi handoff chung của MyPortfolio, không tạo bản riêng theo AI.
