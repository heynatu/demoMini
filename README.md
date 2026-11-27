# MiniCute

**Tô màu, quét tranh và xem nhân vật sống dậy.** MiniCute là web công khai, miễn phí: in tranh tô màu khổ A4, để bé tô, rồi quét bằng camera hoặc tải ảnh lên. Nhân vật bước ra khỏi trang giấy thành bạn 3D biết nói, nhảy, xoay và làm trò khi bé chạm vào.

- Mở đường dẫn là dùng được ngay: không đăng ký, không tài khoản, không hỏi tên hay email.
- Không quảng cáo, không công cụ thống kê, không gọi tới máy chủ bên ngoài (phông chữ, biểu tượng, thư viện 3D đều đóng gói sẵn).
- Ảnh quét, nhân vật 3D, ảnh chụp và video đều được xử lý ngay trên thiết bị, không gửi lên mạng.
- Camera và thư viện ảnh chỉ mở sau khi chủ thiết bị bấm đồng ý (thu hồi được trong mục Quyền riêng tư), sau đó trình duyệt hỏi thêm một lần nữa.
- Chạy mượt trên laptop, điện thoại và máy tính bảng. Đăng lên **Vercel** hoặc **GitHub Pages** miễn phí, không cần biến môi trường hay khoá bí mật.

## Tính năng

| Mục | Nội dung |
|---|---|
| Thư viện tranh | **227 trang** trong **11 chủ đề**, mỗi chủ đề khoảng 20 tranh từ **Dễ** (nét to, ít chi tiết, hợp mẫu giáo và lớp 1–2) tới **Khó** (nhiều chi tiết, có chú thích kiến thức, hợp lớp 4–5 và THCS), cộng trang "Bé tự sáng tạo". Lọc theo chủ đề và mức độ, ô tìm kiếm (gõ không dấu cũng được), ảnh xem trước chỉ tải khi cuộn tới, xem mẫu đã tô, tải SVG. |
| In A4 | In một hoặc nhiều trang, nhiều bản cho cả lớp, ghi chú tên lớp ở đầu trang, in kèm bản mẫu đã tô. Lưu PDF bằng hộp thoại in của trình duyệt. |
| Quét tranh | Hai chế độ: tranh trong thư viện (tự nhận trang) và bé tự sáng tạo hoặc ảnh bất kỳ (chụp ngay hoặc tải ảnh, cắt bốn góc, tách nền, tô sửa). |
| Nhân vật 3D | Tranh của bé được "thổi phồng" thành thú bông 3D có xương, chuyển động riêng cho từng nhân vật, đứng trên chính trang giấy. Chạm để làm trò, kéo để xoay, chụm hai ngón để phóng to. |
| Lời thoại và nhạc | Mỗi nhân vật có lời chào và màn trình diễn riêng 10 đến 20 giây, phụ đề trong bong bóng, không bao giờ phát chồng tiếng. |
| Thực tế (AR) | Dùng camera làm nền để đặt nhân vật vào khung cảnh thật. |
| Chụp ảnh, quay video | Lưu thẳng vào máy (hoặc mở bảng chia sẻ trên điện thoại). |
| Bộ sưu tập | Lưu tranh đã quét trên chính thiết bị đó (IndexedDB), chơi lại sau. |

## 11 chủ đề

