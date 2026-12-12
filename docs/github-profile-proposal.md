# Đề xuất hoàn thiện GitHub profile và nội dung portfolio

- Ngày: 2026-12-12, Asia/Saigon.
- Trạng thái: người dùng duyệt toàn bộ bằng “Proceed” ngày 2026-12-12; đã triển khai và xác minh GitHub profile/portfolio công khai. Các mục bên dưới giữ snapshot đề xuất đã duyệt; xem STATE.md để biết kết quả thực tế và giới hạn kiểm tra.
- Tài khoản: [giacthce200291-stack](https://github.com/giacthce200291-stack).
- Nguồn nội dung cá nhân: `content.js`, `index.html` trong repository MyPortfolio; đây là thông tin người dùng cung cấp.

## Mục tiêu và hướng đề xuất

Người xem nhận ra bạn là ai, đang tìm cơ hội gì, đã tham gia dự án nào và có thể xem code/liên hệ ở đâu. Định vị Java Backend Intern lấy từ portfolio đang có; không tự chuyển sang định vị nhà nghiên cứu hoặc kỹ sư có kinh nghiệm đi làm.

Hướng đề xuất là hoàn thiện các phần GitHub có sẵn: name, bio, location, website, Profile README và pinned repositories; đồng bộ một số câu chữ portfolio. Giữ bố cục website hiện tại. Dùng Markdown thuần cho profile và kiến trúc HTML/CSS/JavaScript hiện có cho portfolio.

Phương án chỉ điền bio/website làm được nhanh nhưng chưa giải thích đóng góp trong dự án nhóm. Vì vậy bản đề xuất bổ sung một Profile README ngắn với liên kết tới đúng repository và vai trò cá nhân. Người dùng đã duyệt hướng này bằng “Proceed”.

Ngôn ngữ đề xuất: tiếng Việt, giữ English technical terms theo ràng buộc người dùng. Website tiếp tục VI/EN. Phần public dùng dữ kiện đã có; các số đo hiệu năng hoặc kết quả kiểm thử cần bằng chứng riêng.

## Thông tin profile sẵn để áp dụng

| Trường | Nội dung đề xuất |
|---|---|
| Name | Trần Huỳnh Giác · GiacCoBu |
| Bio | Sinh viên Software Engineering tại FPT University Cần Thơ · Java Backend, Spring Boot, SQL · Tìm cơ hội thực tập |
| Location | Cần Thơ, Vietnam |
| Website | https://giacthce200291-stack.github.io/MyPortfolio/ |
| Email trong README | giacthce200291@gmail.com — đã công khai trên portfolio |

Bio cần giữ trong giới hạn của GitHub; kiểm tra độ dài chuỗi thực tế trước khi áp dụng. Email ở README không tự thay cài đặt public email hay email đăng nhập của tài khoản.

## Profile README — nội dung hoàn chỉnh đề xuất

Đặt nội dung bên trong khối dưới vào `README.md` ở root của public repository `giacthce200291-stack/giacthce200291-stack` sau khi duyệt. Không thay README của MyPortfolio bằng nội dung này.

```markdown
# Trần Huỳnh Giác

**Software Engineering Student · Java Backend**

Mình là Giác, sinh viên Kỹ thuật Phần mềm tại FPT University Cần Thơ. Mình tập trung vào Java Backend, từ Servlet/JDBC đến Spring Boot, và đang tìm cơ hội thực tập để tiếp tục phát triển kỹ năng làm phần mềm.

[Xem portfolio](https://giacthce200291-stack.github.io/MyPortfolio/) · [Liên hệ qua email](mailto:giacthce200291@gmail.com)

## Mình đang tập trung vào

- Xây dựng backend với Java, Spring Boot và SQL.
- Hiểu transaction, xử lý thanh toán và tính nhất quán của dữ liệu.
- Viết test cho logic nghiệp vụ và củng cố cấu trúc dữ liệu, giải thuật.

## Dự án nổi bật

### [AureliaBooks v2.0](https://github.com/DungTLab/AureliaBooks_DDAGTech)

Dự án nhóm xây dựng web bán sách và quản lý kho bằng Spring Boot.

- Vai trò của mình: bảo mật, thanh toán và các dịch vụ nền.
- Phần việc: xử lý thông báo thanh toán VNPay, phân quyền, audit log và kiểm thử các luồng nghiệp vụ.
- Công nghệ: Java, Spring Boot, Spring Security, JPA/Hibernate, MySQL, JUnit và Mockito.

### [AureliaBooks v1.0](https://github.com/DungTLab/AureliaBooks)

Dự án nhóm sử dụng Servlet/JSP, JDBC và SQL Server.

- Vai trò của mình: đơn hàng, đổi trả và checkout.
- Phần việc: quản lý transaction bằng JDBC, cập nhật tồn kho và phân trang phía server.

### [Pikachu — game nối hình](https://github.com/DucKAnh006/CSD201_Assignment)

Bài tập nhóm môn Data Structures & Algorithms sử dụng Java.

- Vai trò của mình: thuật toán dồn ô và kiểm thử.
- Phần việc: dồn ô theo bốn hướng và kiểm tra các tình huống trên bàn cờ.

## Công nghệ đã sử dụng

- **Backend:** Java, Spring Boot, Servlet/JSP, JDBC.
- **Dữ liệu:** MySQL, SQL Server, SQL.
- **Testing & tools:** JUnit, Mockito, MockMvc, Git, Maven, Docker.

Mô tả chi tiết về dự án, học vấn và cách liên hệ có tại [portfolio của mình](https://giacthce200291-stack.github.io/MyPortfolio/).
```

## Pinned repositories đề xuất

1. `DungTLab/AureliaBooks_DDAGTech` — dự án Java Backend chính.
2. `giacthce200291-stack/MyPortfolio` — giới thiệu và liên hệ.
3. `DungTLab/AureliaBooks` — nền tảng Servlet/JDBC.
4. `DucKAnh006/CSD201_Assignment` — giải thuật và kiểm thử.

Tài khoản xuất hiện trong contributor API của cả ba dự án nhóm vào ngày kiểm tra. Việc pin cần kiểm tra quyền/tùy chọn thực tế trên tài khoản. Đây là thứ tự đề xuất, chưa thay đổi các pin hiện tại.

## Nội dung portfolio dự kiến chỉnh sau khi duyệt

Các thay đổi dưới đây áp dụng đồng thời cho fallback HTML và hai dictionary VI/EN; website tiếp tục dùng dữ liệu/i18n hiện có.

| Chỗ hiện tại | Cách diễn đạt đề xuất |
|---|---|
| Hero mô tả kết quả tuyệt đối như giao dịch không bị trừ tiền hai lần, tài khoản không bị dò mật khẩu | “Mình quan tâm đến backend xử lý thanh toán, giữ nhất quán tồn kho và bảo vệ quyền truy cập. Qua các dự án nhóm, mình đã làm việc với Servlet/JDBC và Spring Boot.” |
| Hero English tương ứng | “I'm interested in backend work involving payments, inventory consistency and access control. Through team projects, I've worked with Servlet/JDBC and Spring Boot.” |
| `p1.b1`: khóa theo ID nên không bị deadlock hay bán vượt tồn kho | “Thanh toán VNPay: kiểm tra chữ ký HMAC-SHA512 của IPN và xử lý thông báo lặp theo hướng idempotent. Khi trừ kho, khóa các dòng sản phẩm theo thứ tự ID tăng dần để hạn chế rủi ro deadlock và giữ nhất quán tồn kho.” |
| `p1.b1` English tương ứng | “VNPay payments: verify IPN signatures with HMAC-SHA512 and handle repeated notifications idempotently. Product rows are locked in ascending ID order during stock deduction to reduce deadlock risk and maintain inventory consistency.” |
| `about.p2` gắn thói quen dùng AI với số test | “Mình dùng AI để hỗ trợ code, kết hợp với đặc tả, kiểm thử và việc đọc lại mã được tạo ra.” |
| `about.p2` English tương ứng | “I use AI to support coding, alongside specifications, tests and reviewing the generated code.” |
| `p1.b4` nêu hơn 150 test do cá nhân viết | “Viết test bằng JUnit 5, Mockito và MockMvc cho các luồng thanh toán, xử lý đồng thời và bảo mật.” |
| `p1.b4` English tương ứng | “Wrote tests with JUnit 5, Mockito and MockMvc for payments, concurrency and security flows.” |
| README khẳng định CLS 0.00, FCP <0.3s, đạt WCAG 2.2 AA, tương thích bốn browser | Chuyển thành mục tiêu/checklist cần đo và xác minh; ghi rõ các phép đo chưa thực hiện. Chỉnh các liên kết `file:///D:/...` sang đường dẫn tương đối đang có. |

Các phần việc cá nhân vẫn dựa trên portfolio người dùng cung cấp, chưa được audit từng commit/source module. Nếu giữ số test hoặc kết quả hiệu năng, cần ghi cách đếm/đo, môi trường và bằng chứng tương ứng.

## Phát hiện và kiểm tra đã thực hiện

- Public API trực tiếp xác nhận bio/location/website còn trống và chưa thấy public repository trùng username trong danh sách repos. Web cache trước đó hiển thị số repositories khác API; dùng phản hồi API trực tiếp cho lần khảo sát này.
- Repo local sạch trước khi thêm tài liệu; branch `main`, HEAD `963bd04`. Không fetch/push hay thay đổi pin/profile.
- Portfolio trả HTTP 200; đã xem desktop và mobile override 390×844. Ở mobile, document clientWidth = scrollWidth = 375 CSS px và ảnh đã tải. Không thấy tràn ngang trong phép kiểm tra này; chưa phải xác nhận cho mọi browser/device.
- Theo góc nhìn Impeccable, định vị và CTA đã rõ. Đoạn hero khá dài trên mobile; câu mở đầu ngắn hơn giúp người xem đến phần dự án sớm hơn. Dùng heading và danh sách ngắn cho README để đọc được trên màn hình hẹp.
- Theo góc nhìn Ponytail, phạm vi này dùng Markdown, cấu trúc website và cơ chế i18n đang có. Không có lý do kỹ thuật đã được xác định để thêm dependency, badge service hoặc tầng abstraction.
- Chưa có code implementation để chạy tests. Chưa đo Lighthouse/WCAG hoặc kiểm thử mọi liên kết chứng chỉ, clipboard, VI/EN và theme trong phiên này.

## Điều kiện hoàn thành sau khi triển khai

- Profile hiển thị đúng tên, bio, location và website theo bản đã duyệt.
- Profile README thực sự hiển thị trên trang tài khoản, liên kết dự án/portfolio/email đúng đích; phân biệt rõ dự án nhóm và phần việc cá nhân.
- Các câu chữ portfolio được duyệt xuất hiện nhất quán trong VI/EN và fallback HTML; hoạt động hiện có tiếp tục được kiểm tra trên desktop/mobile.
- README dự án phân biệt mục tiêu chất lượng và kết quả có bằng chứng.
- Báo riêng nội dung đã lưu local, đã push và đã xác minh công khai. Không coi việc push thành công là bằng chứng website/profile đã cập nhật.

## Nguồn — kiểm tra ngày 2026-12-12

- [Profile public API](https://api.github.com/users/giacthce200291-stack) và [public repositories API](https://api.github.com/users/giacthce200291-stack/repos?per_page=100).
- Contributor APIs: [AureliaBooks v2](https://api.github.com/repos/DungTLab/AureliaBooks_DDAGTech/contributors?per_page=100), [AureliaBooks v1](https://api.github.com/repos/DungTLab/AureliaBooks/contributors?per_page=100), [Pikachu](https://api.github.com/repos/DucKAnh006/CSD201_Assignment/contributors?per_page=100).
- [GitHub Docs — Managing your profile README](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme): yêu cầu public repository trùng username và README.md có nội dung ở root.
- [Portfolio hiện tại](https://giacthce200291-stack.github.io/MyPortfolio/) và source local `content.js`, `index.html`, `README.md`.
- Quy trình: Superpowers `brainstorming` trong plugin 7.1.0. Tham khảo thiết kế: Impeccable 4.13.8, `critique-rubric.md` và `clarify.md` tại clone. Tham khảo độ gọn: Ponytail `ponytail-review/SKILL.md` tại clone; không coi clone là công cụ đã cài.
