# Hướng dẫn làm và gửi thiệp cưới online

## 1. Mở dự án bằng VS Code
1. Mở VS Code → **File → Open Folder…** → chọn thư mục `D:\THIEP CUOI`.
2. Vào Extensions (Ctrl+Shift+X), cài **Live Server** (của Ritwick Dey).
3. Chuột phải vào `index.html` → **Open with Live Server**. Thiệp mở trên trình duyệt và tự tải lại mỗi khi bạn lưu file.
   - Xem trên điện thoại: nhấn F12 → biểu tượng điện thoại (Toggle device toolbar).

## 2. Sửa nội dung
Mở `index.html`, kéo xuống gần cuối file, tìm khối `const CONFIG = { ... }`. Mọi thông tin đều nằm ở đó:
- `theme`: con dấu/tông mặc định trên phong bì — `"xanh"` (trắng xanh lá), `"nau"` (hồng nâu) hoặc `"do"` (đỏ rượu vang trắng). Khách vẫn tự chọn 1 trong 3 con dấu để mở thiệp.
- `monogram`: chữ in trên con dấu sáp (mặc định `H&L`)
- tên cô dâu chú rể, bố mẹ, lời ngỏ, ngày giờ, ngày âm lịch, địa điểm, số tài khoản
- `mapUrl`: mở Google Maps → tìm nhà hàng → **Chia sẻ** → **Sao chép đường liên kết** → dán vào

Ảnh và nhạc (tên file **không dấu, không khoảng trắng**):
```
anh/bia.jpg              ảnh bìa
anh/1.jpg ... anh/6.jpg  album
anh/qr-chu-re.png        mã QR ngân hàng chú rể
anh/qr-co-dau.png        mã QR ngân hàng cô dâu
nhac/nhac-nen.mp3        nhạc nền
```
Nên nén ảnh trước khi đưa lên (ví dụ dùng squoosh.app), mỗi ảnh dưới 500KB để thiệp mở nhanh.

## 3. Đưa lên mạng để lấy link

**Trước khi đưa lên:** chuyển 2 file video `snaptik...mp4` ra khỏi thư mục `THIEP CUOI` (file nặng, không cần cho thiệp).

### Cách A: Netlify Drop (dễ nhất, khoảng 1 phút)
1. Vào https://app.netlify.com/drop và đăng nhập (miễn phí).
2. Kéo cả thư mục `THIEP CUOI` thả vào trang.
3. Nhận link dạng `https://ten-ngau-nhien.netlify.app`. Vào **Site configuration → Change site name** để đổi thành link đẹp hơn, ví dụ `an-binh-wedding.netlify.app`.
4. Khi sửa thiệp: vào **Deploys**, kéo thả thư mục lại lần nữa. Link giữ nguyên.

### Cách B: GitHub Pages ngay trong VS Code
1. Cài Git (https://git-scm.com) và có tài khoản GitHub.
2. Trong VS Code, mở tab **Source Control** (Ctrl+Shift+G) → **Publish to GitHub** → chọn **Public repository**.
3. Trên GitHub, mở repo vừa tạo → **Settings → Pages** → Source: **Deploy from a branch**, Branch: `main` / `(root)` → **Save**.
4. Khoảng 1–2 phút sau có link `https://<tên-github>.github.io/<tên-repo>/`.
5. Khi sửa thiệp: Source Control → ghi chú → **Commit** → **Sync Changes**. Link tự cập nhật.

## 4. Gửi link riêng cho từng khách
Mở trang **`tao-link.html`** (sau khi đưa lên mạng: `https://<link-thiệp>/tao-link.html`):
1. Dán link thiệp của bạn.
2. Nhập danh sách khách, mỗi dòng một người. Có thể ghi thêm tiệc và lời nhắn riêng, cách nhau bằng `|`:
   ```
   Cô Huệ và gia đình | gai | Cháu rất mong cô đến sớm ạ!
   Anh Nam
   Chị Mai và anh Tuấn | trai
   ```
3. Bấm **Tạo link** → mỗi khách có nút *Sao chép link*, *Sao chép kèm lời mời* (dán thẳng vào Zalo/Messenger), *Xem thử*.

Khi khách mở link, thiệp sẽ:
- ghi tên khách trên phong bì và ở dòng "Trân trọng kính mời …"
- hiện lời nhắn riêng (nếu có)
- chỉ hiện đúng tiệc nhà trai / nhà gái mà khách được mời (nếu có chọn)
- điền sẵn tên khách ở Sổ lưu bút

Danh sách bạn nhập được lưu lại trên trình duyệt của bạn để lần sau mở ra vẫn còn.

## 5. (Tuỳ chọn) Gom lời chúc về Google Sheet
Mặc định, khi khách bấm "Gửi lời chúc", điện thoại của khách sẽ mở tin nhắn SMS soạn sẵn gửi tới số `rsvpPhone`. Muốn gom tự động vào bảng tính:
1. Tạo Google Sheet mới → **Tiện ích mở rộng → Apps Script**, dán đoạn sau:
```js
function doPost(e) {
  const p = e.parameter;
  SpreadsheetApp.getActiveSheet().appendRow([p.time, p.name, p.attend, p.guests, p.side, p.wish]);
  return ContentService.createTextOutput("ok");
}
```
2. **Triển khai → Triển khai mới → Loại: Ứng dụng web**. Thực thi với tư cách: *Tôi*; Ai có quyền truy cập: *Bất kỳ ai* → Triển khai → cấp quyền.
3. Sao chép **URL ứng dụng web**, dán vào `rsvpEndpoint: "..."` trong `CONFIG`, rồi đưa thiệp lên lại.
