# Vietnamese Text Studio

**A lightweight, browser-based Unicode text formatter for Vietnamese social media posts.**

- Website: https://teststudio.qtdliennghia.com
- Repository: https://github.com/latuyenliet/text-studio
- Language: Vietnamese interface
- Runtime: plain HTML, CSS and JavaScript; no framework or backend required

## Tiếng Việt

Vietnamese Text Studio là công cụ soạn thảo và định dạng văn bản tiếng Việt bằng các ký tự Unicode, phù hợp để tạo tiêu đề và nội dung nổi bật khi đăng lên mạng xã hội.

### Tính năng

- Soạn thảo trực tiếp với bộ đếm ký tự, số dòng và số thứ tự dòng.
- Áp dụng nhiều kiểu chữ Unicode: đậm, nghiêng, đậm/nghiêng, sans-serif, chữ viết tay, Fraktur, viền kép, small caps và các kiểu trang trí.
- Định dạng vùng đang chọn hoặc toàn bộ dòng hiện tại.
- Smart Format nhận diện tiêu đề và đề mục để làm nổi bật, đồng thời giữ nguyên phần thân bài.
- Undo / Redo.
- Nhận diện định dạng Bold, Italic, Underline và Strikethrough khi dán nội dung từ clipboard có metadata HTML/RTF tương ứng.
- Sao chép kết quả để dán vào Facebook và các ứng dụng khác.

### Phím tắt

| Phím | Tác dụng |
| --- | --- |
| `Shift + ↓` hoặc `Ctrl + ↓` | Chuyển tiến qua các kiểu định dạng cho vùng đang chọn |
| `Shift + ↑` hoặc `Ctrl + ↑` | Chuyển lùi qua các kiểu định dạng |
| `Ctrl + Z` | Hoàn tác |
| `Ctrl + Y` | Làm lại |
| `Ctrl + Shift + Z` | Làm lại |

Khi bắt đầu chu kỳ bằng phím mũi tên xuống, kiểu đầu tiên là **Đậm**. Bắt đầu bằng mũi tên lên sẽ khôi phục **Văn bản thường**.

### Quyền riêng tư và giới hạn

- Toàn bộ xử lý văn bản diễn ra ngay trong trình duyệt.
- Nội dung bạn nhập hoặc dán không được gửi lên máy chủ.
- Ứng dụng không cần tài khoản, API hay cơ sở dữ liệu.
- Chữ tiếng Việt được xử lý theo cụm Unicode để giữ dấu. Ký tự `đ/Đ` được giữ nguyên ở các kiểu chữ toán học do Unicode không có đủ ký tự tương ứng.
- Kết quả là văn bản Unicode; cách hiển thị phụ thuộc font chữ và ứng dụng nhận văn bản. Một số kiểu chữ trang trí có thể không được mọi thiết bị hỗ trợ như nhau.

### Chạy cục bộ

Mã nguồn ứng dụng được lưu nén tại `src/app.html.gz`. Giải nén tệp này thành `index.html`, sau đó mở bằng trình duyệt hiện đại. Không cần cài đặt hay build ứng dụng.

## English

Vietnamese Text Studio is a lightweight editor that applies Unicode text styles to Vietnamese content, making headings and selected text stand out in social media posts.

### Features

- In-browser text editor with character count, line count and line numbers.
- Unicode styles including bold, italic, bold italic, sans-serif variants, script, Fraktur, double-struck, small caps and decorative marks.
- Apply a style to the current selection or the current line.
- Smart Format detects likely document titles and section headings while leaving body text unchanged.
- Undo and redo.
- Detects explicit Bold, Italic, Underline and Strikethrough metadata when pasting rich text from HTML/RTF clipboard content.
- Copy the formatted result for use on Facebook and other apps.

### Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Shift + ↓` or `Ctrl + ↓` | Cycle forward through styles for the selected text |
| `Shift + ↑` or `Ctrl + ↑` | Cycle backward through styles |
| `Ctrl + Z` | Undo |
| `Ctrl + Y` | Redo |
| `Ctrl + Shift + Z` | Redo |

The first downward step applies **Bold**. Starting upward restores **Normal text**.

### Privacy and limitations

- All text processing runs locally in the browser.
- Text entered or pasted into the editor is not uploaded to a server.
- No account, API or database is required.
- Vietnamese text is processed as Unicode grapheme clusters to preserve diacritics. The letters `đ/Đ` remain unchanged in mathematical text styles because Unicode does not provide a complete matching set.
- Output is Unicode text. Rendering depends on the fonts and applications used by the recipient; some decorative glyphs may not be supported consistently across devices.

### Run locally

The application source is stored in compressed form at `src/app.html.gz`. Decompress it to `index.html`, then open it in a modern browser. No application installation or build step is required.

---

## Deployment

GitHub Actions expands the compressed HTML and publishes it through GitHub Pages. The published site uses the custom domain in `CNAME`. DNS must point to GitHub Pages, and **Settings → Pages → Build and deployment → Source** must be set to **GitHub Actions**.

## License

No license has been added. Unless a license is specified, the source remains subject to the repository owner's copyright.
