# Ánh Dương — CDN ảnh sản phẩm

Kho ảnh sản phẩm của shop **Ánh Dương**, phục vụ cập nhật ảnh sản phẩm cũ và thêm sản phẩm mới trên Shopee / TikTok Shop qua file mass upload (cột ảnh cần URL công khai).

- Ngày tạo: 14/12/2026
- Nguồn ảnh: bộ lookbook 9 ảnh/sản phẩm (bản 13/12/2026)
- Quy mô: 66 mã sản phẩm × 9 ảnh = 594 ảnh JPG 1080×1080

## Cấu trúc

Mỗi thư mục là một mã sản phẩm, bên trong 9 ảnh đánh số slot 01–09:

```
<CODE>/<CODE>_01-....jpg
<CODE>/<CODE>_02-....jpg
...
<CODE>/<CODE>_09-....jpg
```

Ví dụ: `GRP-QUAN-TAY/GRP-QUAN-TAY_01-Anh-bia.jpg`, `W14/W14_01-Bia.jpg`.

## Mẫu URL (jsDelivr)

```
https://cdn.jsdelivr.net/gh/Azunn0801/anh-duong-cdn@main/<CODE>/<CODE>_01-....jpg
```

Ví dụ:

```
https://cdn.jsdelivr.net/gh/Azunn0801/anh-duong-cdn@main/GRP-QUAN-TAY/GRP-QUAN-TAY_01-Anh-bia.jpg
https://cdn.jsdelivr.net/gh/Azunn0801/anh-duong-cdn@main/W14/W14_01-Bia.jpg
```

Lưu ý: jsDelivr cache theo branch `@main` có thể chậm cập nhật vài phút sau mỗi lần push; cần URL cố định không đổi thì thay `@main` bằng commit hash.

## Cập nhật

Thêm/thay ảnh: đặt file đúng thư mục mã, đúng tên `[CODE]_<slot>-<mô tả>.jpg`, commit + push lên `main`. Không đổi tên file đã dùng trong file mass upload đã nộp sàn.
