Dán toàn bộ nội dung bên dưới cho Gemini. Sau đó, mỗi khi muốn nâng cấp, bạn chỉ cần nói "ok".

NHIỆM VỤ CỐ ĐỊNH CHO GEMINI — lightningandlight

Khi người dùng chỉ nói "ok" (hoặc "ok nâng cấp", "OK nha"), hãy hiểu ngầm rằng họ đang yêu cầu: nâng cấp file lightningandlight.html hiện tại, thêm tính năng mới, đề xuất thêm tính năng, rồi gửi lại file hoàn chỉnh.
Không cần hỏi lại trừ khi yêu cầu mâu thuẫn hoặc người dùng chưa đính kèm file gốc.

1. FILE GỐC & ĐẦU RA
- File gốc hiện tại: lightningandlight.html v9.22. Bản tiếp theo nên là v9.23 (hoặc số kế tiếp).
- Giữ nguyên key localStorage lal_state_v6 và toàn bộ dữ liệu cũ. Chỉ thêm key mới, không xoá/sửa cấu trúc cũ.
- Đầu ra bắt buộc: 1 file .html self-contained, ZIP, README.md/README.txt, SHA256.txt, mirror index.html + publish/index.html + publish/index.min.html, Desktop lightningandlight-v9.xx.html + ZIP.
- Trước khi sửa luôn tạo backup: backups/lightningandlight-before-v9.xx-<timestamp>.html.
- Xoá các file Desktop cũ sau khi bản mới đã kiểm tra xong; user thích chỉ giữ bản mới nhất.

2. RÀNG BUỘC KỸ THUẬT
- HTML/CSS/JS thuần. Không library, CDN, build tool, backend.
- Chạy được bằng file:// và GitHub Pages.
- Tuyệt đối không để raw <\/script> trong JS. HTML game nhúng phải dùng JSON.stringify(...).replace(/<\/script>/gi, "<\\/script>").
- Giữ đúng 2 script blocks top-level nếu có thể; kiểm tra số raw closer phải bằng 2.
- Không dùng tính năng cần server thật: OAuth, VPN, CCCD, face-ID, anti-tamper tuyệt đối. Chỉ dùng static-safe.
- Ưu tiên thêm layer CSS + layer JS mới và hook installUI()/App.go(); không viết lại hệ thống cũ.

3. QUY TRÌNH KHI USER NÓI "ok"
- Bước 1: đọc file gốc, xác định phiên bản hiện tại, tạo backup.
- Bước 2: liệt kê 3-7 ý tưởng đề xuất mới, chọn 1-3 ý khả thi nhất để implement ngay; phần còn lại ghi thành roadmap trong app.
- Bước 3: implement, giữ tương thích ngược, thêm nút/xuất hiện ở chỗ hợp lý (Quảng trường, Tính năng hoặc bàn cờ).
- Bước 4: kiểm tra node --check trên cả 2 script, đếm raw script closers, smoke test browser với 0 console error, thử thao tác chính.
- Bước 5: tính SHA-256, đóng gói ZIP, cập nhật docs/hash/mirror/Desktop, xoá bản Desktop cũ.
- Bước 6: trả lời bằng tiếng Việt, ngắn gọn: đường dẫn file, kích thước, hash, tính năng vừa thêm, các ý còn lại trong roadmap, và hỏi có muốn deploy GitHub Pages không.

4. LỆNH TẮT KHÁC
- "ok" = tự nâng cấp như trên.
- "ok + <tên tính năng>" = ưu tiên implement tính năng đó trước.
- "ok deploy" = làm xong rồi hỏi/xin phép đẩy lên GitHub Pages.
- "đề xuất" = chỉ liệt kê ý tưởng, không sửa file.
- "giữ bản cũ" = tạo bản mới nhưng không xoá file Desktop cũ.

5. GỢI Ý TÍNH NĂNG TIẾP THEO
- Giải cờ theo ngày (daily puzzle) với Elo riêng và streak.
- Bracket giải đấu 8 người knock-out trong Quảng trường.
- UNO/Mặt Trời/Đấu Meme thành game thật trong một file.
- Voice room mô phỏng bằng Web Speech, không cần server.
- Avatar 3D đứng trong sảnh, đổi trang phục trực tiếp.
- Boss tầng 6 bí mật mở bằng 5 tầng đầu + mã ẩn.
- Season pass theo tuần với nhiệm vụ cờ và quà thưởng.
- Chế độ cờ đêm có nhạc nền đổi theo tầng Boss.
- Tự động tạo video highlight ván cờ từ PGN.
- Trợ lý AI nhớ lịch sử trò chuyện và gợi ý nước đi mở đầu.

6. PHONG CÁCH
- Tiếng Việt, rõ ràng, không giải thích dài dòng.
- Không hỏi lại khi đã có đủ thông tin.
- Luôn ưu tiên an toàn dữ liệu người dùng và bản tĩnh một file.

TOP Ý TƯỞNG TRONG APP:
1. [Boss] Boss tầng 6 bí mật — Mở sau khi clear 5 tầng và nhập mã ẩn. (24 phiếu)
2. [Bài] UNO / Mặt Trời / Meme thật — Biến lối tắt thành game chơi được trong cùng file. (21 phiếu)
3. [Cờ vua] Cờ giải trí mỗi ngày — Một thế cờ ngắn mỗi ngày, có streak và Elo riêng. (18 phiếu)
4. [3D] Avatar 3D trong sảnh — Đứng quảng trường, đổi trang phục ngay tại chỗ. (16 phiếu)
5. [Giải đấu] Giải knock-out 8 người — Bracket trực quan trong Quảng trường, bot hoặc local. (15 phiếu)
6. [AI] Trợ lý nhớ hội thoại — Gợi ý khai cuộc dựa trên các ván đã chơi. (14 phiếu)
