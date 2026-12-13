# Đoán Từ Gián Điệp 🕵️

Trò chơi suy luận kiểu Undercover / Spyfall, chơi chuyền tay (pass-and-play) trên một thiết bị.
Viết bằng HTML/CSS/JavaScript thuần, không cần cài đặt hay build.

## Chạy
Mở trực tiếp `index.html` bằng trình duyệt (Chrome, Edge, Safari, Firefox).
Muốn chơi trên điện thoại: đưa cả thư mục lên một host tĩnh bất kỳ (GitHub Pages, Netlify...) hoặc chạy
`npx serve .` rồi truy cập qua IP mạng LAN.

## Cấu trúc
| File         | Nội dung |
|--------------|----------|
| `index.html` | Khung 5 màn hình: Cài đặt, Kho từ, Xem từ bí mật, Thảo luận & Bỏ phiếu, Kết quả |
| `style.css`  | Giao diện dark mode phong cách board game, responsive, tối ưu cảm ứng |
| `words.js`   | Kho từ mặc định (194 cặp từ tiếng Việt) |
| `app.js`     | Toàn bộ logic: trạng thái, chia vai, đồng hồ, bỏ phiếu, điều kiện thắng, LocalStorage |

## Luật thắng
- **Dân làng** thắng khi loại hết kẻ gian (Gián điệp + Mr. White).
- **Phe Gián điệp** thắng khi số kẻ gian còn lại ≥ số Dân làng.
- **Mr. White** bị loại được đoán từ của Dân làng; đoán đúng thì thắng ngay (không phân biệt hoa thường, có dấu hay không dấu).

## Dữ liệu lưu trong LocalStorage
- `spyword.settings.v1`: cài đặt và danh sách người chơi
- `spyword.customPairs.v1`: cặp từ do người dùng tự thêm
- `spyword.history.v1`: các cặp từ đã mở. Không cặp nào lặp lại cho tới khi chơi hết kho, khi đó app tự xáo lại từ đầu
- `spyword.game.v1`: ván đang chơi dở, để có thể tiếp tục sau khi tải lại trang
