# Cafe Website (`cafe-website`)

Website tĩnh HTML5 giới thiệu quán cà phê, thực đơn, câu chuyện quán, thư viện ảnh/gợi ý và thông tin liên hệ, được phát triển và quản lý mã nguồn theo quy trình làm việc nhóm trên Git/GitHub

## Cấu trúc trang chính
- `index.html`: Trang chủ và thanh điều hướng chính
- `about.html`: Câu chuyện quán
- `menu.html` / `menu-items`: Danh sách đồ uống và món ăn
- `gallery.html` / `gallery-tips`: Thư viện hình ảnh và gợi ý trải nghiệm
- `contact.html`: Thông tin liên hệ, chân trang (`<footer>`) và khung giờ mở cửa

## Quy trình quản lý mã nguồn và chất lượng
- Làm việc theo nhánh tính năng và hợp nhất qua "Pull Request (PR)" kết hợp "Peer Review"
- Thực hành xử lý "Merge Conflict" trên `contact.html` khi cập nhật giờ mở cửa
- Thực hành khôi phục trạng thái an toàn bằng "`git revert`" khi phát sinh commit lỗi liên kết điều hướng

## Phiên bản và triển khai
- Phiên bản hiện tại: "`v1.0.0`" (xem chi tiết thay đổi tại `CHANGELOG.md`).
- Website xuất bản (GitHub Pages): `https://khanhngoc287249-bit.github.io/cafe-website/`