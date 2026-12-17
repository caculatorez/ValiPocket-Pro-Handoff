# APK và chứng thư ký ValiPocket Android

[Tải APK v0.8.0 đã ký](https://github.com/caculatorez/ValiPocket-Pro-Handoff/releases/download/android-v0.8.0/ValiPocket-v0.8.0-debug.apk) · [Tải chứng thư công khai PEM](https://github.com/caculatorez/ValiPocket-Pro-Handoff/releases/download/android-v0.8.0/ValiPocket-Android-Debug-Certificate.pem) · [Tải tệp SHA-256](https://github.com/caculatorez/ValiPocket-Pro-Handoff/releases/download/android-v0.8.0/SHA256SUMS.txt)

| Mục | Giá trị |
| --- | --- |
| Gói ứng dụng | `com.valicalc.valipocket` |
| Phiên bản | `0.8.0` · versionCode `68` |
| Loại bản | Debug dùng để thử nghiệm |
| Chữ ký đã xác minh | APK Signature Scheme v2 · RSA 2048 |
| SHA-256 của chứng thư ký, tính trên DER | `012c7fdffbd4207758657b599b126c3466a7e338736350ab9190b50d910168a9` |
| SHA-256 của APK | `a2a8e04ac7759fc82b3ad7f88c688c36e209c8afdd0c2246907af52dabb647fe` |

Chứng thư PEM được trích từ APK. Dùng chứng thư để kiểm tra APK hoặc so khớp người ký giữa hai bản. Quyền ký APK mới thuộc khóa riêng trong keystore. Giữ keystore trong môi trường ký được ủy quyền, ví dụ máy Windows đang ký app. Phiên Pro ở môi trường khác có thể build thử và chuyển artifact về môi trường ký đó để tạo bản cài đè. Dùng cùng application ID và kiểm tra chứng thư sau khi ký. [Tài liệu ký ứng dụng Android](https://developer.android.com/studio/publish/app-signing#signing-considerations)

```text
apksigner verify --verbose --print-certs ValiPocket-v0.8.0-debug.apk
```

Trước khi phát hành thương mại, đưa quyết định về khóa release và kế hoạch cập nhật người dùng beta vào cổng nghiệm thu 1.0.

## Cập nhật nội bộ từ 0.8.0 lên 0.9.2

Giữ nguyên mã gói và dùng môi trường ký gốc. Trong gói cập nhật do chủ dự án quản lý, chạy `KY_CAP_NHAT.cmd` trên máy Windows có Java 17 trở lên. Công cụ từ chối ký khi chứng thư khác và chỉ xuất `ValiPocket_0.9.2.apk` sau khi xác minh chữ ký. Chưa có kết quả chạy công cụ với khóa gốc trên Windows.

1. Đối chiếu người ký của cả hai bản với SHA-256 chứng thư ở trên. Không đưa keystore, mật khẩu, mã ghép robot hoặc firmware chứa khóa lên GitHub.
2. Nếu điện thoại có app gốc, chỉ tiếp tục khi Android đề nghị **Cập nhật**. Khi hệ thống báo xung đột, giữ nguyên ứng dụng và dữ liệu.
3. Xác nhận lịch sử, hồ sơ, trí nhớ và dữ liệu mô hình. Ghi lại kết quả trên đúng máy. AAB chưa ký chỉ dùng để chuẩn bị phát hành.
