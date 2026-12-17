# ValiPocket của ValiCalc

**Mốc phát triển v0.9.2 · 17/12/2026**

ValiPocket tiếp tục trên ứng dụng Android gốc `com.valicalc.valipocket`. Robot và Chat dùng chung phiên. Mã phiên bản tăng từ 68 lên 71. Bản mới đang chờ ký bằng khóa gốc và xác nhận trên A57 cùng ESP32-S3 N16.

| Bạn cần làm gì? | Tài liệu |
|---|---|
| Tiếp tục dự án | [Mục tiêu](GOAL.txt) · [Mốc bàn giao 0.9.2](CHECKPOINT.md) |
| Cài đặt, lắp ráp và vận hành | [Sổ tay tiếng Việt, 30 trang](docs/So_tay_ValiPocket_0.9.2.pdf) |
| Kiểm tra chữ ký trước khi cập nhật | [Thông tin ký và hướng dẫn bảo toàn dữ liệu](SIGNING.md) |

## Điểm mới trong ứng dụng gốc

- Chọn tiếp tình tiết truyện hoặc xin gợi ý ở cả Robot và Chat.
- Chơi sáu trò cảm ứng trong lúc chờ chuẩn bị dữ liệu. Hai truyện có lối đi và kết thúc khác nhau.
- Nhập dữ liệu nhận dạng tiếng Việt từ một gói ZIP. Ứng dụng kiểm tra kích thước và SHA-256 của bốn tệp trước khi thay dữ liệu.
- Ghép ESP32 bằng tệp riêng trong phiên. Người dùng chủ động bật âm thanh qua robot.

## Bản gốc còn dùng để đối chiếu

| Tệp | Mục đích |
|---|---|
| [APK debug đã ký v0.8.0](https://github.com/caculatorez/ValiPocket-Pro-Handoff/releases/download/android-v0.8.0/ValiPocket-v0.8.0-debug.apk) | Bản Android dùng để đối chiếu chứng thư và phương thức cập nhật |
| [ZIP bàn giao v0.8.0](https://github.com/caculatorez/ValiPocket-Pro-Handoff/releases/download/handoff-2026-12-17/ValiPocket-Handoff-Pro-2026-12-17.zip) | Snapshot mã nguồn tại `cd9ddb4`, tài liệu, mẫu PCM và kết quả đời trước |

Bản phát triển 0.9.2 dùng kênh bàn giao riêng. Nếu đã có ứng dụng gốc, hãy giữ nguyên dữ liệu khi gặp xung đột chữ ký. Đừng gỡ ứng dụng để ép cài.

SHA-256 của ZIP v0.8.0 là `2864dafcdd2eb5baf1f678b8308c88acd124dca33039ae05e2c29b167f8d2477`.
