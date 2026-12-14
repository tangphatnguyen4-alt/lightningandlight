# lightningandlight v9.22

Bản web tĩnh 1 file, chạy trực tiếp trên trình duyệt (GitHub Pages được).

## Điểm mới v9.22
- **Trạm Nâng Cấp & Đề Xuất:** nằm trong 🏛️ Quảng trường. Bạn có thể ủng hộ/y bỏ phiếu, thêm ý tưởng của riêng mình, chọn 1 ý làm ưu tiên và ghi chú riêng cho Gemini.
- **Yêu cầu Gemini có sẵn:** nút 📜 trên thanh trên cùng hoặc nút “Tạo yêu cầu Gemini” trong trạm. Hộp hiện toàn bộ prompt, tự copy vào clipboard và có nút copy lại.
- **Lệnh “ok” trong Trợ lý AI:** khi gõ `ok`, `ok nâng cấp` hoặc `OK nha`, trợ lý hiểu ngầm là bạn muốn nâng cấp file, thêm tính năng, đề xuất tính năng và gửi lại bản hoàn chỉnh; hộp yêu cầu Gemini mở ngay.
- **Lối tắt khác:** `ok + <tên tính năng>` ưu tiên tính năng đó; `ok deploy` = làm xong rồi hỏi đẩy GitHub Pages; `đề xuất` chỉ liệt kê ý tưởng; `giữ bản cũ` không xoá bản Desktop cũ.
- **Roadmap 10 ý đã có sẵn:** cờ giải trí mỗi ngày, giải knock-out 8 người, UNO/Mặt Trời/Meme thật, voice room, avatar 3D trong sảnh, Boss tầng 6, season pass, cờ đêm theo Boss, video highlight từ PGN, trợ lý nhớ hội thoại.
- Kế thừa v9.21: Boss Cờ Vua 5 tầng, bot biết thoại, Bullet/Blitz/Rapid, Accuracy%, Elo, nhạc Boss, Quảng Trường, phòng nhóm 6 ký tự, trợ lý AI tĩnh.
- Kế thừa v9.20/v9.19 và toàn bộ hệ thống cũ (tài khoản, admin ẩn, kiểm duyệt, ntfy/WebRTC, Studio+AI, Roblox Plus, kinh tế, danh hiệu, video/comment/editor, nhạc, 21 game, hướng dẫn, chess lab, nhân vật 2D/3D/4D).

## File trong bản phát hành
- `lightningandlight.html` — app chính, một file self-contained.
- `YEU_CAU_GEMINI.md` / `YEU_CAU_GEMINI.txt` — yêu cầu để dán cho Gemini ngày mai; sau đó bạn chỉ cần nói `ok`.
- `README.md`, `README.txt`, `SHA256.txt`.
- ZIP chứa đủ các file trên.

## Chạy
- Mở `share/lightningandlight.html` bằng trình duyệt (hoặc dùng file trong ZIP).

## Lưu ý
- Dữ liệu lưu cục bộ trong trình duyệt (localStorage), key chính `lal_state_v6` được giữ nguyên, tương thích bản cũ.
- Key mới v9.22: `lal_feature_ideas_v1`, `lal_handoff_custom_v1`, `lal_seen_v922`.
- Không có backend thật/OAuth/VPN/CCCD/xác minh khuôn mặt/anti-tamper tuyệt đối (bản tĩnh).

## Kiểm tra nhanh (v9.22)
- 2 script blocks, `node --check` OK.
- 21 game builtin, 17 view (Quảng trường vẫn tạo động khi load).
- 0 lỗi console khi smoke test; đã thử vote/chọn ý, thêm ý tưởng, ghi chú, mở hộp Gemini, gõ `ok` trong trợ lý, vào lại Boss.
- SHA-256 HTML: `214974fdfb83edcbd73e81a373b4e1290b43c48c45088cff97cd077582b0644a`
- SHA-256 ZIP: `a3b7aca0f0c9cd50031d1771927ee125c23a29cc250cb5019ea78a4c5657e38c`
- Kích thước HTML: `862088 bytes` · ZIP: `253898 bytes`
