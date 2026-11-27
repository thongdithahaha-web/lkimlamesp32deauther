# lkimlamdev — ESP32 Wi-Fi & Bluetooth Firmware

Firmware kiểm thử Wi-Fi và Bluetooth cho bo **ESP32 DevKit V1** (WROOM-32 / WROVER), tích hợp giao diện Web UI lưu trên SPIFFS và trang nạp trực tiếp qua trình duyệt web trên GitHub Pages.

## Thông tin kết nối mặc định

| Mục | Giá trị mặc định |
| :--- | :--- |
| **Tên Wi-Fi (SSID)** | `Lê Kim Lâm` |
| **Mật khẩu Wi-Fi** | `lkimlamdev` |
| **Địa chỉ Web UI** | `http://192.168.4.1` |
| **Tên Bluetooth HID** | `lkimlamdev-XXXX` |

## Cách tự động biên dịch ra file `.bin` & bật trang nạp Web Flasher

1. Đẩy toàn bộ mã nguồn trong gói này lên nhánh `main` của kho GitHub của bạn (chế độ **Public**).
2. Vào **Settings → Pages**, ở mục **Source** chọn **GitHub Actions**.
3. Vào thẻ **Actions**, chờ workflow **Build & Deploy lkimlamdev Web Flasher** chạy xong (~3–5 phút).
4. GitHub Actions sẽ tự động biên dịch mã nguồn C/C++ thành 4 file nhị phân `.bin` (`bootloader.bin`, `partition-table.bin`, `lkimlamdev.bin`, `storage.bin`) và gắn sẵn vào trang Web Flasher tại đường dẫn GitHub Pages của bạn.
5. Mở link GitHub Pages bằng Chrome/Edge trên máy tính, cắm ESP32 và bấm **Nạp Firmware lkimlamdev**.

## Biên dịch thủ công bằng ESP-IDF

```bash
idf.py set-target esp32
idf.py build
idf.py -p COM5 flash monitor
```

## Bản quyền

© 2026 **lkimlamdev**. Chỉ sử dụng cho mục đích học tập và kiểm thử trên hệ thống, thiết bị do bạn sở hữu.
