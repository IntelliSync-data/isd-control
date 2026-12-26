# ISD Control

Ứng dụng điều khiển máy từ xa cho các máy của ISD, sửa từ [RustDesk](https://github.com/rustdesk/rustdesk) 1.5.5.

This is a modified version of RustDesk 1.5.5 (Copyright © Purslane Tech Pte. Ltd.), changed in December 2026. It is not affiliated with or endorsed by RustDesk.

## Khác gì so với bản gốc

- Đổi tên và icon (tên file và service là `ISDControl`, vì RustDesk không cho dấu cách).
- Gắn sẵn server `control.eron.website` và khoá công khai của nó.
- Không tự cập nhật từ RustDesk.
- Chỉ build Windows x64 và macOS (Apple Silicon, Intel). File cài đặt chưa ký số.

## Build

Vào **Actions → Build ISD Control → Run workflow**, hoặc đẩy một tag `v*` để tạo bản phát hành.

## Giấy phép

[AGPL-3.0](LICENCE), giống RustDesk.
