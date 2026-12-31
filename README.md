# METAL FIGHT: ULTIMATE ARENA - web tự cập nhật

## Đưa game lên mạng (làm 1 lần, ~10 phút, miễn phí)
1. Tạo tài khoản tại github.com, bấm **New repository**, đặt tên (vd `metal-fight`), chọn **Public**, tạo.
2. Bấm **uploading an existing file**, kéo cả thư mục `public`, `netlify.toml`, `README.md` vào, bấm **Commit changes**.
3. Thư mục `.github` (Mac/Finder thường ẩn): bấm **Add file > Create new file**, gõ tên `.github/workflows/deploy.yml`, dán nội dung file cùng tên trong gói này, Commit.
4. Vào **Settings > Pages > Source**, chọn **GitHub Actions**.
5. Vào tab **Actions**, đợi lần chạy đầu xanh (~1 phút). Link game: `https://TÊN-GITHUB.github.io/metal-fight/`
6. Link vào nhanh các tài khoản có sẵn: thêm `#vao` cuối link.

## Cập nhật sau này
Thay file `public/index.html` bằng bản mới (Add file > Upload files, cùng tên) rồi Commit. Sau ~1 phút web tự cập nhật.
Người đang chơi sẽ thấy thông báo, game tự tải lại khi họ về menu (tiến trình đã lưu sẵn trong trình duyệt).

## Cách hoạt động
- GitHub Actions dán mã phiên bản (ngày giờ + mã commit) vào `index.html` và `version.json` mỗi lần cập nhật.
- Game kiểm tra `version.json` mỗi 60 giây và khi quay lại tab; khác mã thì tự tải lại.
- Mở file trực tiếp trong máy (không qua http) thì tính năng này tắt.

## Chỗ khác
- Netlify / Cloudflare Pages: kết nối repo, thư mục xuất bản `public`, không cần bước 3-4. `netlify.toml` đã có sẵn.
- Cài như app: trên điện thoại chọn "Thêm vào màn hình chính".

## Nếu game báo lỗi khi mở
Màn hình tải sẽ hiện nguyên nhân bằng chữ đỏ (thư viện 3D không tải được, trình duyệt quá cũ, hoặc lỗi mã kèm tên dòng). Gửi lại đúng dòng chữ đó để sửa nhanh.
Game tự thử 3 nguồn thư viện theo thứ tự: bản đặt sẵn trong web (`vendor/`, do GitHub Actions tải), jsDelivr, unpkg.

## Có gì mới ở bản này
- Hỏi "người mới hay đã biết chơi" khi tạo tài khoản mới hoặc chơi khách lần đầu; người mới được xem Hướng dẫn 11 trang (luật, phím, cảm ứng, tuyệt chiêu, chế độ, triệu hồi, cài đặt, mẹo). Xem lại bất cứ lúc nào ở menu.
- Màn CÀI ĐẶT: đồ họa, âm lượng, rung, cảm ứng.
- Phim triệu hồi mới: sân khấu riêng, trình diễn tuyệt chiêu lên mục tiêu tập; hạng Huyền Thoại tung chiêu hai lần.
- Giao diện đã Việt hóa.

## Ghi chú / hạn chế
- Tài khoản và tiến trình chỉ lưu trong trình duyệt từng máy, không đồng bộ; mật khẩu tài khoản mẫu nằm trong mã nguồn nên không an toàn thật. Muốn tài khoản thật cần máy chủ (đề xuất Supabase).
- Online dùng máy chủ ghép cặp công cộng của PeerJS (miễn phí, đôi lúc chậm/không ổn định) và tải thư viện từ unpkg, phông từ Google Fonts nên cần Internet.
- Chưa thử trên điện thoại thật; 85/100 con quay sinh từ tổ hợp tự động, chiêu thức dùng chung nhiều hiệu ứng.
- Đổi mã phiên bản trong gói này: giữ nguyên chuỗi `__BUILD__`, đừng sửa.
- Trong môi trường thử của tôi không có Internet nên chưa chạy được với three.js thật; đã chạy thật trên Chromium với thư viện 3D giả để kiểm tra giao diện, đăng nhập, luồng tải và báo lỗi.
