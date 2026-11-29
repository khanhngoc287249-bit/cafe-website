# BÁO CÁO DỰ ÁN WEBSITE GÓC CÀ PHÊ NHỎ

## 1. Tổng quan dự án

### 1.1. Giới thiệu

Góc Cà Phê Nhỏ là dự án xây dựng website giới thiệu quán cà phê bằng HTML và CSS. Website cung cấp thông tin về quán, thực đơn, hình ảnh và thông tin liên hệ, đồng thời tích hợp biểu mẫu đặt bàn.

Dự án được thực hiện theo hình thức làm việc nhóm, sử dụng Git và GitHub để quản lý mã nguồn, theo dõi lịch sử thay đổi và phối hợp phát triển.

## 2. Đóng góp của các thành viên
**Phạm Thanh Mai:**
Task được giao:
- Xây dựng Footer và bổ sung thông tin chân trang cho cả 5 trang HTML.
- Hoàn thiện trang Liên hệ (contact.html), bao gồm thông tin liên hệ, bản đồ và biểu mẫu đặt bàn.
- Xây dựng file style.css dùng chung, thiết kế và đồng bộ giao diện cho toàn bộ website.
- Tạo các nhánh tính năng, thực hiện commit và push mã nguồn lên GitHub, tạo Pull Request để tích hợp Footer, trang Liên hệ và giao diện website vào nhánh main. 
- Hỗ trợ hoàn thiện báo cáo tại docs/REPORT.md 
Đóng góp:
- Xây dựng Footer, biểu mẫu liên hệ, file CSS chung và đồng bộ giao diện cho toàn bộ website.

**Lượng Thị Khánh Ngọc:**
Task được giao: 
- Xử lý xung đột hợp nhất trên index.html và contact.html (đồng bộ nội dung trang chủ, khung giờ mở cửa) 
- Kiểm tra lịch sử commit, xác định commit lỗi 83100ec (chore(nav): break menu navigation link for revert exercise), thực hiện hoàn tác bằng git revert, khôi phục liên kết điều hướng menu.html đúng. 
- Cập nhật README.md và CHANGELOG.md cho bản phát hành v1.0.0, gắn/đẩy tag v1.0.0, triển khai website qua GitHub Pages 
- Hỗ trợ hoàn thiện báo cáo tại docs/REPORT.md 
Đóng góp:
- Xây dựng hai trang HTML, xử lý merge conflict, revert commit lỗi, cập nhật tài liệu và triển khai website.

**Nguyễn Tường Nhi:** 
Task được giao:
- Xây dựng và hoàn thiện trang Thực đơn (menu.html), trình bày các món đồ uống và nội dung thực đơn của quán.
- Xây dựng trang Góc ảnh (gallery.html), bổ sung hình ảnh và bố cục phù hợp với chủ đề website.
- Tạo nhánh riêng, thực hiện commit và push các thay đổi lên GitHub, tạo Pull Request để đề xuất tích hợp các trang vào nhánh main.
- Kiểm tra nội dung và liên kết điều hướng giữa các trang.
- Hỗ trợ hoàn thiện báo cáo tại docs/REPORT.md 
Đóng góp:
- Xây dựng nội dung, hình ảnh và bố cục cho trang Thực đơn và Góc ảnh; tham gia quản lý nhánh và Pull Request.

