# Xì dách bảng điểm

App tính điểm xì dách cho ae, chạy trên điện thoại. Phát triển bởi **Phạm Trường Thịnh**.

Mỗi ván bấm thắng, thua, chạy cho từng người. App tính hệ số xì dách, ngũ linh, xì bàng và dằn non, tự đổi cái, quy điểm ra tiền và gợi ý cuối buổi ai chuyển cho ai. Tab Phòng cho ae nhập số phòng để xem bảng điểm chung trên điện thoại của mình.

## Đưa lên GitHub Pages

1. Tạo repo mới, ví dụ `xidach`, để Public.
2. Upload ba file: `index.html`, `README.md`, `database.rules.json`.
3. Vào Settings, mục Pages, Branch chọn `main`, bấm Save.
4. Đợi 1–2 phút là có link `tenban.github.io/xidach`.

Tới đây app đã chạy được, chỉ có tab Phòng là chưa dùng được. Muốn bật Phòng thì làm tiếp phần dưới.

## Bật tab Phòng (Firebase, miễn phí)

1. Vào console.firebase.google.com, đăng nhập Google, bấm tạo project mới (tên tùy, ví dụ `xidach`). Google Analytics tắt cũng được.
2. Menu bên trái chọn Build, rồi Realtime Database, bấm Create Database. Location chọn Singapore (asia-southeast1) cho nhanh. Chọn Start in locked mode.
3. Qua tab Rules của Realtime Database, xóa hết nội dung cũ, dán nội dung file `database.rules.json` vào, bấm Publish.
4. Vào Project settings (bánh răng), kéo xuống Your apps, bấm biểu tượng Web `</>`, đặt tên app rồi Register. Firebase hiện ra một đoạn `firebaseConfig = { ... }`.
5. Mở `index.html` trên GitHub, bấm cây bút để sửa. Tìm dòng `window.FB_CONFIG = null;` gần đầu file, thay `null` bằng phần `{ ... }` vừa copy. Ví dụ:

```js
window.FB_CONFIG = {
  apiKey: "AIza...",
  authDomain: "xidach-xxxx.firebaseapp.com",
  databaseURL: "https://xidach-xxxx-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "xidach-xxxx",
  appId: "1:..."
};
```

Phải có dòng `databaseURL`. Nếu đoạn Firebase đưa không có dòng này, copy link ở đầu trang Realtime Database (Data) dán vào.

6. Bấm Commit changes, đợi 1–2 phút rồi mở lại link.

Các khóa trong `firebaseConfig` không phải mật khẩu, để công khai trên GitHub được. Thứ quyết định ai đọc ghi được là phần Rules ở bước 3.

## Lưu ý

- Điểm lưu trên trình duyệt của máy đang bấm. Chơi xong nên vào Cài đặt bấm Copy bản sao lưu.
- Trên GitHub, ai có link cũng mở phòng được (không giống bản trên claude.ai chỉ chủ app mở được). Ae xem bằng số phòng, khỏi cần đăng nhập gì.
- Gói miễn phí của Firebase (Spark) dư sức cho một nhóm bạn chơi.
