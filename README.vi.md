<div align="center">

<img src="assets/logo.png" alt="Browser Automation" width="96" height="96" />

# Browser Automation

**Tạo và quản lý nhiều profile trình duyệt, mỗi profile một proxy riêng, tự động hóa bằng kịch bản do AI viết. Miễn phí.**

[English](README.md) · **Tiếng Việt** · [简体中文](README.zh-CN.md)

[![Bản mới nhất](https://img.shields.io/github/v/release/trgkyle/browser-automation?label=T%E1%BA%A3i%20v%E1%BB%81&color=10b981)](https://github.com/trgkyle/browser-automation/releases/latest)
![Nền tảng](https://img.shields.io/badge/n%E1%BB%81n%20t%E1%BA%A3ng-Windows%2010%20%2F%2011%20x64-0078d4)
[![Lượt tải](https://img.shields.io/github/downloads/trgkyle/browser-automation/total?label=l%C6%B0%E1%BB%A3t%20t%E1%BA%A3i&color=6b7280)](https://github.com/trgkyle/browser-automation/releases)
<!-- virustotal-badge:start -->[![VirusTotal](https://img.shields.io/badge/VirusTotal-report-6b7280?logo=virustotal&logoColor=white)](https://www.virustotal.com/gui/file/52d51a2c8a0b9c734b542f84257392a76dfe8785c84be784924c32f5b0cb5dc5)<!-- virustotal-badge:end -->

</div>

---

## Tải về

1. Mở [**bản phát hành mới nhất**](https://github.com/trgkyle/browser-automation/releases/latest).
2. Ở mục **Assets**, tải file `Browser Automation Setup <phiên bản>.exe`.
3. Chạy file cài đặt và làm theo hướng dẫn. App tự tạo lối tắt ngoài màn hình.

> [!NOTE]
> Nếu Windows SmartScreen báo "Windows protected your PC", bấm **More info** → **Run anyway**. File cài đặt hiện chưa được ký số.

App tự kiểm tra bản mới và cập nhật ngay trong app. Thỉnh thoảng phiên bản cũ sẽ ngừng hoạt động và yêu cầu cập nhật; cập nhật miễn phí, chỉ một lần bấm.

## Tính năng

### Profile
- Tạo bao nhiêu profile tùy ý. Mỗi profile có cookie, tài khoản đăng nhập, lịch sử và dữ liệu riêng, tách biệt hoàn toàn với nhau.
- Mở profile bằng **Google Chrome**, **Microsoft Edge** hoặc **Chromium**.
- Mỗi profile có vân tay canvas và audio riêng, cố định qua các lần mở.
- Ngôn ngữ và múi giờ tự động theo vị trí của proxy.
- Chia nhóm, tìm kiếm, nhân bản, mở / đóng hàng loạt profile.
- **Mở để đăng nhập thủ công**: chạy trình duyệt thường, không automation, ít bị captcha nhất khi đăng nhập tài khoản.

### Proxy
- Dán danh sách proxy theo các định dạng phổ biến: `host:port`, `host:port:user:pass`, `http://user:pass@host:port`, `socks5://...`.
- Hỗ trợ HTTP và SOCKS5, có hoặc không có tài khoản mật khẩu.
- Kiểm tra proxy một chạm: IP ra, quốc gia, độ trễ, loại IP (**dân cư**, **datacenter** hay **di động**).
- WebRTC hiện IP của proxy, không lộ IP thật.
- **Proxy public miễn phí** cho mọi người dùng đã đăng nhập.

### Tự động hóa và AI
- Viết kịch bản chạy trên profile bất kỳ: bấm, gõ, cuộn, chờ, đọc trang như người thật.
- **AI viết kịch bản giúp bạn.** Mô tả việc cần làm, AI tự xem trang, viết code, chạy thử và sửa lỗi.
- AI chỉ tốn token lúc viết kịch bản. Viết xong, kịch bản tự chạy.
- Dùng AI CLI quen thuộc của bạn (Claude Code, Gemini CLI, Codex...) qua MCP server có sẵn trong app.
- Kho kịch bản public dùng chung: chạy ngay hoặc sao chép về để sửa.
- Chạy một kịch bản trên nhiều profile cùng lúc, xem nhật ký trực tiếp.

### Tiện ích mở rộng và tài nguyên
- Cài tiện ích Chrome một lần, từ Chrome Web Store hoặc file `.crx` / `.zip`, mọi profile đều có.
- Lưu ảnh, video và file khác trong app để dùng trong kịch bản (VD đăng một ảnh ngẫu nhiên).

### 20 ngôn ngữ
- Giao diện có English, Tiếng Việt, 简体中文, 한국어, 日本語, Español, Português, Français, Deutsch, Italiano, Nederlands, Русский, Türkçe, العربية, اردو, हिन्दी, বাংলা, Bahasa Indonesia, ไทย, Filipino.
- Lần đầu mở, app tự chọn theo ngôn ngữ của máy. Đổi bất cứ lúc nào ở **Cài Đặt** hoặc menu ngôn ngữ cuối thanh menu bên trái.
- Trợ lý AI trả lời, đặt tên kịch bản và ghi nhật ký chạy theo ngôn ngữ bạn chọn.

### Tài khoản (không bắt buộc)
- Không cần tài khoản vẫn dùng đầy đủ. Profile, tiện ích và file luôn nằm trên máy bạn.
- Đăng nhập để đồng bộ kịch bản, proxy giữa các máy và dùng proxy public miễn phí.

## App có an toàn không?

App hoàn toàn không chứa virus, mã độc hay theo dõi. Mỗi bản phát hành đều được kiểm tra để bạn tự xem:

<!-- virustotal:start -->
**Bản cài mới nhất**: [![VirusTotal](https://img.shields.io/badge/VirusTotal-report-6b7280?logo=virustotal&logoColor=white)](https://www.virustotal.com/gui/file/52d51a2c8a0b9c734b542f84257392a76dfe8785c84be784924c32f5b0cb5dc5) `Browser Automation Setup 1.0.0.exe` · SHA-256 `52d51a2c8a0b9c734b542f84257392a76dfe8785c84be784924c32f5b0cb5dc5`
<!-- virustotal:end -->

- **Báo cáo VirusTotal**: mỗi [bản phát hành](https://github.com/trgkyle/browser-automation/releases) đều ghi **SHA-256** của file cài và link kết quả quét trên VirusTotal (hơn 70 phần mềm diệt virus).
- **Kiểm tra file của bạn là bản gốc**: mở PowerShell, chạy lệnh dưới đây rồi so kết quả với SHA-256 trong ghi chú phát hành. Trùng nhau nghĩa là file của bạn đúng là file đã được quét.

  ```powershell
  Get-FileHash "$env:USERPROFILE\Downloads\Browser Automation Setup <phiên bản>.exe" -Algorithm SHA256
  ```

- **Về các cảnh báo**: file cài chưa được ký số nên Windows SmartScreen có thể báo "ứng dụng không xác định", và đôi khi một vài phần mềm diệt virus ít tên tuổi trên VirusTotal báo nhầm cho chắc. Chuyện này hay gặp với app mới chưa ký số (nhất là app điều khiển trình duyệt), không có nghĩa file bị nhiễm. Hãy xem toàn bộ báo cáo VirusTotal: các phần mềm lớn (Microsoft, Kaspersky, ESET, Bitdefender...) đều báo sạch.
- Chỉ tải app từ trang **Releases** của repo này.

## Yêu cầu

| | |
|---|---|
| Hệ điều hành | Windows 10 hoặc 11, 64-bit |
| Trình duyệt | Đã cài Google Chrome hoặc Microsoft Edge. Chromium tải được ngay trong app. |
| Ổ đĩa | Khoảng 500 MB cho app, cộng thêm dung lượng các profile |

## Bắt đầu nhanh

1. **Thêm proxy**: vào **Quản Lý Proxy**, bấm **Thêm proxy**, dán danh sách rồi bấm **Kiểm tra**.
2. **Tạo profile**: vào **Profiles**, bấm **Tạo profile**, chọn trình duyệt và proxy.
3. **Mở profile**: bấm **Mở**. Trình duyệt chạy với proxy, ngôn ngữ và múi giờ đã cài sẵn.
4. **Tự động hóa**: vào **Tự Động Hóa**, bấm **Tạo kịch bản** rồi nói với Trợ lý AI việc cần làm. Sau đó chạy trên một hay nhiều profile.

## Câu hỏi thường gặp

<details>
<summary><b>App có thật sự miễn phí?</b></summary>

Có. App, proxy public và Trợ lý AI viết kịch bản đều miễn phí. Số yêu cầu gửi AI có giới hạn để dịch vụ công bằng cho mọi người.
</details>

<details>
<summary><b>Dữ liệu của tôi lưu ở đâu?</b></summary>

Profile, tiện ích và file chỉ lưu trên máy bạn, ở `%APPDATA%\Browser Automation`. Khi đăng nhập, chỉ kịch bản và proxy được lưu theo tài khoản.
</details>

<details>
<summary><b>Dùng được profile Chrome có sẵn trên máy không?</b></summary>

Bạn có thể chọn một thư mục bất kỳ làm dữ liệu cho profile. Riêng thư mục profile mặc định của Chrome thì không chạy kịch bản được, vì Chrome 136 trở lên chặn automation trên thư mục này.
</details>

<details>
<summary><b>Báo lỗi hoặc đề xuất tính năng ở đâu?</b></summary>

Tạo [issue](https://github.com/trgkyle/browser-automation/issues). Vui lòng ghi phiên bản app (hiện ở cuối menu bên trái) và các bước gây lỗi.
</details>

## Sử dụng có trách nhiệm

Chỉ dùng app cho những việc bạn được phép làm và tuân thủ điều khoản của các trang web bạn truy cập. Bạn chịu trách nhiệm về cách mình sử dụng app.