| Chủ đề | Số tranh | Ví dụ |
|---|---|---|
| Động vật thân yêu | 20 | cún, mèo, gấu trúc, sư tử, voi con, nhím |
| Đại dương | 20 | cá heo, sứa, cua, rùa biển, cá lồng đèn, san hô |
| Côn trùng & chim | 20 | bọ rùa, ong, đom đóm, cú mèo, công, đại bàng |
| Khủng long | 20 | T-rex, Stego, Tricera, Ptero, voi ma mút |
| Vũ trụ | 20 | Mặt Trời, các hành tinh, phi hành gia, trạm vũ trụ, chòm sao |
| Phương tiện giao thông | 20 | ô tô, xe buýt, cứu hoả, tàu hoả, trực thăng, tàu ngầm |
| Cây cối & thiên nhiên | 20 | hoa sen, hướng dương, cây tre, cầu vồng, bông tuyết |
| Đồ ăn ngon | 20 | trái cây, bánh mì, trà sữa, pizza, bánh kem |
| Cổ tích & phép thuật | 20 | kỳ lân, rồng con, lâu đài, tiên cá, phượng hoàng |
| Lễ hội & Việt Nam | 20 | đèn ông sao, bánh chưng, nón lá, hoa mai, đầu lân, mâm ngũ quả |
| **Tin học & Khoa học tự nhiên** | 26 | máy tính, chip CPU, mã nhị phân, sơ đồ khối thuật toán, nguyên tử, ADN, mạch điện, hệ Mặt Trời, vòng tuần hoàn nước, quang hợp, tế bào thực vật |

Mỗi tranh có câu "Bạn có biết không?" mà nhân vật đọc lên khi chào, nên vừa tô vừa học. Các tranh mức Khó của chủ đề Tin học & KHTN là sơ đồ có chú thích, bám theo nội dung tiểu học và THCS.

## Quét tranh và nhân vật: chi tiết

| Mục | Nội dung |
|---|---|
| Hai chế độ quét | **Tranh trong thư viện**: camera tự nhận trang; sau khoảng 2,5 giây chưa thấy đủ bốn góc thì nút **Chụp ngay** nhấp nháy, không bao giờ bắt chờ. **Bé tự sáng tạo hoặc ảnh bất kỳ**: hai nút **Chụp ảnh ngay** và **Tải ảnh từ thiết bị**, bỏ qua bước đối chiếu thư viện, đi thẳng tới cắt bốn góc và tách nền. |
| Ảnh đúng chiều | Đọc cờ EXIF Orientation trước khi vẽ lên canvas (tự kiểm tra trình duyệt đã xoay hay chưa để không xoay hai lần). Có nút **Xoay 90°** ở bước cắt góc và bước chỉnh. |
| Cắt bốn góc | Bốn đỉnh luôn được sắp lại theo chiều kim đồng hồ (trên trái, trên phải, dưới phải, dưới trái). Kích thước ảnh ra tính theo độ dài cạnh thật, không ép tỷ lệ. Tự tìm mép tờ giấy (kể cả khi có bóng đổ) hoặc bốn ô vuông đen. |
| Cân bằng trắng cục bộ | Ước lượng màu giấy theo từng vùng (hai mức chi tiết), chỉ làm trắng phần giấy sáng, ít màu; màu vẽ tay giữ nguyên, bóng đổ không bị biến thành mảng đen. |
| Tách nền sạch | Co biên 2,5 %, xoá đường khung thẳng và mảnh vụn dính mép trước khi giữ khối liên thông lớn nhất; đóng lỗ bằng morphological closing; giữ các chi tiết rời đủ lớn. |
| Chống khuyết hình | Tự thêm vùng đệm 4 % quanh khung cắt nếu ảnh còn dữ liệu. Khi nhân vật chạm mép (mép ảnh hoặc mép giấy), tự mở rộng khung 12 % phía đó và vẽ bù: màu soi gương từ chính bức vẽ, viền cùng màu mực, khép tròn. Vùng tranh gốc được khoá nguyên vẹn. Có nút **Bỏ vẽ bù**. |
| Bộ chỉnh lớp tách nền | Cọ **Xoá**, cọ **Giữ**, **Chạm chọn** (bật hoặc tắt cả một mảng màu hay chi tiết rời), **Kéo ảnh**, cỡ cọ, phóng to hoặc thu nhỏ (lăn chuột, chụm hai ngón), **Hoàn tác** và **Làm lại** (Ctrl+Z, Ctrl+Y), **Đặt lại**, **Xem lớp tách nền** trên nền caro. Mặt nạ đã chỉnh được lưu cùng tranh trong bộ sưu tập. |
| Lời thoại và nhạc | Mỗi nhân vật có lời chào và màn trình diễn riêng dài 10 đến 20 giây: lời thoại, hiệu ứng, động tác và nhạc nền riêng (bé tự sáng tạo có nhạc cổ vũ). Nút **Trò chuyện** đổi lần lượt các lời chào. Một bộ điều phối đảm bảo không bao giờ phát chồng tiếng, nhạc tự nhỏ lại khi nhân vật nói, phụ đề hiện trong bong bóng. |
| Giọng đọc | Dùng giọng tiếng Việt cài sẵn trong máy (không gửi dữ liệu đi), cao độ trong trẻo. Máy chưa có giọng tiếng Việt thì nhân vật nói bằng giọng "líu lo" theo đúng dấu thanh và hiện phụ đề. Giọng trực tuyến của trình duyệt chỉ dùng khi bật trong mục Quyền riêng tư (mặc định tắt). |

