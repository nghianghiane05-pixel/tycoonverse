# TycoonVerse 3.0 – giao diện thành phố mới

Bản giao diện web ưu tiên iPhone, phong cách thành phố isometric, dùng Supabase hiện có.

## Đưa lên website hiện tại
1. Giải nén ZIP.
2. Trong GitHub repo `nghianghiane05-pixel/tycoonverse`, thay nội dung `index.html` bằng file `index.html` trong thư mục này.
3. Commit thay đổi. Cloudflare Worker cần được cấu hình lấy mã nguồn mới từ repo hoặc redeploy theo cách bạn đã triển khai lần trước.

## Lưu ý
- Dùng Supabase URL và publishable key hiện tại; publishable key được phép đặt ở frontend.
- Dùng bảng `profiles`, `cities`, `businesses` và RPC `build_business`, `collect_income`, `upgrade_business` đã tạo trước đó.
- Đăng nhập/đăng ký, tạo thành phố, đọc công trình, thu nhập, nâng cấp và realtime phụ thuộc RLS/policies và RPC hiện có.
- Multiplayer đồng bộ di chuyển nhân vật, chat và giao dịch người chơi chưa được triển khai trong bản này.
