# Search VI

Bản Việt hóa thử nghiệm dành cho macOS Apple Silicon (bao gồm M2). Dựa trên [Search](https://github.com/driceroland/Search) của Office Commun, mã nguồn MIT, commit `5bfd42636afaec978a17d26af5873ab0d2c44b5d`.

Repository này chứa bản vá Việt hóa và quy trình biên dịch DMG. Không phải bản chính thức của Office Commun. Ứng dụng dùng mã định danh và dữ liệu riêng, mặc định tiếng Việt, có lựa chọn English; cập nhật tự động từ upstream bị tắt. Một số nội dung nâng cao vẫn còn tiếng Anh. Bản build thử nghiệm ký ad-hoc, chưa notarize, không bảo đảm các chức năng phụ thuộc entitlement Apple (iCloud, passkeys).

Chữ ký bản build và ảnh đĩa được kiểm tra trong GitHub Actions. Tải DMG trong Artifacts của workflow khi chạy thành công.
