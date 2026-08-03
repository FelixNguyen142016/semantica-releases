# semantica-releases
This repository is for releases of Semantica - an AI-powered English learning tool
## Cài đặt Semantica

Bản `.dmg` (macOS) và `.exe` (Windows) của Semantica hiện chưa được ký số/công chứng (code-signed/notarized), nên hệ điều hành của bạn sẽ hiển thị cảnh báo trong lần mở đầu tiên. Đây là điều bình thường — dưới đây là cách vượt qua an toàn.

### macOS

1. Tải file `.dmg` từ trang [Releases](../../releases) và mở nó.
2. Kéo Semantica vào thư mục Applications.
3. Lần đầu mở ứng dụng, Gatekeeper của macOS sẽ báo "không thể mở vì không xác minh được nhà phát triển" (hoặc thông báo tương tự).
4. Vào **System Settings → Privacy & Security**, cuộn xuống, và nhấn **"Open Anyway"** cạnh thông báo về Semantica. Xác nhận trong hộp thoại hiện ra.
5. Bạn chỉ cần làm việc này một lần — sau lần mở đầu tiên được chấp thuận, ứng dụng sẽ mở bình thường.

### Windows

1. Tải file `.exe` từ trang [Releases](../../releases) và chạy nó.
2. Windows SmartScreen có thể hiển thị **"Windows protected your PC"**.
3. Nhấn **"More info"**, sau đó **"Run anyway"**.
4. Hoàn tất trình cài đặt như bình thường.

### Vì sao chưa được ký số?

Chứng chỉ ký số cho macOS (Apple Developer Program) và Windows (Authenticode/Trusted Signing) tốn phí hằng năm và là hạng mục dự kiến cho một bản phát hành trong tương lai. Cho đến lúc đó, các cảnh báo này là một phần bình thường (dù hơi phiền) khi cài đặt một ứng dụng độc lập, mới ra mắt — không phải dấu hiệu bản build có vấn đề. Nếu bạn muốn tự kiểm tra tính toàn vẹn, ghi chú phát hành của mỗi phiên bản đều kèm theo checksum của file.

### Quyền riêng tư & Điều khoản

- [Chính Sách Bảo Mật](./PRIVACY.md)
- [Điều Khoản Dịch Vụ](./TERMS.md)

Câu hỏi hoặc hỗ trợ: **send@mysemantica.com**

---

## Installing Semantica

Semantica's `.dmg` (macOS) and `.exe` (Windows) builds are not yet code-signed/notarized, so your OS will show a warning the first time you open them. This is expected — here's how to get past it safely.

### macOS

1. Download the `.dmg` from the [Releases](../../releases) page and open it.
2. Drag Semantica into your Applications folder.
3. The first time you open it, macOS Gatekeeper will say it "cannot be opened because the developer cannot be verified" (or similar).
4. Go to **System Settings → Privacy & Security**, scroll down, and click **"Open Anyway"** next to the Semantica message. Confirm in the dialog that appears.
5. You only need to do this once — after the first approved launch, it opens normally.

### Windows

1. Download the `.exe` from the [Releases](../../releases) page and run it.
2. Windows SmartScreen will likely show **"Windows protected your PC"**.
3. Click **"More info"**, then **"Run anyway"**.
4. Complete the installer as normal.

### Why isn't it signed yet?

Code-signing certificates for macOS (Apple Developer Program) and Windows (Authenticode/Trusted Signing) cost money annually and are a planned addition for a future release. Until then, these warnings are a normal (if annoying) part of installing an early, independently-published app — not a sign that something's wrong with the build. If you'd rather verify integrity yourself, the release notes for each version include the file checksums.

### Privacy & Terms

- [Privacy Policy](./PRIVACY.md)
- [Terms of Service](./TERMS.md)

Questions or support: **send@mysemantica.com**