> Muốn giọng đọc thật: Windows vào **Cài đặt, Thời gian và ngôn ngữ, Giọng nói, Thêm giọng nói, Tiếng Việt**. Android: **Cài đặt, Ngôn ngữ, Chuyển văn bản thành giọng nói**, tải dữ liệu Tiếng Việt. iPhone/iPad: **Cài đặt, Trợ năng, Nội dung được đọc, Giọng nói, Tiếng Việt**.

## Đưa lên web với Vercel

1. Vào **vercel.com**, đăng nhập bằng GitHub.
2. Bấm **Add New**, **Project**, chọn repo **MiniCute**, bấm **Import**.
3. Không cần chỉnh gì: cấu hình đã có trong `vercel.json` (lệnh build `npm run build`, thư mục `dist`). Bấm **Deploy**.
4. Khoảng một phút sau, Vercel cho bạn địa chỉ dạng `https://minicute-xxx.vercel.app`. Mở ra là dùng được, chia sẻ đường dẫn cho mọi người.

Mỗi lần có commit mới trên nhánh `main`, Vercel tự build và cập nhật web.

> Nếu dự án Vercel cũ còn biến `MINICUTE_SECRET` hoặc `MINILAB_SECRET` trong **Settings**, **Environment Variables**, bạn có thể xoá đi: bản công khai không dùng tới nữa.

### Hoặc GitHub Pages

Repo phải ở chế độ **Public**. Vào **Settings**, **Pages**, mục **Source** chọn **GitHub Actions**, rồi vào tab **Actions**, chọn **Deploy MiniCute**, bấm **Run workflow**. Web có địa chỉ `https://<tên-bạn>.github.io/MiniCute/`.

## Chạy trên máy (tuỳ chọn, cho người làm kỹ thuật)

Cần Node.js 20.19 trở lên.

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # kiểm tra bảo mật rồi xuất web tĩnh ra dist/
npm run preview    # build rồi chạy thử bản xuất bản ở http://localhost:4173
```

## In tranh cho học sinh

- Thư viện tranh, chọn tranh, **In A4** (hoặc tick nhiều tranh rồi in một lần).
- Hộp thoại in: khổ **A4**, hướng **dọc**, tỉ lệ **100% / Thực tế**, tắt **Đầu trang và chân trang**.
- Máy in đen trắng dùng tốt. Đừng cắt hay tô lên bốn ô vuông đen và dãy ô nhỏ ở cuối trang.
- Dãy ô nhỏ là mã trang (13 ô, có ô kiểm tra lỗi, đủ cho 511 trang). Tranh in từ bản cũ (dãy 8 ô to) vẫn quét được bình thường.

## Bảo mật và quyền riêng tư

- Web tĩnh hoàn toàn, không có máy chủ riêng, không cơ sở dữ liệu, không lưu gì của người dùng ngoài trình duyệt của họ.
- Trên Vercel có header bảo mật: CSP chỉ cho chạy mã của chính trang (`script-src 'self'`), chặn nhúng iframe, Permissions-Policy chỉ cho camera của chính trang, không gửi Referer. Trên GitHub Pages, CSP được nhúng sẵn trong trang.
- Giọng đọc dùng giọng tiếng Việt cài trong máy. Giọng trực tuyến của trình duyệt chỉ bật khi người dùng tự chọn trong mục Quyền riêng tư.
- `npm run check` (tự chạy trước mỗi build) chặn mọi file có dạng khoá bí mật trước khi lên GitHub.
- Như mọi trang web, Vercel hoặc GitHub có thể ghi nhật ký kỹ thuật của lượt truy cập (ví dụ địa chỉ IP). MiniCute không thêm công cụ nào để đọc hay lưu chúng.

## Cấu trúc thư mục

```
index.html                 trang web
src/app/main.js            điều hướng, tải từng trang khi cần
src/app/pages/             các trang: trang chủ, thư viện, quét, chơi, bộ sưu tập, hướng dẫn, quyền riêng tư
src/app/templates/         nhân vật: 7 nhân vật vẽ tay (characters.js), bộ công cụ vẽ (kit.js),
                           tự gắn xương và chuyển động (rig.js), các gói chủ đề (packs-a/b/c.js)
