# Project State — MyPortfolio

- Updated: 2026-12-12, Asia/Saigon.
- Current objective: Hoàn tất GitHub profile và đồng bộ nội dung portfolio theo bản đã duyệt.
- Status: Đã triển khai và xác minh công khai ngày 2026-12-12; các giới hạn kiểm tra được ghi bên dưới.
- Working branch: `codex/polish-github-profile`.
- Source checkout: `E:/AI-Workspace/03-PROJECTS/MyPortfolio` — repository Git độc lập đã tồn tại ở đây; không di chuyển source trong nhiệm vụ này.
- Remote: https://github.com/giacthce200291-stack/MyPortfolio
- Portfolio: https://giacthce200291-stack.github.io/MyPortfolio/
- GitHub profile: https://github.com/giacthce200291-stack
- Profile README repository: https://github.com/giacthce200291-stack/giacthce200291-stack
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
- Đã cập nhật công khai name `Trần Huỳnh Giác · GiacCoBu`, bio 112 ký tự, location `Cần Thơ, Vietnam` và website portfolio. Public API và trang GitHub thực tế đã hiển thị đúng.
- Đã tạo public repository trùng username, default branch `main`, có root README tại commit `c5cd4a5c44917902591228a0613a0c3a46051555`. Public API trả nội dung khớp chính xác artifact; trang profile hiển thị README và ba phần vai trò dự án nhóm.
- Đã lưu thứ tự pin và xác nhận sau reload: AureliaBooks v2 → MyPortfolio → AureliaBooks v1 → Pikachu.
- Portfolio implementation commit `a52cd12dea1ada57e764d23e8738b72d13d87701` được chuẩn bị trên nhánh Codex và push fast-forward tới nhánh Pages `main` sau fetch/kiểm tra ancestry, không force push. Pages API xác nhận build `built` cho commit này.
- Đã xem portfolio public với copy VI mới và chuyển sang EN trên mobile; nội dung khớp, clientWidth = scrollWidth = 375 CSS px. Profile public cũng đã xem desktop/mobile, không thấy tràn ngang trong các lần kiểm tra. Đã trả portfolio về VI và reset viewport.

## Tool use and checks

- Superpowers: đã đọc `using-superpowers`, `brainstorming`, `writing-plans`, `executing-plans`, `using-git-worktrees`, TDD và verification-before-completion. Thực thi native theo bản đã duyệt; chỉ thay copy/docs nên dùng static/UI checks, không thêm test lặp nội dung.
- Impeccable: tham khảo skill 4.13.8, critique rubric và clarify tại clone `E:/AI-References/impeccable`; áp dụng chọn lọc cho thứ tự thông tin, tính rõ ràng và cách diễn đạt claims. Không chạy launcher có cơ chế tải engine; không cài tool/hooks.
- Ponytail: dùng làm góc nhìn correctness/complexity trong đúng một lượt review độc lập toàn bộ diff. Đã bỏ chi tiết vận hành nội bộ khỏi commit chưa công khai, sửa hướng dẫn ảnh/đường dẫn cũ và trạng thái duyệt; không thêm dependency hoặc abstraction.
- ECC chưa cần tra cho phần nội dung. Graphify chưa dùng vì source nhỏ, đọc/search trực tiếp đủ.
- Đã xác minh đúng tài khoản `giacthce200291-stack` và quyền cập nhật repository; dùng công cụ hiện có, không cài plugin/CLI.
- Static checks pass: `node --check content.js`, `node --check script.js`; kiểm tra đủ 61 i18n bindings cho VI/EN, key sets khớp, bốn fallback đồng bộ, README/profile content và links local; `git diff --check` pass. Bio 112/160 ký tự.
- UI local origin `http://127.0.0.1:4175`: đã xem VI/dark desktop (clientWidth = scrollWidth = 1265) và EN/light mobile override 390×844 (clientWidth = scrollWidth = 375). Ảnh tải; đổi VI/EN/theme hoạt động; reload giữ EN/light; copy email hiển thị `Copied`; CTA đến `#projects`; ba source links và email đúng đích. Đã trả VI/dark và reset viewport.
- Chưa đo Lighthouse, CLS/FCP/contrast hoặc audit WCAG, chưa kiểm thử tất cả browser/device. Copy button mới được xác nhận qua phản hồi UI, chưa kiểm tra nội dung OS clipboard hoặc nhánh fallback thất bại.
- Một push ban đầu bị GH007 từ chối do bảo vệ email. Đã sửa identity của chính commit chưa public sang GitHub noreply rồi push thành công; giữ nguyên thiết lập privacy. Không công khai email Git riêng qua commit mới.

## Decisions and review limits

- Giữ checkout hiện có, thực hiện trên nhánh Codex thay vì tạo bản source thứ hai. Nhánh `main` local không phải nơi soạn thay đổi; publication dùng fast-forward đã kiểm tra với remote.
- Chỉ đổi copy/docs nên dùng syntax/static checks và UI thật, không thêm test lặp câu chữ; logic JavaScript và CSS giữ nguyên.
- Review không kết luận Lighthouse/WCAG hoặc quyền tác giả từng tính năng khi chưa có bằng chứng. Các phần việc cá nhân lấy từ portfolio người dùng cung cấp; contributor API chỉ xác nhận tài khoản có tham gia.

## Open issues and next action

- Không còn mục triển khai trong phạm vi bản đã duyệt đang chờ người dùng xử lý.
- Khi sửa hồ sơ tiếp, cập nhật cả artifact Profile README và repository profile public; giữ VI/EN/fallback đồng bộ nếu sửa copy website.
- Nếu cần giữ các chỉ số hiệu năng, số test hoặc khẳng định thành tích cụ thể, bổ sung report/bằng chứng và ngày kiểm tra trước khi đưa vào hồ sơ.
- Các giới hạn browser/measurement/clipboard và thông tin GPA/chứng chỉ do người dùng cung cấp ở trên vẫn chưa được xác minh độc lập đầy đủ.

## Coordination

Không còn writer giữ file. Một lượt review độc lập đã hoàn tất. Giữ nguyên công việc hiện có ở workspace cha. STATE.md này là nơi handoff chung của MyPortfolio, không tạo bản riêng theo AI.
