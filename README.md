# TycoonVerse 3.0

Frontend tĩnh để triển khai trên GitHub Pages hoặc Cloudflare Pages.

## Triển khai
- Đưa `index.html` và `README.md` vào thư mục gốc của repository GitHub.
- Cloudflare Pages: kết nối repository, framework preset `None`, build command để trống, output directory `/` hoặc `.` theo giao diện.

## Lưu ý
- Frontend sử dụng Supabase JS v2 qua CDN và publishable key.
- Không bao giờ đưa `service_role` key vào trình duyệt.
- Các thao tác trò chơi gọi RPC `build_business`, `collect_income`, `upgrade_business`, `sell_business` đã có trên Supabase.
- Cần kiểm thử đăng ký/đăng nhập và các RPC trong dự án trước khi công bố rộng rãi. Multiplayer realtime chưa được triển khai trong bản này.
