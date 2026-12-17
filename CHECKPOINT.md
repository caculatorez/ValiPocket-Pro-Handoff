# Bàn giao kỹ thuật ValiPocket v0.9.2

Ngày 17/12/2026 · ValiCalc · Trạng thái đang phát triển

## Mốc tiếp tục

Ứng dụng gốc là `com.valicalc.valipocket`, mở từ `com.google.ai.edge.gallery.MainActivity`. Kho phát triển riêng là `caculatorez/ValiPocket-Android`. Nhánh làm việc là `valipocket/robot-evt-v0.9`. Giữ một ứng dụng, dùng chung Android Brain và cùng hồ sơ.

Mốc `e79ad0e` thuộc bản Git dựng từ gói nguồn, có trong nhật ký gói bàn giao 0.9.2. Khi làm việc trong kho riêng, đối chiếu lịch sử thực tế trước khi áp dụng bản vá. Không đẩy lịch sử Git dựng lại vào kho chính.

| Hạng mục | Bằng chứng và giới hạn |
|---|---|
| Android | Dựng thành công APK và AAB chưa ký, mã 71. API tối thiểu 31. Hỗ trợ arm64-v8a và x86_64. Cần xử lý cảnh báo tương thích giữa AGP 9.0.1 và SDK 37 trước khi phát hành. |
| Dữ liệu | Đối chiếu mã nguồn cho thấy 13 tệp proto, PetStore và hai quy tắc sao lưu không đổi. Giữ 15 khóa cài đặt cũ. Chưa xác nhận dữ liệu sau cài đè trên điện thoại. |
| Hội thoại | Gemma 4 E2B, Trúc Ly Signature H 16 bước. Đã đối chiếu bốn tệp nhận dạng Zipformer INT8. Trọng số Gemma và VieNeu cần chuẩn bị riêng. |
| ESP32 | Giao thức cục bộ, ghép theo phiên. Chưa nghiệm thu mic, loa, nguồn và kết nối trên bộ phần cứng thật của phiên bản này. |
| Phát hành | Chưa hoàn tất EVT, DVT, PVT và nghiệm thu 1.0. Chưa phát hành thương mại. |

## Việc cần làm tiếp

1. Đối chiếu [chứng thư](SIGNING.md), ký tại môi trường đã ký bản 0.8.0. Xác nhận Android đề nghị cập nhật và hồ sơ, lịch sử, trí nhớ, mô hình còn nguyên.
2. Xác định đúng mã PCB, microphone và nguồn trước khi đấu nối. Xem [sổ tay](docs/So_tay_ValiPocket_0.9.2.pdf) trang 5–12 và 29–30.
3. Thực hiện ít nhất 20 lượt hội thoại tiếng Việt trên A57 và bo thật khi ngắt Internet. Ghi nhận ngắt lời, khôi phục kết nối, độ trễ P50/P95, RAM, nhiệt, pin và độ ổn định. Giữ kết quả mô phỏng tách khỏi số đo phần cứng.
4. Khép các mốc nghiệm thu trước khi mở bán. Dùng lỗi hiện trường và phản hồi được phép sử dụng để ưu tiên 1.x và nghiên cứu 2.0.

SHA-256 của sổ tay 0.9.2 là `83d06f5db2f358cfa30f42905771b916156d5706c362fd09d51f051472f33d16`.
