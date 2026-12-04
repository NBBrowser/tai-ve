# Tải về NB Browser

**NB Browser** là trình duyệt antidetect đa nền tảng dành cho quản lý nhiều tài
khoản: mỗi hồ sơ một vân tay trình duyệt riêng, một proxy riêng, không dính chùm.
Kèm RPA không cần code và Local API / MCP Server cho AI Agent.

Kho này chỉ dùng để phát hành bản cài. Mã nguồn không nằm ở đây.

---

## Tải về

Phiên bản mới nhất: **0.11.0**

| Hệ điều hành | Bản | Tải |
|---|---|---|
| Windows 10 / 11 | Bản cài đặt | [NB-Browser-Setup-0.11.0.exe](https://github.com/NBBrowser/tai-ve/releases/latest/download/NB-Browser-Setup-0.11.0.exe) |
| Windows 10 / 11 | Bản chạy thẳng, không cài | [NB-Browser-Portable-0.11.0.exe](https://github.com/NBBrowser/tai-ve/releases/latest/download/NB-Browser-Portable-0.11.0.exe) |
| Linux (Ubuntu, Mint, Debian…) | AppImage | [NB-Browser-0.11.0.AppImage](https://github.com/NBBrowser/tai-ve/releases/latest/download/NB-Browser-0.11.0.AppImage) |

Bản **Miễn phí** dùng được ngay sau khi cài, tối đa 3 hồ sơ, không giới hạn thời
gian. Cần nhiều hồ sơ hơn thì liên hệ để lấy mã bản quyền.

---

## Cài trên Windows

Tải file `.exe` về, bấm đúp, làm theo hướng dẫn trên màn hình.

### Nếu Windows hiện "Windows protected your PC"

Đây là chuyện bình thường, **không phải virus**. Windows SmartScreen cảnh báo
với mọi phần mềm chưa mua chứng thư ký số đắt tiền, kể cả phần mềm sạch. Cách
qua:

1. Bấm **More info** (Thông tin thêm).
2. Bấm **Run anyway** (Vẫn chạy).

Muốn yên tâm hơn thì đối chiếu mã băm SHA-256 ở cuối trang này trước khi chạy.

### Bản Portable khác gì bản cài đặt

Bản Portable không cài vào máy, chạy thẳng từ file `.exe`, tiện khi dùng trên máy
không có quyền quản trị hoặc muốn để trong ổ USB. Bản cài đặt thì tạo lối tắt,
gắn vào menu Start và tự nâng cấp dễ hơn.

---

## Cài trên Linux

Tải file AppImage, cấp quyền chạy rồi mở:

```bash
chmod +x NB-Browser-0.11.0.AppImage
./NB-Browser-0.11.0.AppImage
```

Muốn gọn thì chuyển vào một thư mục cố định, ví dụ `~/Apps`, rồi tạo lối tắt từ
đó.

### Nâng cấp bản đã dùng

Khi có bản mới, **phải dùng `mv`, không dùng `cp`**. Linux không cho ghi đè lên
file đang chạy, `cp` sẽ báo `Text file busy` và bản cũ vẫn nguyên:

```bash
mv -f ~/Tải\ về/NB-Browser-0.11.0.AppImage ~/Apps/NB-Browser.AppImage
```

Rồi thoát hẳn app và mở lại.

---

## Tài liệu

| Tài liệu | Nội dung |
|---|---|
| [Hướng dẫn sử dụng](https://github.com/NBBrowser/tai-ve/releases/latest/download/NB-Browser-Huong-dan-su-dung.pdf) | Toàn bộ tính năng, từ tạo hồ sơ tới dựng luồng RPA |
| [Kết nối MCP](https://github.com/NBBrowser/tai-ve/releases/latest/download/NB-Browser-Ket-noi-MCP.pdf) | Cắm NB Browser vào Claude, Cursor, ChatGPT, OpenClaw |
| [Điều khoản sử dụng](https://github.com/NBBrowser/tai-ve/releases/latest/download/NB-Browser-Dieu-khoan-su-dung.pdf) | Điều khoản bản quyền và trách nhiệm |

---

## Kiểm tra file tải về

So mã băm để chắc file không bị sửa trên đường truyền.

**Windows** (PowerShell):

```powershell
Get-FileHash .\NB-Browser-Setup-0.11.0.exe -Algorithm SHA256
```

**Linux / macOS**:

```bash
sha256sum NB-Browser-Setup-0.11.0.exe
```

Kết quả phải trùng với bảng dưới đây.

### SHA-256 phiên bản 0.11.0

| File | SHA-256 |
|---|---|
| `NB-Browser-Setup-0.11.0.exe` | `aab34628620d0cb2f9cfb3340dd8daa1d07bbded72f29c642b5827c9e6bede9d` |
| `NB-Browser-Portable-0.11.0.exe` | `f324111dc26c68037d3ed3ef30092c8ef405e8f7fdb039f02cec0f49ea7e725f` |
| `NB-Browser-0.11.0.AppImage` | `92eb0b77c4983cf82eec783f8fc57e6742bac7918b365c238c12e091f010c814` |
| `NB-Browser-Huong-dan-su-dung.pdf` | `f2d7d95787e354671a4514f2af62f6559dd1726548ccf071d6cd29e56862585c` |
| `NB-Browser-Ket-noi-MCP.pdf` | `0286b3fbdf6ab06bb1ece43f12291fa90933e5807ea58b6f746e691605bfa29d` |
| `NB-Browser-Dieu-khoan-su-dung.pdf` | `7bf4ea2c8c1ae5e298150ee450dd7a5f41dc33cb2f7792cde5db21df3db824ab` |

Muốn kiểm tra thêm bằng dịch vụ quét virus thì tải file lên
[VirusTotal](https://www.virustotal.com/gui/home/upload) — nó quét bằng hơn 70
phần mềm diệt virus cùng lúc.

---

## Hỗ trợ

**Công ty TNHH Truyền Thông Số Nguyên Bản**
MST: 0315741403
20 Lê Lợi, Phường Hạnh Thông, Thành phố Hồ Chí Minh
Điện thoại: 038.2324.689 — Email: info@nguyenban.vn
Website: https://nbbrowser.com
