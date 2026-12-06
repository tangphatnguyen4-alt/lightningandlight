# Phát hành lightningandlight v9.3.0

Thư mục này chứa bản sẵn sàng đưa lên web (1 tệp duy nhất, không cần build gì thêm).

| Tệp | Kích thước | Dùng khi nào |
|---|---|---|
| `index.html` | ~1.22 MB | **Khuyến nghị** — đã minify + obfuscate, khó đọc mã nguồn nhất. |
| `index.min.html` | ~523 KB | Bản minify nhẹ hơn, tải nhanh hơn nhưng mã dễ đọc hơn. |

Cả hai đều giữ nguyên đăng nhập, cờ vua, 128 công cụ, Online, Guard, Studio + AI, Media Studio,
nhạc, nhân vật 2D/3D/4D và 11 game.

---

## Có gì mới ở v9.3

- **Nhân vật vẽ lại hoàn toàn**: avatar vector mượt, đầu tóc và mặt có khối sáng/tối, tay chân tròn, phụ kiện ôm đúng cơ thể — không còn các khối vuông thô.
- **2D / 3D / 4D rõ khác biệt**: 2D phẳng sạch; 3D có lớp đùn dày 12 px và nghiêng nhẹ; 4D thêm vệt chuyển động, vòng năng lượng và hạt sáng xoay chậm.
- **Ảnh thu nhỏ trong Hồ sơ/Studio** đã co đúng tỉ lệ, không còn bị cắt đầu/chân.
- **Nhãn tiếng Việt đầy đủ**: sửa các ô chọn từng hiện chữ tiếng Anh (`short`, `smile`, `cap`, `cape`, `shadow`…), dịch thêm Kilt, Jetpack, Headphone, Vest.
- **Sửa lỗi chữ**: “Nhiều lượt thích”, “hài hòa”, tiêu đề “Nhân vật 2D / 3D / 4D” thống nhất toàn app.
- **Tủ đồ mở rộng**: 10 kiểu áo, 6 kiểu quần/váy, 7 món cổ, 8 món cầm tay, 5 mặt nạ cùng mũ, tóc, kính, lưng, hào quang, thú cưng — vẫn hiển thị "5.150+ vật phẩm".
- **8 bộ phối đồ nhanh**: Chiến binh, Học sinh, Ninja, Hoàng gia, Phi hành gia, Áo dài, Nhạc sĩ, Pháp sư.
- **Studio + AI gộp một màn hình**: dựng map, chạy Luau và nhờ AI ngay trong Studio.
- **Mô hình cộng đồng**: tải lên JSON/OBJ/LAL, xuất map và đăng mô hình (lọc nội dung, 15 xu/lần).
- **Media Studio**: đăng video YouTube/TikTok/Vimeo/MP4, bình luận có lọc, trình dựng timeline kiểu CapCut (xuất WebM).
- **Nhạc hợp lệ**: 3 bản nhạc tự tạo, nhập link YouTube/TikTok/Suno/Zing/SoundCloud/Spotify, tải nhạc của bạn (≤4 MB), chấm rủi ro bản quyền.
- **Thêm game đa thể loại**: Pong, Flappy, Memory, Minesweeper, Tic-Tac-Toe, Breakout, Simon, đua xe… kèm bộ lọc thể loại.
- **Roblox Plus**: gói thành viên mua bằng xu — +15% XP, quà 60 xu/ngày, 8 quảng cáo/ngày, huy hiệu Plus.
- **Kinh tế cân bằng**: giới hạn 6–8 quảng cáo/ngày, thưởng 40–50 xu, nghỉ 45 giây.
- **10 danh hiệu ẩn + kết thúc đặc biệt**, hướng dẫn tương tác (tour 9 bước).
- **Kiểm duyệt nâng cao**: lọc leetspeak, link rút gọn, spam, viết hoa toàn bộ; tạm khoá chat khi tái phạm.

---

## Cách 1 — GitHub Pages (miễn phí, vĩnh viễn) ⭐

Bạn đã có repo `tangphatnguyen4-alt/lighninganglight` và trang
`https://tangphatnguyen4-alt.github.io/lighninganglight/` (hiện đang chạy bản cũ v7).

1. Mở https://github.com/tangphatnguyen4-alt/lighninganglight/upload/main
2. Kéo tệp `publish/index.html` vào trang (hoặc **choose your files**).
3. GitHub hỏi ghi đè `index.html` → chọn **Replace / Commit changes**.
4. Đợi 1–2 phút, mở lại link Pages và nhấn `Ctrl + F5`.

> Lưu ý: phải đăng nhập GitHub trước. Nếu chưa đăng nhập, trang upload sẽ chuyển sang trang login.

## Cách 2 — Cloudflare Pages (miễn phí, băng thông không giới hạn)

1. Tạo tài khoản miễn phí tại https://dash.cloudflare.com
2. **Workers & Pages → Create → Pages → Upload assets**
3. Kéo cả thư mục `publish` (đổi tên thành `lal` nếu muốn) → **Deploy**.
4. Nhận link dạng `https://lal.pages.dev`, có thể gắn tên miền riêng sau.

Ưu điểm: không giới hạn băng thông, tải nhanh ở Việt Nam, không cần git.
Nhược điểm: vẫn cần tài khoản Cloudflare (mọi host miễn phí đều cần tài khoản để giữ link lâu dài).

## Cách 3 — Netlify Drop (nhanh nhất)

1. Mở https://app.netlify.com/drop
2. Kéo thư mục `publish` vào.
3. Đăng nhập/đăng ký để giữ link vĩnh viễn (link tạm sẽ hết hạn nếu không claim).

---

## Bảo vệ mã nguồn

- Bản `index.html` đã được **obfuscate** (đổi tên biến, mã hoá chuỗi) nên gần như không thể đọc lại logic gốc.
- Module **Guard** trong app chặn chuột phải, F12, Ctrl+U/S, Ctrl+Shift+I/J/C và hiện màn hình cảnh báo khi phát hiện DevTools.
- Không có cách nào ẩn 100% mã của một trang HTML tĩnh — bản obfuscate + Guard là mức bảo vệ thực tế cao nhất.
- **Không** đăng bản `index.html` gốc ở thư mục dự án lên GitHub; chỉ đăng tệp trong `publish/`.
