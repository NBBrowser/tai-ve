# Tải về NB Browser

**NB Browser** là trình duyệt antidetect đa nền tảng dành cho quản lý nhiều tài
khoản: mỗi hồ sơ một vân tay trình duyệt riêng, một proxy riêng, không dính chùm.
Kèm RPA không cần code và Local API / MCP Server cho AI Agent.

Kho này chỉ dùng để phát hành bản cài. Mã nguồn không nằm ở đây.

---

## Tải về

Phiên bản mới nhất: **0.10.0**

| Hệ điều hành | Bản | Tải |
|---|---|---|
| Windows 10 / 11 | Bản cài đặt | [NB-Browser-Setup-0.10.0.exe](https://github.com/NBBrowser/tai-ve/releases/latest/download/NB-Browser-Setup-0.10.0.exe) |
| Windows 10 / 11 | Bản chạy thẳng, không cài | [NB-Browser-Portable-0.10.0.exe](https://github.com/NBBrowser/tai-ve/releases/latest/download/NB-Browser-Portable-0.10.0.exe) |
| Linux (Ubuntu, Mint, Debian…) | AppImage | [NB-Browser-0.10.0.AppImage](https://github.com/NBBrowser/tai-ve/releases/latest/download/NB-Browser-0.10.0.AppImage) |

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
chmod +x NB-Browser-0.10.0.AppImage
./NB-Browser-0.10.0.AppImage
```

Muốn gọn thì chuyển vào một thư mục cố định, ví dụ `~/Apps`, rồi tạo lối tắt từ
đó.

### Nâng cấp bản đã dùng

Khi có bản mới, **phải dùng `mv`, không dùng `cp`**. Linux không cho ghi đè lên
file đang chạy, `cp` sẽ báo `Text file busy` và bản cũ vẫn nguyên:

```bash
mv -f ~/Tải\ về/NB-Browser-0.10.0.AppImage ~/Apps/NB-Browser.AppImage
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
Get-FileHash .\NB-Browser-Setup-0.10.0.exe -Algorithm SHA256
```

**Linux / macOS**:

```bash
sha256sum NB-Browser-Setup-0.10.0.exe
```

Kết quả phải trùng với bảng dưới đây.

### SHA-256 phiên bản 0.10.0

| File | SHA-256 |
|---|---|
| `NB-Browser-Setup-0.10.0.exe` | `1fdadcc59d4304ee3cf804011324cda86c34ac64dc10a12d68f7db4ca75584ed` |
| `NB-Browser-Portable-0.10.0.exe` | `777ab81eb428a029c7e9c97f1243804ca2fe9ee2fb6f868f284ea928cb03ce73` |
| `NB-Browser-0.10.0.AppImage` | `628901114af953c05882f0e16f7862bc6280501bc6ae61d30adbdf0fbb614edc` |
| `NB-Browser-Huong-dan-su-dung.pdf` | `6329c7a604d732bfc2e5aa6faead76db8ba5b7c936836300644173e95dceb220` |
| `NB-Browser-Ket-noi-MCP.pdf` | `234103372aa8b973c64d28293cbee99941827c0e7d29caa894f4edf2d1cda329` |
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
