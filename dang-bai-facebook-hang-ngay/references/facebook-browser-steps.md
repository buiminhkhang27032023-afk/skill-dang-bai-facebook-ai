# Các bước trình duyệt đã kiểm chứng (Facebook giao diện tiếng Việt, 10/12/2026)

Chạy từng đoạn bằng "eval" (JavaScript trong tab Facebook đã đăng nhập). Không bấm theo tọa độ: kích thước màn hình hay đổi, bấm nhầm từng mở "Chia sẻ lên nhóm".

## 1. Chuyển sang một Page
Mở `https://www.facebook.com/<page_id>` rồi chạy:
```js
(async()=>{const S=ms=>new Promise(r=>setTimeout(r,ms));await S(3000);
const b=[...document.querySelectorAll('[role="button"]')].find(e=>e.innerText.trim()==='Chuyển'&&e.offsetParent);
b.click();await S(2000);
[...document.querySelectorAll('[role="dialog"] [role="button"]')].find(e=>e.innerText.trim()==='Chuyển').click();
return 'switched'})()
```
Mở `facebook.com/` và xem nhãn khung soạn bài ("<Tên Page> ơi, bạn đang nghĩ gì thế?") để chắc đúng Page.

## 2. Quay về trang cá nhân
Menu `[aria-label="Tài khoản, trang cá nhân của bạn"]` → mục "Chuyển sang <tên>" → bấm "Chuyển" trong hộp thoại.

## 3. Soạn bài nền đỏ
1. Bấm nút khung soạn "…ơi, bạn đang nghĩ gì thế?".
2. Chạy:
```js
(async()=>{const S=ms=>new Promise(r=>setTimeout(r,ms));await S(3000);
const HOOK="<hook dưới 130 ký tự, kết bằng 👇>";
const tb=[...document.querySelectorAll('div[role="textbox"][contenteditable="true"]')].find(e=>e.offsetParent);
tb.focus();const dt=new DataTransfer();dt.setData('text/plain',HOOK);
tb.dispatchEvent(new ClipboardEvent('paste',{clipboardData:dt,bubbles:true}));await S(1500);
document.querySelector('[aria-label="Hiện các lựa chọn phông nền"]').click();await S(1500);
document.querySelector('[aria-label="Màu đỏ thuần nhất, phông nền 2"]').click();
return 'ok'})()
```
3. **Kiểm tra trước khi Đăng**: không chọn "Nhận tin nhắn" / WhatsApp / cuộc gọi, "Chia sẻ lên nhóm" để Tắt. Nếu khung soạn có nút "Tiếp" → sang "Cài đặt bài viết", kiểm tra lại ở đó. Facebook tự bỏ nền màu khi có nút hành động (lỗi thật ngày 10/12/2026: bài thành chữ trơn + nút "Gửi tin nhắn").
4. Bấm Đăng bằng chữ:
```js
[...document.querySelectorAll('[role="button"]')].find(e=>e.innerText.trim()==='Đăng'&&e.offsetParent).click()
```

## 4. Lấy link bài
- Page: `https://business.facebook.com/latest/posts/published_posts?asset_id=<asset_id>` → đọc aria-label ô chọn "Chọn mục có ID …" → link `https://www.facebook.com/<page_id>/posts/<post_id>`.
- Trang cá nhân: rê chuột lên mốc "Vừa xong", rồi `document.elementFromPoint(x,y).closest('a').href` (link dạng pfbid).

## 5. Kiểm tra sau khi đăng (bắt buộc)
Mở link bài, chụp màn hình: phải thấy khối nền đỏ chữ trắng và KHÔNG có nút "Gửi tin nhắn". Sai → xóa và đăng lại.

## 6. Thả comment đầu
Mở bài, focus `div[role="textbox"][aria-label^="Bình luận"]`, dán nội dung bằng ClipboardEvent như bước 3, rồi nhấn Enter. Comment gồm: link chính thức, các ý 1️⃣…, "Cách dùng", "Câu lệnh mẫu (mình gợi ý, không phải của <hãng>)".

## 7. Xóa bài
Bấm `[aria-label="Hành động đối với bài viết này của <Tên Page>"]` → mục "Xóa bài viết" → nút "Xóa" trong hộp thoại.