Minh chứng:
- [Danh sách Pull Requests](https://github.com/khanhngoc287249-bit/cafe-website/pulls)
- [Lịch sử commit](https://github.com/khanhngoc287249-bit/cafe-website/commits/main).
- [Danh sách các nhánh](https://github.com/khanhngoc287249-bit/cafe-website/branches).

## 3. Quá trình thực hiện và minh chứng

### Task 1. Setting Up the Repository and Managing Commits
**Công việc đã thực hiện:**
- Tạo repository GitHub, clone về máy và thiết lập Git.
- Xây dựng 5 trang HTML: Trang chủ, Câu chuyện quán, Thực đơn, Góc ảnh và Liên hệ.
- Chuẩn bị các tệp `README.md`, `.gitignore`, `CHANGELOG.md`.
- Các thành viên thực hiện commit, push và quản lý lịch sử thay đổi bằng Git.

**Minh chứng:**
- [Repository GitHub](https://github.com/khanhngoc287249-bit/cafe-website)
- [Lịch sử commit](https://github.com/khanhngoc287249-bit/cafe-website/commits/main).

**Kết quả:** Repository được thiết lập, mã nguồn và tài liệu dự án được quản lý bằng Git.

### Task 2. Working with Branches
**Công việc đã thực hiện:**
- Các thành viên clone repository và tạo nhánh riêng để phát triển từng trang, chức năng.
- Nhóm sử dụng các nhánh tính năng để làm việc độc lập, sau đó đẩy thay đổi lên GitHub.
- Các nhánh được tạo cho Footer, trang Liên hệ, giao diện và những trang nội dung khác.

**Minh chứng:**
- [Danh sách các nhánh](https://github.com/khanhngoc287249-bit/cafe-website/branches).

**Kết quả:** Nhóm phát triển các tính năng trên những nhánh riêng, hạn chế ảnh hưởng trực tiếp đến nhánh `main`.

### Task 3. Collaborating with Pull Requests
**Công việc đã thực hiện:**
- Sử dụng Pull Request để đề xuất và tích hợp các thay đổi vào nhánh `main`.
- Các thành viên tạo PR, xem xét mã nguồn và trao đổi góp ý trước khi hợp nhất.
- Nhóm theo dõi trạng thái PR và lịch sử tích hợp trên GitHub.

**Minh chứng:**
- [Danh sách Pull Requests](https://github.com/khanhngoc287249-bit/cafe-website/pulls).## 3. Quá trình thực hiện và minh chứng (Implementation and Evidence)

### Task 1. Setting Up the Repository and Managing Commits
**Công việc đã thực hiện:**
- Tạo repository GitHub, clone về máy và thiết lập Git.
- Xây dựng 5 trang HTML: Trang chủ, Câu chuyện quán, Thực đơn, Góc ảnh và Liên hệ.
- Chuẩn bị các tệp `README.md`, `.gitignore`, `CHANGELOG.md`.
- Các thành viên thực hiện commit, push và quản lý lịch sử thay đổi bằng Git.

**Minh chứng:**
- [Repository GitHub](https://github.com/khanhngoc287249-bit/cafe-website)
- [Lịch sử commit](https://github.com/khanhngoc287249-bit/cafe-website/commits/main).

**Kết quả:** Repository được thiết lập, mã nguồn và tài liệu dự án được quản lý bằng Git.

### Task 2. Working with Branches
**Công việc đã thực hiện:**
- Các thành viên clone repository và tạo nhánh riêng để phát triển từng trang, chức năng.
- Nhóm sử dụng các nhánh tính năng để làm việc độc lập, sau đó đẩy thay đổi lên GitHub.
- Các nhánh được tạo cho Footer, trang Liên hệ, giao diện và những trang nội dung khác.

**Minh chứng:**
- [Danh sách các nhánh](https://github.com/khanhngoc287249-bit/cafe-website/branches).

**Kết quả:** Nhóm phát triển các tính năng trên những nhánh riêng, hạn chế ảnh hưởng trực tiếp đến nhánh `main`.

### Task 3. Collaborating with Pull Requests
**Công việc đã thực hiện:**
- Sử dụng Pull Request để đề xuất và tích hợp các thay đổi vào nhánh `main`.
- Các thành viên tạo PR, xem xét mã nguồn và trao đổi góp ý trước khi hợp nhất.
- Nhóm theo dõi trạng thái PR và lịch sử tích hợp trên GitHub.

**Minh chứng:**
- [Danh sách Pull Requests](https://github.com/khanhngoc287249-bit/cafe-website/pulls).

**Kết quả:** Các thay đổi được đề xuất, xem xét và tích hợp thông qua Pull Request.

### Task 4. Resolving a Merge Conflict
**Công việc đã thực hiện:**
- Các thành viên chỉnh sửa nội dung trên các nhánh khác nhau để tránh tình huống xung đột.
- Nhóm thực hiện hợp nhất và xử lý conflict trên các nhánh khác nhau.

**Minh chứng:**
- ![Ảnh chụp quá trình xử lý conflict](<Ảnh minh chứng Resolve a merge conflict-1.png>)`.

**Kết quả:** Xung đột được giải quyết và nội dung các trang được đồng bộ.

### Task 5. Reverting a Commit
**Công việc đã thực hiện:**
- Tạo một thay đổi sai ở liên kết điều hướng để thực hành hoàn tác.
- Kiểm tra lịch sử commit, xác định commit lỗi `83100ec`.
- Sử dụng `git revert` để hoàn tác và khôi phục liên kết đến `menu.html`.

**Minh chứng:**
- [Commit gây lỗi 83100ec](https://github.com/khanhngoc287249-bit/cafe-website/commit/83100ec).
- ![Ảnh revert](<Ảnh minh chứng revert thành công.jpg>).

**Kết quả:** Liên kết điều hướng được khôi phục chính xác và lịch sử commit vẫn được giữ lại.

### Task 6. Preparing a Release and Deploying the Website
**Công việc đã thực hiện:**
- Tạo và push Git tag `v1.0.0`.
- Triển khai website bằng GitHub Pages.

**Minh chứng:**
- [Tag v1.0.0](https://github.com/khanhngoc287249-bit/cafe-website/releases/tag/v1.0.0).
- Link website: (https://khanhngoc287249-bit.github.io/cafe-website/).

**Kết quả:** Dự án được chuẩn bị cho phiên bản `v1.0.0` và triển khai trực tuyến.

### Task 7. Writing the Project Report
**Công việc đã thực hiện:**
- Xây dựng báo cáo bằng Markdown tại `docs/REPORT.md`.
- Tạo thư mục `docs/images/` để lưu ảnh minh chứng.
- Tổng hợp công việc, kết quả và bằng chứng thực hiện của cả nhóm.

**Minh chứng:**
- [Báo cáo REPORT.md](https://github.com/khanhngoc287249-bit/cafe-website/blob/main/docs/REPORT.md).

**Kết quả:** Báo cáo được lưu trực tiếp trên GitHub dưới định dạng Markdown cùng các minh chứng của dự án.

