# Gia Đình Chuyển Động

Tạo video 10 giây từ ảnh gia đình bằng RunComfy (HappyHorse 1.0 I2V, model `happyhorse/happyhorse-1.0/image-to-video`), giữ nguyên mọi người và khuôn mặt.

## Cách dùng

1. Thêm ảnh vào thư mục `input/` (tệp .jpg, .jpeg, .png hoặc .webp).
2. Commit và Push lên GitHub (repo phải là **public** để RunComfy tải được ảnh qua `raw.githubusercontent.com`).
3. Trong repo trên GitHub: Settings → Secrets and variables → Actions → New repository secret, tên `RUNCOMFY_TOKEN`, giá trị là token RunComfy (lấy ở https://www.runcomfy.com/profile).
4. Workflow "Animate family photo" tự chạy khi ảnh được push (hoặc bấm Run workflow).
5. Tải video: mở run → mục Artifacts → `family-animation`.

## Prompt đang dùng

Toàn bộ gia đình đứng trước cửa nhà, nhìn về ống kính. Camera cố định, khung hình giữ nguyên như ảnh gốc. Mọi người cử động nhẹ nhàng, tự nhiên: các em bé vẫy tay chào, người lớn mỉm cười, đầu và vai cử động nhẹ, tóc khẽ bay trong gió. Giữ nguyên khuôn mặt, nét mặt, trang phục, màu da và vị trí của từng người; không thêm, không mất, không thay đổi người nào. Ánh sáng và hậu cảnh giữ y như ảnh gốc, không chữ, không phụ đề.

Sửa prompt trong `.github/workflows/animate.yml` nếu muốn thay đổi chuyển động.
