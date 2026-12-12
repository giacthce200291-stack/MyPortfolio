# Project State — MyPortfolio

- Updated: 2026-12-12, Asia/Saigon.
- Current objective: Gỡ số điện thoại công khai và thay nhãn giống domain chưa đăng ký trên portfolio theo phản hồi người dùng.
- Status: Đã phát hành và xác minh công khai bản sửa privacy/branding ngày 2026-12-12.
- Working branch: `codex/remove-public-phone-brand`.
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

- Không còn mục triển khai của bản sửa privacy/branding đang chờ xử lý; lưu ý giới hạn lịch sử Git bên dưới.
- Khi sửa hồ sơ tiếp, cập nhật cả artifact Profile README và repository profile public; giữ VI/EN/fallback đồng bộ nếu sửa copy website.
- Nếu cần giữ các chỉ số hiệu năng, số test hoặc khẳng định thành tích cụ thể, bổ sung report/bằng chứng và ngày kiểm tra trước khi đưa vào hồ sơ.
- Các giới hạn browser/measurement/clipboard và thông tin GPA/chứng chỉ do người dùng cung cấp ở trên vẫn chưa được xác minh độc lập đầy đủ.

## Privacy and branding correction — 2026-12-12

- Người dùng yêu cầu xử lý việc lộ số điện thoại và nhãn header trông như custom domain, trong khi website dùng GitHub Pages.
- Root cause: thông tin gọi/copy điện thoại được hardcode trong HTML; nhãn header chỉ là text, không phải cấu hình DNS hoặc Pages domain.
- Đã gỡ toàn bộ dòng điện thoại, `tel:` và numeric copy payload trong HTML, bỏ translation key không còn dùng ở cả VI/EN. Email và GitHub vẫn là kênh liên hệ. Không ghi lại số điện thoại vào tài liệu này.
- Đã thay header bằng `Trần Huỳnh Giác`, giữ liên kết `#top`; URL GitHub Pages giữ nguyên. Sửa mô tả copy trong comment/README tương ứng.
- One-off privacy check đã tái hiện fail trước sửa và pass sau sửa. Syntax checks pass; đủ 59 i18n bindings cho VI/EN và bốn fallback đồng bộ. Search current tracked files không còn giá trị điện thoại cũ hoặc nhãn header cũ; diff/whitespace checks pass.
- Đã xem desktop và mobile override 320×844, 390×844: không thấy tràn ngang; tên không chồng controls. Cả VI/EN không có telephone link; contact chỉ còn Email/GitHub và một nút copy email. Đã xác nhận phản hồi `Copied`, trả VI và reset viewport.
- Thay đổi chỉ ở copy/contact markup, không thêm dependency, không đổi CSS hoặc thuật toán runtime. Review tập trung xác nhận không còn payload điện thoại và không ảnh hưởng kênh liên hệ còn lại.
- Đã push nhánh Codex và fast-forward tới Pages `main`; build `d0a12807784e0793138698532ba2ff8031f7e7bb` được API xác nhận `built`. Public HTML và browser thật xác nhận header là tên cá nhân, không còn telephone link/numeric copy, contact chỉ còn Email/GitHub và một nút copy email. Server preview đã dừng.
- Lịch sử Git trước bản sửa vẫn có thể chứa thông tin đã từng công khai. Chưa rewrite history hoặc xử lý bản lưu/cache bên ngoài; việc gỡ khỏi source hiện tại không chứng minh đã xóa mọi bản sao cũ.

## Coordination

Không còn writer giữ file. Một lượt review độc lập đã hoàn tất. Giữ nguyên công việc hiện có ở workspace cha. STATE.md này là nơi handoff chung của MyPortfolio, không tạo bản riêng theo AI.
