# Pham Hong Chang My · Business Analyst Portfolio

Portfolio tĩnh bằng HTML, CSS và JavaScript. Nội dung đã đối chiếu với bản **Business Analyst CV - Pham Hong Chang My**. Website có hai trang, dùng chung stylesheet, JavaScript, favicon và ảnh gốc. Tất cả tệp trình duyệt cần tải nằm trong `public/`.

## Xem trên máy

Giải nén ZIP. Để xem nhanh, mở `public/index.html` bằng trình duyệt. Để thử đúng đường dẫn như khi triển khai, mở terminal trong thư mục chứa `vercel.json`, rồi chạy một trong các lệnh sau nếu máy đã có Python 3.

| Máy | Lệnh |
| --- | --- |
| Windows | `py -m http.server 8000 --bind 127.0.0.1 --directory public` |
| macOS / Linux | `python3 -m http.server 8000 --bind 127.0.0.1 --directory public` |

Mở [trang chủ](http://localhost:8000/) hoặc [HiTalent case study](http://localhost:8000/projects/hitalent/). Nhấn Ctrl+C trong terminal để dừng. Với chế độ mở file trực tiếp, trình duyệt có thể hạn chế clipboard hoặc lưu lựa chọn giao diện. Chạy qua localhost cho trải nghiệm gần với website online hơn.

## Cấu trúc ở cấp gốc

| Tệp hoặc thư mục | Vai trò |
| --- | --- |
| `public/index.html` | Trang chủ, đã chứa đầy đủ nội dung CV trong HTML |
| `public/projects/hitalent/index.html` | Trang phân tích HiTalent |
| `public/assets/styles.css` | Bố cục, kiểu chữ, màu, responsive và giao diện sáng/tối |
| `public/assets/site.js`, `public/assets/theme-init.js` | Điều hướng, menu, tương tác và khôi phục theme |
| `public/assets/favicon.svg` | Biểu tượng trang |
| `public/assets/images/` | Chân dung và ảnh HiTalent, Sân Vui, Giúp việc nhanh |
| `src/content.json` | Nội dung để biên tập |
| `scripts/build.mjs` | Công cụ tùy chọn để tạo lại hai trang HTML sau khi biên tập |
| `vercel.json` | Xuất bản tĩnh thư mục public |
| `.gitignore` | Các tệp máy cá nhân và công cụ được bỏ qua khi commit |
| `DEPLOYMENT-QA.txt` | Kết quả kiểm tra bản bàn giao |
| `README.md` | Hướng dẫn này |

## Sao lưu và cập nhật GitHub

1. Trên GitHub, mở repository **myphamnikrow1410-ship-it/portfolio-website-changmy2**, chọn nhánh **main**, rồi chọn **Code → Download ZIP**. Lưu bản sao của commit hiện tại vào một thư mục riêng.
2. Dùng **GitHub Desktop → File → Clone repository** để tạo một bản làm việc sạch trên máy, hoặc dùng bản clone hiện tại nếu không còn chỉnh sửa chưa lưu. Chọn nhánh **main** rồi **Fetch origin / Pull origin**. Có thể tạo thêm nhánh backup từ commit này nếu muốn giữ mốc khôi phục trên GitHub.
3. Trong thư mục bản clone, dọn các bản cũ sau nếu có. Hai trang và tám tài nguyên của website hiện nằm trong `public/`; các bản ở gốc từng trùng với chúng. Giữ thư mục `.git/` và các file riêng khác của bạn.

   - `index.html`, `projects/hitalent/index.html`
   - `assets/favicon.svg`, `assets/styles.css`, `assets/site.js`, `assets/theme-init.js`
   - `assets/images/portrait.webp`, `assets/images/hitalent.webp`, `assets/images/san-vui.webp`, `assets/images/giup-viec-nhanh.webp`
   - `scripts/prepare-public.mjs`, `package.json` cũ chỉ chứa metadata, `.nojekyll`, `QA-results.txt` cũ

4. Giải nén **Chang_My_Portfolio_Final_Refinements.zip** vào thư mục bản clone, cho phép ghi đè các tệp trùng đường dẫn. Kiểm tra `vercel.json` đứng **cùng cấp** với `public/`, `src/`, `scripts/` và `.gitignore`. Kiểm tra có cả `public/index.html` và `public/projects/hitalent/index.html`.
5. Trong GitHub Desktop, rà danh sách **Changes**, chọn **Commit to main**, sau đó **Push origin**. Nếu repository bảo vệ nhánh main, commit trên một nhánh mới, push và merge pull request vào main. Khi dùng dòng lệnh, chạy các lệnh sau tại thư mục bản clone đã cập nhật:

   ```sh
   git status --short
   git add -A
   git diff --cached --stat
   git commit -m "Sync portfolio with 2026 BA CV and publish static pages"
   git push origin main
   ```

## Triển khai Vercel

| Thiết lập | Giá trị |
| --- | --- |
| Git Repository | myphamnikrow1410-ship-it/portfolio-website-changmy2 |
| Nhánh production | main |
| Root Directory | Gốc repository, nơi có vercel.json |
| Framework Preset | Other |
| Output Directory | public |
| Build Command | Để trống |
| Install Command | Để trống |

1. Mở project đang dùng trên Vercel. Trong **Settings → Build and Deployment**, kiểm tra các giá trị trên. Xóa lệnh cũ như `npm run build:deploy` nếu dashboard còn ghi đè. File `vercel.json` đã khai báo output và hai lệnh rỗng. Nếu tạo mới, chọn **Add New → Project** rồi import cùng repository.
2. Mở **Deployments** và chọn deployment có **đúng commit vừa push**. Vercel thường tự chạy sau khi push. Nếu cần chạy lại thủ công, chọn **Redeploy** trên deployment của đúng commit đó. Deploy lại một commit cũ sẽ đưa nội dung cũ trở lại. Nếu chỉ có bản cũ, tạo deployment từ nhánh main hoặc commit mới.
3. Sau khi trạng thái là **Ready**, mở **Production URL** của project trong cửa sổ riêng tư. Kiểm tra trang chủ tại `/`, rồi mở trực tiếp `/projects/hitalent/` để kiểm tra trang HiTalent case study. Dùng **Back to Projects** để trở về đúng mục. Kiểm tra sáu mục menu, theme, ảnh trong ba accordion, điểm TOEIC, liên kết email và điện thoại. Nếu cần chia sẻ công khai, thử lại URL production từ trình duyệt chưa đăng nhập.
4. Nếu kiểm tra deployment log, bản bàn giao này không cần npm hoặc Node để phục vụ website. Không khai báo npm cache, engine hoặc script build trên Vercel. Nếu còn một cảnh báo liên quan đến cache-dir, kiểm tra biến môi trường và các thiết lập của chính project Vercel. Website triển khai từ các tệp đã commit.

## Biên tập nội dung về sau

Chỉnh `src/content.json`, rồi tại gốc dự án chạy `node scripts/build.mjs` với Node.js có sẵn trên máy (đã thử bằng Node 24). Công cụ chỉ dùng module tích hợp của Node, đọc ảnh từ `public/assets/` và ghi trực tiếp hai trang HTML vào `public/`. Commit cả dữ liệu lẫn HTML được tạo. Khi chỉ cập nhật CSS, JavaScript hoặc ảnh, chỉnh trực tiếp trong `public/assets/`. Bản ZIP đã có sẵn HTML hoàn chỉnh.

Trong case study HiTalent, nút **View** của User Story Map, ERD, BPMN AS-IS, BPMN TO-BE, SRS và UI mockups dẫn tới đúng mục trên website HiTalent. Các tài liệu này do website dự án lưu trữ. Các mục Use Cases, User Flows và State Diagrams giữ tên và số lượng; CV và dự án không cung cấp liên kết độc lập đã xác minh cho từng mục đó. Các URL dự án, portfolio, chứng chỉ và TOEIC lấy từ PDF. Quyền truy cập tài liệu do dịch vụ sở hữu liên kết quản lý.