src/app/print/             trang A4 và in ấn
src/app/scan/              EXIF, nhận góc, nắn ảnh, cân bằng trắng, tách nền, vẽ bù, bộ chỉnh mặt nạ
src/app/three/             nhân vật 3D, sân khấu, âm thanh, nhạc, giọng đọc, lời thoại
src/shared/                giao diện chung, phông chữ, biểu tượng, lưu trữ trên máy
scripts/check-secrets.mjs  chặn lộ khoá trước khi build
.github/workflows/         GitHub Pages (tuỳ chọn)
vercel.json                cấu hình Vercel và header bảo mật
```

## Thêm tranh mới

Cách nhanh nhất: mở một gói chủ đề trong `src/app/templates/packs-a.js`, `packs-b.js` hoặc `packs-c.js`, sao chép một dòng có sẵn rồi đổi `slug`, tên, mức độ (1 Dễ, 2 Vừa, 3 Khó), câu "Bạn có biết không?" và tham số hình (ví dụ `critter({ ear: 'bunny', color: '#ffd1e0' })`). Xương và chuyển động được gắn tự động theo kiểu nhân vật (`walker`, `flyer`, `swimmer`, `vehicle`, `pendulum`...).

Mã trang được đánh tự động theo thứ tự trong `characters.js` (từ 31 trở đi). **Chỉ thêm tranh mới vào cuối gói cuối cùng** (hoặc thêm gói mới vào cuối `GENERATED`), không chèn vào giữa hay đổi thứ tự, để các tờ đã in vẫn quét đúng.

> Dự án trước đây tên MiniLive/MiniLab. Muốn đổi tên repo trên GitHub: **Settings**, **General**, **Repository name** gõ `MiniCute`, bấm **Rename**. Vercel tự theo repo mới; đổi tên dự án Vercel ở **Settings**, **General**, **Project Name** nếu muốn.

## Xử lý sự cố

| Hiện tượng | Cách xử lý |
|---|---|
| Vercel báo `Cannot find module` hoặc thiếu file | Repo thiếu thư mục. Đẩy mã bằng git, hoặc khi tải bằng trình duyệt thì kéo thả cả thư mục (không dùng nút chọn file). |
| Camera không mở | Web phải chạy bằng https. Kiểm tra quyền camera ở biểu tượng ổ khoá cạnh địa chỉ web. |
| Không nhận ra tranh in | Đủ sáng, thấy đủ bốn ô vuông đen, giữ yên máy. Sau 2 đến 3 giây bấm **Chụp ngay** rồi chỉnh bốn góc bằng tay. |
| Nhân vật "líu lo" thay vì nói tiếng Việt | Máy chưa cài giọng đọc tiếng Việt. Cài theo hướng dẫn ở mục chi tiết phía trên, rồi tải lại trang. |
| GitHub Actions báo lỗi ở bước deploy | Chưa bật Settings, Pages, Source: GitHub Actions (chỉ cần nếu dùng GitHub Pages). |

## Giấy phép

Mã nguồn: MIT (xem `LICENSE`). Tranh và nhân vật trong MiniCute là thiết kế gốc. Thành phần bên thứ ba: xem `THIRD_PARTY_NOTICES.md`.
