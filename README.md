# lightningandlight v9.23

Bản web tĩnh 1 file, chạy trực tiếp trên trình duyệt (GitHub Pages được).

## Điểm mới v9.23
- **🧩 Cờ giải trí hôm nay:** thế cờ mate-in-1 nạp sẵn trong 🏛️ Quảng trường. Có Elo riêng, chuỗi ngày (`streak`), thưởng 60 xu và tự gợi ý sau 2 nước sai. Mỗi ngày một thế cờ, dữ liệu lưu riêng.
- **👹 Boss 6 bí mật:** mở sau khi clear 5 tầng Boss (hoặc lên ngôi) rồi nhập mã ẩn trong bàn cờ. Đấu Bullet 1+1 với Hắc Diện Ẩn, thưởng +400 xu, Boss Elo +200 và lưu vào tiến trình Boss.
- **🤖 Trợ lý nhớ hội thoại:** lưu 20 lượt gần nhất, tự gợi ý theo tiến độ Boss/Cờ giải trí khi bạn hỏi «gợi ý», «nhớ lại», «lịch sử».
- **Prompt Gemini tự cập nhật:** trong app tự đổi v9.22 → v9.23, bỏ 3 ý vừa làm khỏi roadmap và trong danh sách ý tưởng. File hướng dẫn riêng cũng đã cập nhật theo v9.23 (bản sau là v9.24).
- Kế thừa v9.22: Trạm Nâng Cấp & Đề Xuất, yêu cầu Gemini, lệnh `ok` trong Trợ lý AI, lối tắt `ok + tính năng`, `ok deploy`.
- Kế thừa v9.21: Boss Cờ Vua 5 tầng, bot biết thoại, Bullet/Blitz/Rapid, Accuracy%, Elo, nhạc Boss, Quảng Trường, phòng nhóm 6 ký tự.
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
- Key mới v9.23: `lal_chess_secret_v1`, `lal_chess_daily_v1`, `lal_assist_memory_v1`.
- Không có backend thật/OAuth/VPN/CCCD/xác minh khuôn mặt/anti-tamper tuyệt đối (bản tĩnh).

## Kiểm tra nhanh (v9.23)
- 2 script blocks, `node --check` OK.
- 21 game builtin, 17 view (Quảng trường vẫn tạo động khi load).
- 0 lỗi console khi smoke test; đã thử giải cờ hôm nay, mở/khóa Boss 6, thắng Boss 6, hỏi gợi ý trong trợ lý, mở hộp Gemini.
- SHA-256 HTML: `d3f75ca07fc6d1da39767de45e0f652b2673e05cc3a7e5b1ef31104c71b825df`
- Kích thước HTML: `879012 bytes`
