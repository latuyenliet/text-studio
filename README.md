# Vietnamese Text Studio

**A lightweight, browser-based Unicode text formatter for Vietnamese social media posts.**

- **Website:** https://latuyenliet.github.io/text-studio/
- **Custom short URL:** https://text.qtdliennghia.com (Cloudflare redirect)
- **Repository:** https://github.com/latuyenliet/text-studio
- **Interface:** Vietnamese
- **Technology:** Standalone HTML, CSS and JavaScript. No backend or build framework is required.

## Tiếng Việt

Vietnamese Text Studio là công cụ soạn thảo và định dạng văn bản tiếng Việt bằng ký tự Unicode, phù hợp để tạo tiêu đề và nội dung nổi bật khi đăng lên mạng xã hội.

### Tính năng

- Soạn thảo trực tiếp, hiển thị số ký tự, số dòng và số thứ tự dòng.
- Áp dụng nhiều kiểu chữ Unicode như đậm, nghiêng, sans-serif, chữ viết tay, Fraktur, viền kép, small caps và các kiểu trang trí.
- Định dạng vùng đang chọn hoặc toàn bộ dòng hiện tại.
- Smart Format nhận diện tiêu đề và đề mục để làm nổi bật, đồng thời giữ nguyên phần nội dung thông thường.
- Hoàn tác và làm lại (Undo / Redo).
- Nhận diện định dạng Bold, Italic, Underline và Strikethrough khi dán nội dung có metadata định dạng HTML/RTF rõ ràng.
- Sao chép kết quả để sử dụng trên Facebook và các ứng dụng khác.

### Phím tắt

| Phím | Tác dụng |
| --- | --- |
| `Shift + ↓` hoặc `Ctrl + ↓` | Chuyển tiến qua các kiểu định dạng |
| `Shift + ↑` hoặc `Ctrl + ↑` | Chuyển lùi qua các kiểu định dạng |
| `Ctrl + Z` | Hoàn tác |
| `Ctrl + Y` hoặc `Ctrl + Shift + Z` | Làm lại |

Khi bắt đầu chu kỳ bằng phím mũi tên xuống, kiểu đầu tiên là **Đậm**. Bắt đầu bằng mũi tên lên sẽ chọn **Văn bản thường**.

### Quyền riêng tư và giới hạn

- Toàn bộ xử lý văn bản diễn ra cục bộ trong trình duyệt.
- Nội dung nhập hoặc dán không được gửi lên máy chủ.
- Ứng dụng không yêu cầu tài khoản, API hay cơ sở dữ liệu.
- Chữ tiếng Việt được xử lý theo cụm Unicode để giữ dấu. Ký tự `đ/Đ` được giữ nguyên ở các kiểu chữ toán học vì Unicode không có đầy đủ ký tự tương ứng.
- Kết quả là văn bản Unicode. Khả năng hiển thị phụ thuộc font chữ và ứng dụng nhận văn bản; một số kiểu chữ trang trí có thể không được hỗ trợ đồng đều trên mọi thiết bị.

### Chạy trên máy tính

Ứng dụng được lưu thành các phần Base64 của tệp HTML đã nén trong thư mục `src/`. Có thể ghép và giải nén bằng Git Bash:

```bash
cat src/app.html.gz.b64.part-* | base64 -d > app.html.gz
gzip -dc app.html.gz > index.html
```

Mở `index.html` bằng trình duyệt hiện đại. Không cần cài đặt hoặc build.

## English

Vietnamese Text Studio is a lightweight editor that applies Unicode text styles to Vietnamese content, making headings and selected text stand out in social media posts.

### Features

- In-browser editor with character count, line count and line numbers.
- Unicode styles including bold, italic, sans-serif, script, Fraktur, double-struck, small caps and decorative variants.
- Apply formatting to the current selection or the current line.
- Smart Format detects likely titles and section headings while preserving normal body text.
- Undo and redo.
- Detects explicit Bold, Italic, Underline and Strikethrough metadata when pasting rich HTML/RTF clipboard content.
- Copy formatted text for use on Facebook and other applications.

### Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Shift + ↓` or `Ctrl + ↓` | Cycle forward through formatting styles |
| `Shift + ↑` or `Ctrl + ↑` | Cycle backward through formatting styles |
| `Ctrl + Z` | Undo |
| `Ctrl + Y` or `Ctrl + Shift + Z` | Redo |

The first downward step applies **Bold**. Starting upward selects **Normal text**.

### Privacy and limitations

- All text processing runs locally in the browser.
- Text entered or pasted into the editor is not uploaded to a server.
- No account, API or database is required.
- Vietnamese text is processed as Unicode grapheme clusters to preserve diacritics. The letters `đ/Đ` remain unchanged in mathematical text styles because Unicode does not provide a complete matching set.
- Output is Unicode text. Rendering depends on the fonts and applications used by the recipient; decorative glyphs may not be supported consistently across devices.

### Run locally

The compressed HTML source is stored as Base64 parts in `src/`. With Git Bash, combine and extract it:

```bash
cat src/app.html.gz.b64.part-* | base64 -d > app.html.gz
gzip -dc app.html.gz > index.html
```

Open `index.html` in a modern browser. No installation or build step is required.

---

## Deployment

GitHub Actions combines and decompresses the source, then publishes `index.html` to GitHub Pages on pushes to `main`.

- GitHub Pages URL: https://latuyenliet.github.io/text-studio/
- Optional short URL: https://text.qtdliennghia.com

The short URL is intended to use a Cloudflare Redirect Rule to forward visitors to the GitHub Pages URL. It is not configured as a GitHub Pages custom domain. In Cloudflare, proxy the `text` CNAME record and create a redirect from `https://text.qtdliennghia.com/*` to `https://latuyenliet.github.io/text-studio/${1}`.

In **Repository Settings → Pages**, set **Build and deployment → Source** to **GitHub Actions**. No custom domain needs to be entered in GitHub Pages for the redirect approach.

## License

No license has been added. Unless a license is specified, the source remains subject to the repository owner's copyright.
