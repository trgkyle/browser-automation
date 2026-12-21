<div align="center">

<img src="assets/logo.png" alt="Browser Automation" width="96" height="96" />

# Browser Automation

**Tạo và quản lý nhiều profile trình duyệt, mỗi profile một proxy riêng, tự động hóa bằng kịch bản do AI viết. Miễn phí.**

[English](README.md) · **Tiếng Việt** · [简体中文](README.zh-CN.md)

[![Bản mới nhất](https://img.shields.io/github/v/release/trgkyle/browser-automation?label=T%E1%BA%A3i%20v%E1%BB%81&color=10b981)](https://github.com/trgkyle/browser-automation/releases/latest)
![Nền tảng](https://img.shields.io/badge/n%E1%BB%81n%20t%E1%BA%A3ng-Windows%2010%20%2F%2011%20x64-0078d4)
[![VirusTotal](https://img.shields.io/badge/VirusTotal-0%2F73-10b981?logo=virustotal&logoColor=white)](https://www.virustotal.com/gui/file/52d51a2c8a0b9c734b542f84257392a76dfe8785c84be784924c32f5b0cb5dc5)

</div>

<p align="center"><img src="assets/screenshots/profiles.png" alt="Quản lý profile" width="900" /></p>

---

## Tải về

1. Mở [**bản phát hành mới nhất**](https://github.com/trgkyle/browser-automation/releases/latest).
2. Ở mục **Assets**, tải file `Browser Automation Setup <phiên bản>.exe`.
3. Chạy file cài đặt và làm theo hướng dẫn. App tự tạo lối tắt ngoài màn hình.

## Ảnh chụp màn hình

**Quản lý proxy**: kiểm tra IP, quốc gia, loại IP và độ trễ chỉ một chạm.

<img src="assets/screenshots/proxies.png" alt="" width="900" />

**Tự động hóa**: mô tả việc cần làm, AI tự viết và chạy thử kịch bản.

<img src="assets/screenshots/automation.png" alt="" width="900" />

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

## App có an toàn không?

**Cam kết:** app hoàn toàn không chứa virus, mã độc hay phần mềm theo dõi. Mỗi bản phát hành đều được quét bằng hơn 70 phần mềm diệt virus trên VirusTotal, bạn có thể tự kiểm tra:

[![VirusTotal](https://img.shields.io/badge/VirusTotal-0%2F73-10b981?logo=virustotal&logoColor=white)](https://www.virustotal.com/gui/file/52d51a2c8a0b9c734b542f84257392a76dfe8785c84be784924c32f5b0cb5dc5) **[Xem báo cáo VirusTotal của bản mới nhất](https://www.virustotal.com/gui/file/52d51a2c8a0b9c734b542f84257392a76dfe8785c84be784924c32f5b0cb5dc5)**

## Yêu cầu

|              |                                                                             |
| ------------ | --------------------------------------------------------------------------- |
| Hệ điều hành | Windows 10 hoặc 11, 64-bit                                                  |
| Trình duyệt  | Đã cài Google Chrome hoặc Microsoft Edge. Chromium tải được ngay trong app. |
| Ổ đĩa        | Khoảng 500 MB cho app, cộng thêm dung lượng các profile                     |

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
