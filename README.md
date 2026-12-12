# Personal Engineering Portfolio — Trần Huỳnh Giác

> Minimalist, human-centric, and zero-dependency personal engineering portfolio website. Built with semantic HTML5, modern CSS3, and ES6+ Vanilla JavaScript for Software Engineering & Java Backend Intern candidate profiling.

## Project context and handoff

- [Project instructions](AGENTS.md).
- [Current state and verification limits](STATE.md).
- [GitHub profile proposal](docs/github-profile-proposal.md): nội dung đã được duyệt; xem STATE để biết trạng thái triển khai.
- [Profile README](docs/github-profile/README.md): nội dung đã xuất bản tại [GitHub profile](https://github.com/giacthce200291-stack).

---

## 1. Kiến trúc và mục tiêu chất lượng

| Hạng mục | Cơ chế hiện có / mục tiêu | Trạng thái kiểm chứng |
| :--- | :--- | :--- |
| **Architecture** | Single-page HTML, CSS, Vanilla JavaScript; không có framework/runtime package dependency | Đối chiếu source; có tải web fonts từ Google Fonts |
| **Cumulative Layout Shift (CLS)** | CSS Grid và kích thước ảnh được khai báo để hạn chế dịch chuyển; kiểm tra khi đổi VI/EN | Chưa đo CLS; không khẳng định đạt 0.00 |
| **First Contentful Paint (FCP)** | Giữ trang nhẹ, hạn chế dependency | Chưa đo FCP/payload trên môi trường được ghi nhận |
| **Flash of Unstyled Content (FOUC)** | Áp dụng theme trong `<head>` trước khi hiển thị nội dung | Có cơ chế trong source; chưa xác nhận mọi điều kiện tải/theme |
| **Accessibility (a11y)** | Mục tiêu WCAG 2.2 AA; có semantic landmarks, skip-link và ARIA states | Chưa audit đầy đủ hoặc đo toàn bộ contrast; không tuyên bố đạt chuẩn |
| **Browser Compatibility** | Mục tiêu Chrome, Edge, Firefox, Safari; có Clipboard/storage fallbacks | Chưa kiểm thử đủ bốn browser; xem STATE cho checks đã chạy |

---

## 2. Directory Structure & Architecture

```text
MyPortfolio/
├── index.html         # Semantic HTML5 document, SEO metadata, a11y landmarks, FOUC blocker
├── style.css          # CSS custom properties and responsive layouts
├── content.js         # Decoupled i18n dictionary (Vietnamese & English data layers)
├── script.js          # Pure ES6+ controller: theme switcher, i18n dispatcher, resilient clipboard
├── .gitignore         # Strict exclusion rules for OS artifacts, IDEs, and build caches
├── images/            # Local asset directory (avatar.png)
└── README.md          # Comprehensive engineering documentation & operational manual
```

---

## 3. Runtime Lifecycle & Data Flow

```mermaid
flowchart TD
    A["Browser initiates HTML parsing"] --> B["<head> executes inline theme detector"]
    B --> C["Read 'portfolio_theme' from localStorage or prefers-color-scheme"]
    C --> D["Apply initial 'data-theme' on <html>"]
    D --> E["DOM tree finishes parsing"]
    E --> F["Load content.js (window.PORTFOLIO_CONTENT dictionary)"]
    F --> G["Execute script.js IIFE"]
    G --> H["Detect language ('portfolio_lang' or default 'vi')"]
    H --> I["Apply i18n: Update textContent, aria-labels, and page title"]
    I --> J["Attach event delegation listener to document root"]
    J --> K["Ready for user interaction: Theme toggle, i18n switch, Clipboard copy"]
```

---

## 4. Coding Standards Compliance

Các cơ chế dưới đây được thể hiện trong source; đây không phải chứng nhận tuân thủ hoặc kết quả audit:

### 4.1. Separation of Concerns (SoC)
- **Structure (HTML):** [index.html](index.html) chứa ngữ nghĩa, metadata, landmarks và fallback copy qua thuộc tính `data-i18n`.
- **Presentation (CSS):** [style.css](style.css) quản lý màu sắc, spacing, typography và responsive layouts.
- **Data (i18n):** [content.js](content.js) chứa dictionary VI/EN. Khi đổi copy, giữ fallback HTML đồng bộ với bản VI.
- **Behavior (JS):** [script.js](script.js) đóng gói logic tương tác trong IIFE.

### 4.2. Immutability & Clean State Handling
- Cấu hình và hằng số tĩnh được khai báo `const` bằng định dạng UPPER_SNAKE_CASE ở đầu file (`STORAGE_KEYS`, `SUPPORTED_LANGUAGES`, `COPY_FEEDBACK_MS`).
- Dữ liệu từ điển được truy xuất bất biến theo cặp key-value (`dictionary[key]`), không phát sinh mutation trên dữ liệu gốc.

### 4.3. Guard Clauses & Early Returns (No Deep Nesting)
- Các hàm xử lý nghiệp vụ đều đặt Guard Clause tại dòng đầu tiên để loại bỏ các nhánh điều kiện bất hợp lệ, triệt tiêu cấu trúc lồng `if-else` quá 2 cấp:

```javascript
// Trích xuất từ script.js:
function applyLanguage(language) {
  const dictionary = content[language];
  if (!dictionary) return; // Guard clause thoát sớm nếu mã ngôn ngữ không hợp lệ

  document.documentElement.lang = language;
  // Xử lý cập nhật DOM...
}
```

### 4.4. Robust Error Handling & Graceful Degradation
- **Phòng chống lỗi Storage:** Truy cập `localStorage` trong môi trường trình duyệt bật Chế độ ẩn danh (Incognito Mode) có thể ném `SecurityError`. Hệ thống bao bọc toàn bộ thao tác trong `try...catch` an toàn qua `readStoredValue` và `storeValue`.
- **Clipboard Fallback hai tầng:**
  1. Tầng 1: Sử dụng Modern Asynchronous Clipboard API (`navigator.clipboard.writeText`).
  2. Tầng 2: Nếu bị chặn quyền hoặc chạy qua giao thức `file://`, tự động fallback sang `document.execCommand('copy')` với một thẻ `<textarea>` ẩn tạm thời.
- **Ảnh đại diện:** [images/avatar.png](images/avatar.png) đã có trong repository; kiểm tra ảnh tải được sau khi thay asset hoặc đường dẫn. Chưa có ảnh fallback dự phòng được version trong repo.

### 4.5. Zero Magic Numbers & Explicit Identifiers
- Mọi giá trị số đều được gán nhãn định danh cụ thể:
  - `COPY_FEEDBACK_MS = 2000` (thay vì truyền số cứng vào `setTimeout`).
  - Kích thước các cột trên Header được định nghĩa tập trung bằng biến CSS (`--brand-column: 190px; --nav-item-width: 96px; --controls-column: 190px;`).

---

## 5. Quick Start & Local Preview

### Cách 1: VS Code Live Server (Khuyến nghị)
1. Mở thư mục `MyPortfolio` bằng VS Code.
2. Cài extension **Live Server** (Extension ID: `ritwickdey.LiveServer`).
3. Nhấp chuột phải vào `index.html` $\rightarrow$ Chọn **Open with Live Server**.

### Cách 2: Python HTTP Server (Zero-install)
Mở terminal tại thư mục dự án và chạy:
```bash
python -m http.server 8000
```
Truy cập: `http://localhost:8000`

### Cách 3: Node.js (npx serve)
```bash
npx serve .
```

---

## 6. Asset Setup (Cấu hình ảnh đại diện)

Ảnh đang dùng là [images/avatar.png](images/avatar.png), đã được lưu trong Git. Checkout mới có thể dùng ngay, không cần sao chép từ file scratch bên ngoài repo.

Khi thay ảnh, dùng ảnh của bạn và giữ tên `images/avatar.png`, hoặc cập nhật `src` trong `index.html`. Kiểm tra lại trên desktop/mobile sau khi thay.

---

## 7. Git Workflow & Conventional Commits

Dự án bắt buộc tuân thủ chuẩn commit **Conventional Commits**: `<type>: <description>`

| Commit Type | Mục đích áp dụng | Ví dụ thực tế |
| :--- | :--- | :--- |
| `feat` | Thêm tính năng hoặc mục nội dung mới | `feat: add project demo links to experience section` |
| `fix` | Sửa lỗi giao diện, logic copy, lỗi layout | `fix: resolve mobile navigation wrap on 320px viewport` |
| `docs` | Cập nhật tài liệu, README, chú thích | `docs: update coding standards and deployment guide` |
| `style` | Định dạng code, chuẩn hóa CSS, khoảng trắng | `style: reorder css custom properties and clean whitespace` |
| `refactor` | Tái cấu trúc mã nguồn không thay đổi hành vi | `refactor: extract storage helper functions in script.js` |
| `perf` | Tối ưu hóa hiệu năng tải hoặc render | `perf: add font preconnect hints for Google Fonts` |
| `chore` | Cập nhật file cấu hình (.gitignore, meta) | `chore: ignore local IDE configuration files` |

### Quy trình khởi tạo & Commit đầu tiên
```bash
# 1. Khởi tạo Git repository
git init

# 2. Đưa toàn bộ file vào Staging
git add .

# 3. Thực hiện commit chuẩn Conventional Commits
git commit -m "feat: initialize personal engineering portfolio website"

# 4. Thiết lập nhánh chính là main
git branch -M main
```

---

## 8. Deployment (GitHub Pages)

1. Tạo remote repository trên GitHub (ví dụ: `my-portfolio` hoặc `<username>.github.io`).
2. Liên kết remote và đẩy mã nguồn:
   ```bash
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. Truy cập **Settings** $\rightarrow$ **Pages**:
   - **Source:** Chọn `Deploy from a branch`.
   - **Branch:** Chọn `main` / `/(root)`.
   - Nhấn **Save**.
4. Website được kích hoạt tự động tại: `https://<your-username>.github.io/<repo-name>/`.

---

## 9. Verification & Quality Checklist

Trước khi bàn giao hoặc gửi link cho nhà tuyển dụng, thực hiện kiểm tra danh mục nghiệm thu sau:

- [ ] **Lighthouse Audit:** Đạt điểm $\ge 95$ trên cả 4 tiêu chí (Performance, Accessibility, Best Practices, SEO).
- [ ] **Layout Shift Check (CLS):** Nhấp chuyển đổi liên tục giữa nút `VI` và `EN`; các phần tử trên thanh điều hướng không bị xê dịch vị trí (0px shift).
- [ ] **FOUC Prevention:** Kích hoạt Dark mode, làm mới trang (F5); giao diện không bị giật nháy màu trắng trước khi vẽ dark theme.
- [ ] **Clipboard Feedback:** Bấm nút `Sao chép` tại Email/SĐT; thông báo trạng thái xuất hiện đúng 2 giây rồi tự biến mất (`aria-live="polite"`).
- [ ] **Security & Outbound Links:** Tất cả liên kết ra bên ngoài (GitHub, chứng chỉ Coursera) đều có thuộc tính `target="_blank"` và `rel="noopener noreferrer"`.
