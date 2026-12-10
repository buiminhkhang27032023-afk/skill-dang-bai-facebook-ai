# Skill: Đăng bài Facebook AI hằng ngày (Hinton Media)

Skill cho trợ lý AI (định dạng SKILL.md, dùng được với Claude Code / OpenMausBot) để tìm tin AI hot và đăng bài nền đỏ lên các Page + trang cá nhân Facebook, 8:00 và 20:00 giờ Việt Nam.

## Cấu trúc
- `dang-bai-facebook-hang-ngay/SKILL.md`: quy trình + luật đã chốt (hook < 130 ký tự trên nền đỏ, chi tiết/link/câu lệnh ở comment đầu, chủ đề "tài nguyên MIỄN PHÍ chính thức").
- `dang-bai-facebook-hang-ngay/references/facebook-browser-steps.md`: các đoạn lệnh trình duyệt đã kiểm chứng.

## Cài
Chép thư mục `dang-bai-facebook-hang-ngay` vào thư mục skills của trợ lý (ví dụ `~/.claude/skills/`).

## Nhật ký thay đổi
- 1.1.0 (10/12/2026): thêm bài học lỗi mất nền đỏ (nút "Nhận tin nhắn" bật sẵn khiến Facebook bỏ nền màu), bắt buộc kiểm tra bài sau khi đăng, bấm Đăng theo chữ; thêm nguồn trend X, Threads, YouTube, báo/blog nước ngoài, Douyin, báo Trung Quốc.
- 1.0.0 (10/12/2026): bản đầu.
